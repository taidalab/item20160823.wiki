1.灵敏度
阀值= [Register Value] * 6.5µV
2.清除中断后盲区时间
范围是:0.5s... 8s
值=[Register Value] *0.5s
3.编程脉冲计数
改变范围是1到4
值=[Register Value] + 1
4.窗口时间
范围是4s... 16s
值= [Register Value] * 4s + 4s
5.移动测试使能位
0 = disable, 1 = enabled
6.中断源
中断源可以是移动监测或ADC过滤.如果是ADC过滤被选的话,中断没14ms被产生.
0 = Motion, 1 = Filter
The Interrupt can be switched off by setting the mask bit to Motion and switching off the motion detector function.
中断可以被关闭通过设置屏蔽位和关闭移动监测功能.
7.ADC电压源
在芯片里面仅仅有一个ADC检测.有以下几个源可以被ADC选择:
PIR Signal, BFP Output = 0
PIR Signal, LPF Output = 1
Chip Supply Voltage = 2
On Chip Temperature Sensor = 3
对于移动监测模式,0或者1已经被选择.
8.Supply Regulator Enable for conventional PIR Detector (2.2V)
Supply a regulated 2.2V on the VREG output.
1 = disabled, 0 = enabled
9.开始自测
Initiates PIR self-test procedure that takes 2seconds to complete.
0 to 1 change = start
10.样板电容值
For different size pyro ceramics, different sample capacitors can be selected for the pyro ceramic test
11.User test-modes
Reserved, program with 0











