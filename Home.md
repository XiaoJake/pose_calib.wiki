[Welcome to the pose_calib wiki!](https://mp.weixin.qq.com/s?__biz=MzU1MjY4MTA1MQ==&mid=2247619087&idx=2&sn=a116987203840e52f35fb9205d2fbd2e&chksm=fbfd393bcc8ab02d8028e96d7b5bff0f1b8b1118ad786f1151747a094f639305f445967eb8bb&mpshare=1&scene=1&srcid=0822qwcDyf3Lw7dCYFHSireU&sharer_sharetime=1661305116066&sharer_shareid=27659cfc69b2d1e23cce8713b78021ba&version=4.0.12.6015&platform=win#rd)

摘要
平面图案标定姿势的选择很少被考虑——但标定精度很大程度上取决于它。本文提出了一种姿态选择方法，可以找到一个紧凑和鲁棒的标定姿态集，并适合于交互式标定。奇异的姿态会导致解决方案不可靠，而减少姿态的不确定度对标定有利的。为此，我们使用不确定性传播原理。
我们的方法利用了一个自识别的标定图案来实时跟踪相机的姿态。这允许迭代地引导用户到目标姿态，直到达到所需的质量水平。因此，只需要一组稀疏的关键帧来进行标定。
该方法在单独的训练集和测试集以及合成数据上进行了评估。我们的方法比可比较的解决方案性能更好，同时需要更少的30%的标定帧。
