`CommonListView` 继承自原生的 UMG `ListView`，因此它们的核心原理是相同的（都基于**数据驱动**和**UI控件复用/虚拟化**）。但 `CommonListView` 在输入路由、焦点管理和状态反馈上做了大量强化。
### 一、 CommonUI ListView 与普通 ListView 的核心区别

| 特性 | 普通 UMG ListView | CommonUI ListView (`CommonListView`) |
| --- | --- | --- |
| **继承关系** | 基类 `UListView` | 继承自 `UListView` |
| **焦点管理 (Focus)** | 需要手动处理手柄焦点，容易出现焦点丢失或卡死的问题。 | **内置高级焦点路由**。与 CommonUI 的激活树（Activation Tree）深度绑定，手柄导航丝滑，且支持离开列表后焦点记忆。 |
| **子项推荐基类** | 普通的 `UserWidget` | 强烈推荐使用 `CommonButtonBase`。配合使用可以自动获得丰富的状态反馈（悬停、选中、按下、禁用等）。 |
| **视觉与状态分离** | 需要自己在蓝图中写逻辑来改变选中或悬停时的颜色/动画。 | 依赖 CommonUI 的 **Style Data Asset**。子项（CommonButton）的状态变化完全由样式数据资产驱动，无需写 UI 逻辑。 |
| **滚动行为** | 默认滚动行为较为基础。 | 针对手柄摇杆和方向键的滚动进行了优化，支持更平滑的滚动动画和焦点对齐（Scroll into view）。 |

**总结：** 如果你只做纯鼠标点击的PC游戏，普通 `ListView` 就够了。但**如果你要支持手柄（Xbox/PS/Switch），或者想要更工程化、无需写大量蓝图就能实现复杂UI状态的列表，`CommonListView` 是绝对的首选。**

### 二、 如何使用 CommonUI 的 ListView

使用 `CommonListView` 的流程和普通 ListView 类似，遵循“数据(Data) -> 列表项(Entry Widget) -> 列表(ListView)”的MVC模式，但重点在于列表项的基类选择。

#### 第一步：创建普通的 Entry Widget（列表项）

1. 创建一个新的 Widget Blueprint（控件蓝图）。
2. 这一次，**直接选择原生的 `UserWidget**`（或者 `CommonUserWidget`，两者在这里表现几乎一样，推荐原生的 `UserWidget` 以保持最轻量级）。
3. 设计你的 UI（比如放一个 Horizontal Box，里面塞几个 TextBlock 显示文本）。
4. **最关键的一步：** 点击顶部的 **Class Settings（类设置）**，在右侧的细节面板中，找到 **Interfaces（接口）**，添加 **`User Object List Entry`** 接口。*(即使没有交互，ListView 也需要通过这个接口把数据传给你的 UI)*。

#### 第二步：编写数据绑定逻辑

1. 依然需要一个继承自 `Object` 的蓝图类（比如 `BP_LogData`）来存放你的纯文本或图标数据。
2. 回到你刚刚创建的 Entry Widget 的事件图表（Event Graph）。
3. 搜索并覆盖接口事件：**`Event On List Item Object Set`**。
4. 把传出来的 `ListItemObject` 转换（Cast）成你的 `BP_LogData`，然后把里面的文本取出来，设置到你的 TextBlock 上。

#### 第三步：配置 CommonListView（务必关闭选中模式）

1. 打开你放置 `CommonListView` 的主 UI 面板。
2. 选中 `CommonListView`，在细节面板的 **List Entries** 中，把 **Entry Widget Class** 设置为你第一步创建的 Widget。
3. **避坑关键设置：** 在细节面板中向下滚动，找到 **Selection（选择）** 分类。
* 将 **Selection Mode（选择模式）** 更改为 **`None`**。
*(如果不改成 None，ListView 依然会默认玩家可能去选中它，从而在后台跑一些不必要的逻辑或引发警告。)*

#### 第四步：添加数据

和之前一样，用蓝图生成你的 `BP_LogData` 对象，然后调用 CommonListView 的 `AddItem` 或 `SetListItems` 扔进去即可。
