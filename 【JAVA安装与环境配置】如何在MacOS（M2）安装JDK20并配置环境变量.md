# 一、JDK下载及安装
## 1.下载JDK
通过Oracle官网下载JDK，本文档以最新版jdk20为例，选择**ARM64 Compressed Archive**下载

**jdk下载地址**：https://www.oracle.com/java/technologies/downloads/
![image](https://user-images.githubusercontent.com/67773721/236598181-e046080b-f934-4261-b688-ed9a58277ae3.png)
## 2.JDK安装
在下载路径中找到下载好的jdk文件：**jdk-20.0.1.jdk**

将jdk文件夹拷贝至java安装目录：/Library/Java/JavaVirtualMachines

在终端执行以下命令检查java是否安装完成

`java -version`

如果已成功安装jdk，将看到以下输出

```
java version "20.0.1" 2023-04-18
Java(TM) SE Runtime Environment (build 20.0.1+9-29)
Java HotSpot(TM) 64-Bit Server VM (build 20.0.1+9-29, mixed mode, sharing)
```
# 二、环境变量配置
## 1.终端配置JAVA_HOME和PATH变量
打开终端，输入以下命令打开.bash_profile文件

`vim ~/.bash_profile`

按下i键进入Insert模式，输入以下命令

```
JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk-20.0.1.jdk/Contents/Home
PATH=$JAVA_HOME/bin/:.
CLASSPATH=$JAVA_HOME/lib/tools.jar:$JAVA_HOME/lib/dt.jar:.
export JAVA_HOME
export PATH
export CLASSPATH
```

按下esc键退出Insert模式，按下：键并输入wq！保存并退出

随后在终端内输入以下命令使配置生效：

`source ~/.bash_profile`

## 2.验证环境变量
在终端内输入以下命令：

`echo $JAVA_HOME`

若出现JAVA安装路径，则代表环境变量配置成功