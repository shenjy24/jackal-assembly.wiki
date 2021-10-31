### 一. 安装 DOSBox

#### 1. 下载 DOSBox Mac版工具

下载地址：https://www.dosbox.com/

网盘地址：链接: https://pan.baidu.com/s/1ReXARqpUiCvSt27-SFTwRw 提取码: 7v0n

#### 2. 安装 DOSBox 

双击dmg文件打开目录，可以将 DOSBox.app 拖入应用程序中。



### 二. 配置 DOSBox

1. 在用户目录下新建 DOSBox 目录

2. 下载汇编工具

网盘地址：链接: https://pan.baidu.com/s/1BfXk8Ivvoof_WQKgQoYtgw 提取码: a7rb

3. 将汇编工具压缩包里的文件全部复制到刚创建的 DOSBox 目录。

4. 前往 `/Users/${用户名}/Library/Preferences`目录，找到 `DOSBox 0.74-3-3 Preferences` 文件，如果没有这个文件则先打开 `DOSBox.app` ，则会自动创建出该文件。在文件中添加如下内容：

   ```
   # 挂载~/DOSBox目录为C盘
   mount C ~/DOSBox
   # 进入C盘（~/DOSBox目录）
   C:
   ```

5. 启动 `DOSBox.app` 程序，则可以使用 debug 命令进行调试。


### 三. 参考资料

[Mac 通过DOSBox搭建汇编环境](https://www.daimajiaoliu.com/daima/47a24f48d100408)

