运动匹配节点可通过模式（如骨骼的位置和速度）查询角色通道，并基于存储在 数据库（Database） 资产中的一组动画数据，做出动画姿势选择，相比传统的状态机或混合逻辑，运动匹配角色动画结果对Gameplay系统的反应性和响应性更佳；

## 启用 Pose Search插件

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261123232351.png)

## 姿势搜索模式 Pose Search Scheme

该资产**定义了比较标准**：要比较哪些骨骼、位置、速度、轨迹采样，以及相应权重；

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261123233138.png)

为运动设置预配置了两个通道：

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261123233648.png)

### 轨迹通道 Trajectory Channel

通过轨迹（Trajectory）通道，你可以在运动轨迹组件（Motion Trajectory Component）上设置要取样的点，以便进行姿势选择；

建议你**使用尽可能少的样本**。虽然样本越多，为运动匹配节点提供的数据越准确，但是这样会使系统的结果失真；

### 姿势通道 Pose Channel

为运动匹配系统设置骨骼定义，以将姿势与查询系统进行匹配；

姿势通道可以将任何骨骼用作参考点：
	对于移动运动匹配动画系统，需要选择对跟踪动作相关运动数据有用的一对骨骼，如角色的双脚；
	在替代系统中，如攀爬系统，需要选择所含数据更具价值的骨骼，如角色的手骨；

可以向运动数据库配置资产添加更多通道，但更多的通道和通道内样本在运行时将消耗更多性能；


## 姿势搜索数据库 Pose Search Database

基于创建的PSS，**以可供运动匹配节点选择的格式存储角色动画数据**；

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261123235403.png)

*在运动匹配设置中被用于移动的动画必须包含根运动，且动画序列必须启用了根运动属性*

