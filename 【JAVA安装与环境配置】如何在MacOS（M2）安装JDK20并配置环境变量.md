# 一、JDK下载及安装
## 1.下载JDK
通过Oracle官网下载JDK，本文档以最新版jdk20为例

**jdk下载地址**：https://www.oracle.com/java/technologies/downloads/
![image](https://user-images.githubusercontent.com/67773721/236598181-e046080b-f934-4261-b688-ed9a58277ae3.png)
## 2.JDK安装
在下载路径中找到下载好的jdk文件：**jdk-20.0.1.jdk**

将jdk文件夹拷贝至java安装目录：/Library/Java/JavaVirtualMachines

在终端执行以下命令检查java是否安装完成

`java -version`
# 二、环境变量配置
## 1.终端配置JAVA_HOME和PATH变量
打开终端，输入以下命令打开.bash_profile文件
`vim ~