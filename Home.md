Welcome to the Tractor_LAN wiki!
这是一个局域网的拖拉机游戏。

使用方法：
1. 编译代码

2. 修改ConsoleHost.exe.config, 之后运行ConsoleHost
把localhost改成运行HOST程序的机器IP
<add baseAddress="net.tcp://localhost:888/TractorHost"/>

3. 修改Tractor\SourceCode\TractorWinformClient\bin\Debug\Duan.Xiugang.Tractor.exe.config
把下面的IP改成您运行HOST程序的机器IP
<endpoint address="net.tcp://10.175.12.13:888/TractorHost" binding="netTcpBinding"

4. 发送TractorWinformClient给玩家， 

5. 玩家就可以开始玩了， 双击，然后F5开始，四个玩家都开始后，大家就可以开始玩了。

这个程序是在下面这个单机游戏的基础上改的。
https://github.com/smallnest/Tractor
