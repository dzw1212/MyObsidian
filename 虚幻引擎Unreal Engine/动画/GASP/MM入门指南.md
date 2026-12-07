# 按功能拆分PoseSearchDatabase

*拆分数据库有助于在处理稀疏数据集时指导运动匹配系统选择正确的动画帧*

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261128234230.png)

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261128234517.png)

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261128235156.png)

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261128235537.png)


# 设置PoseSearchNormalizationSet

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261128235737.png)


![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261128235720.png)


# 添加Chooser按条件返回对应PSD

ChooserTable返回PoseSearchDatabase

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261129005544.png)


# MotionMatching+PoseHistory节点

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261129141925.png)

## 根据角色当前意图生成预测轨迹

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261129141743.png)

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261129141903.png)

## OnUpdate中更新Database

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261129141326.png)

## InterruptMode

中断模式决定了上一帧（以及前一数据库）的延续姿势在当前帧是否仍然有效从而继续选择，还是应该使先前的选择无效；

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261129135912.png)

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261129141153.png)

## 效果

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261129010648.png)

# MM节点内部Warping

与其他混合堆栈节点类型一样，MM节点包含一个可以自定义修改输入变换的子图表；

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261129144027.png)

## OrientationWarping + LegIK

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261129144138.png)

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261129144217.png)


![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261129144316.png)

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261129144345.png)


## StrideWarping

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261129150140.png)

![image.png](https://pic-1315225359.cos.ap-shanghai.myqcloud.com/20261129150215.png)
