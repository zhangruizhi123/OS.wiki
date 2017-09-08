# 如何让自己的代码子PC上裸跑？

   
   当我们使用电脑的时候是否有想过电脑内部是什么样？代码是如何被计算机执行的？为嘛我们自己编写的程序不能直接在没有安装操作系统的电脑上运行？下面我我们就一起来看下自己编写的程序如何在电脑上裸奔吧。  
   第一：环境的配置
        不知道在你的电脑上是否安装过 “VMware” 安装过的就更好，没有安装的，自己网上下载并安装，对大家来说都是小菜一碟。然后在VMware中 文件->新建虚拟机 ![x新建](https://github.com/zhangruizhi123/IMGB/blob/master/news.png)![](https://github.com/zhangruizhi123/IMGB/blob/master/shaohou.png)安装完后就得到了一个没有任何系统的虚拟主机。

   第二：下载文件
       [文件系统和软盘的下载](https://github.com/zhangruizhi123/IMGB/blob/master/IOS.zip)

   第三：配置软盘和文件系统
      ![](https://github.com/zhangruizhi123/IMGB/blob/master/jj.jpg)
   第四：运行
      ![](https://github.com/zhangruizhi123/IMGB/blob/master/run.jpg)
   不是道你是否看到效果，将安装的文件系统挂载到window文件系统下会发现文件系统中有一个kernel.bin文件，而界面上显示的就是该文件运行的结果，并且该文件就是linux通用的执行文件结构ELF文件。
  **_[项目源码](https://github.com/zhangruizhi123/OS) 由于最近才刚刚开始，很多地方还不完善。