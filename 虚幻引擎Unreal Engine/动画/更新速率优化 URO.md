**URO (Update Rate Optimization，更新速率优化)** 是虚幻引擎中针对骨骼网格体（Skeletal Mesh）和动画系统的一项核心 **CPU 性能优化技术**。

对于同屏存在大量角色（如几十上百个 AI 或同屏玩家）的场景，如果每个角色的动画都在每一帧进行完整的 Tick 和 Evaluate（计算骨骼 Transform 矩阵），CPU 会迅速成为瓶颈。URO 的核心思想就是：**根据角色在屏幕上的大小（距离）或可见性，动态降低动画系统的更新频率。**
## URO 的核心机制

URO 主要通过以下三种机制来节省 CPU 开销：

1. **降频评估 (Frame Skipping)：**
当角色距离相机较远时，引擎不再每帧评估动画。例如，距离较远时可能每 2 帧评估一次，距离极远时可能每 4 帧甚至 10 帧评估一次。在没有评估的帧里，骨骼网格体会直接复用上一帧的骨骼 Transform 数据。
2. **插值平滑 (Interpolation)：**
如果直接跳帧，角色的动作会产生明显的卡顿感（类似定格动画）。URO 允许在跳过的帧之间进行骨骼 Transform 插值（`bInterpolateSkippedFrames`）。虽然插值需要消耗少量的 CPU，但比完整的 Animation Blueprint Evaluate 要便宜得多，能在保持低帧率更新的同时维持视觉平滑。
3. **负载均衡 (Load Balancing / Shift Buckets)：**
如果所有使用 URO 的角色都在同一帧决定更新动画，会导致严重的 CPU 峰值（Spike）。URO 会将不同的角色分配到不同的“更新桶”（Shift Buckets）中，错开它们的更新帧，从而将 CPU 负载均匀摊平到多帧中。

---

## 如何在编辑器中配置 URO

在蓝图或地图中，URO 的基础配置通常在 **Skeletal Mesh Component** 的 Details 面板中完成：

### 1. 开启 URO

找到 **Optimization** 类别：

* **Enable Update Rate Optimizations**：勾选此项以激活 URO。
* **Display Debug Update Rate**：调试用，勾选后会在角色头顶显示当前动画的更新频率（例如 `1` 代表每帧更新，`4` 代表每 4 帧更新一次）。

### 2. 配合可见性优化 (Visibility Based Anim Tick Option)

URO 通常需要与网格体的可见性设置打出组合拳，以达到极致优化。找到 **Visibility Based Anim Tick Option**：

* **Always Tick Pose and Refresh Bones**：始终计算（最费性能，通常只给主角用）。
* **Always Tick Pose**：即使不可见，动画图表也在后台运行，但不更新骨骼渲染（适合需要 Root Motion 或精确动画状态逻辑的 AI）。
* **Only Tick Montages When Not Rendered**：不可见时只更新 Montage（常用于确保攻击动作、受击动作的逻辑能播完），忽略普通 Locomotion。
* **Only Tick Pose When Rendered**：**（最激进）** 只要不在屏幕内，彻底停止计算动画。这通常是群演 AI 的首选。

---

## C++ 进阶配置与底层控制

作为 C++ 开发者，你可能需要绕过默认的按屏幕大小（Screen Size）衰减的逻辑，自定义 URO 的触发条件（例如基于 LOD 或特定业务逻辑）。

引擎中负责管理 URO 参数的核心结构体是 `FAnimUpdateRateParameters`。

### 1. 拦截并自定义 URO 参数

你可以通过继承 `USkeletalMeshComponent`，并重写与 URO 相关的虚函数来注入自己的逻辑。最常用的是绑定委托或重写参数生成逻辑：

```cpp
// 在你自定义的 SkeletalMeshComponent 中
virtual void TickUpdateRate(float DeltaTime, bool bNeedsValidRootMotion) override;

```

或者，你可以直接访问并修改网格体的 `AnimUpdateRateParams`：

```cpp
// 假设在你的 Character 或 Component 的初始化阶段
if (USkeletalMeshComponent* MeshComp = GetMesh())
{
    MeshComp->bEnableUpdateRateOptimizations = true;
    
    // 强制开启插值以保证视觉平滑
    MeshComp->AnimUpdateRateParams->bInterpolateSkippedFrames = true;
    
    // 你也可以关掉默认的基于 Root Motion 的强制更新逻辑（如果你的 AI 不需要）
    MeshComp->AnimUpdateRateParams->bShouldPlayRootMotion = false; 
}

```

### 2. 结合 LOD 自定义降频阶梯

UE 默认的 URO 是和 LOD 强绑定的。如果你想自定义“在哪个 LOD 下跳过多少帧”，可以通过修改 `FAnimUpdateRateParameters` 的配置来实现。在较高版本的 UE（如 UE 5.x）中，这部分逻辑被进一步封装，但你依然可以通过 `USkinnedMeshComponent::bEnableUpdateRateOptimizations` 配合自定义的 `TickUpdateRate` 逻辑，强行覆写 `UpdateRate` 变量（比如让 `UpdateRate = 4`）。

---

## 性能分析 (Unreal Insights) 与避坑指南

当你使用 **Unreal Insights** 抓取 CPU Trace 时，开启 URO 后你会发现：

* 在未更新的帧中，`SkeletalMeshComponent::TickPose` 和 `AnimInstance::UpdateAnimation`、`EvaluateAnimation` 的耗时块会**直接消失或变得极小**。
* 你会看到 `FAnimUpdateRateParameters::SetOptimizationSpace` 和负载均衡的消耗，但整体 CPU 占用显著下降。

**使用 URO 的几个典型坑点：**

1. **Root Motion 断层**：
如果角色高度依赖 Root Motion 驱动位移，开启 URO（尤其是较低频率）可能会导致位移计算不精确或卡墙。通常需要在参数中确保 `bNeedsValidRootMotion` 得到妥善处理，或者在播放强逻辑 Montage 时临时关闭 URO。
2. **布料与物理模拟 (Chaos Cloth / Anim Dynamics)**：
跳帧评估会导致物理步长变得不稳定。强烈的插值可能会让依附在骨骼上的物理节点“瞬间弹射”，导致披风或挂件穿模。对于带有复杂物理系统的角色，URO 的降频阈值需要拉长，或者在低频时直接禁用骨骼物理模拟。
3. **动画通知 (Anim Notifies) 丢失或延迟**：
如果 URO 跳过了某几帧，这几帧内的 Anim Notify 会被引擎在下一次实际 Tick 时**批量触发**。这可能会导致音效叠加爆炸、特效延迟生成，或是 GAS 中关键的 `SendGameplayEvent` 时机错位。对于需要精确帧触发的逻辑，建议使用 `Branching Point` 类型的 Notify，或者在设计业务逻辑时不要依赖于视觉表现层的精确帧。