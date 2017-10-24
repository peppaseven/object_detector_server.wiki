欢迎使用object classify&detection sample codes.
对于object classify，需要安装大量的python依赖。首先，需要保证如下几点：
1. python工作环境。支持python2.7&python3.6。
2. tensorflow工作环境。
3. flask+gunicorn+nginx，提供了配置方法。

由于object detection在树莓派有限的硬件环境下工作性能太差，虽然本程序进行过### # **预热及优化**，如果想测试，在类似树莓派3b之类soc上，请使用object classify server。基本可以达到单张图片识别2s左右的性能。在i3/i5以及72核心的刀片服务器都测试过，windows7自带相片1s可以达到3帧或者以上，未用GPU的环境验证。

本实例主要提供单张图片的打标，后期会提供阿里云一样的接口，方便开发中测试。当然，用开源的，训练好的模型仅仅是好玩而已，没有多少实用价值。

Just for fun!

 
