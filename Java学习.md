### 一、Java的内存区域
    JVM内存区域可以分为两部分
      1)、线程隔离区: 虚拟机方法栈、本地方法栈、程序计算器
      2)、线程共享区：方法区、JVM堆

![](https://github.com/huwhy/java-study/blob/master/images/jvm-mem.png?raw=true)

    1. 虚拟机方法栈存放 局部变量表、操作数栈、动态链接、方法返回地址；每个方法执行就对应着一个栈桢的入栈出栈。
       期中局部变量表里存入方法的参数及局部变量
    2. 
  