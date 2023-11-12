# 一、安装Homebrew
## 1.1 访问Homebrew官网
打开[Homebrew](https://brew.sh/)官网，找到官方bash安装命令

`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

## 1.2 使用MacOS终端安装Homebrew
打开MacOS的终端，输入以上安装命令并回车

输入系统密码后再次回车，安装程序将自动完成

## 1.3 检验安装是否成功
此时重启终端并输入命令`brew -v`会提示`zsh: command not found: brew`，是因为Homebrew的环境变量还未配置

# 二、Homebrew环境变量配置
## 2.1 MacOS系统下的环境变量
a. /etc/profile

b. /etc/paths

c. ~/.bash_profile

d. ~/.bash_login

e. ~/.profile

f. ~/.bashrc

说明：

1. 其中a和b是系统级别的，系统启动就会加载，其余是用户接别的。

2. c,d,e按照从前往后的顺序读取，如果c文件存在，则后面的几个文件就会被忽略不读了，以此类推。

3. ~/.bashrc没有上述规则，它是bash shell打开的时候载入的。

4. 建议在c中添加环境变量，以下也是以在c中添加环境变量来演示的。

## 2.2 添加环境变量
1. 打开终端，在命令行中输入`sudo vim ~/.bash_profile`

2. 在打开的bash_profile文件中添加一行命令（命令行模式中按i进入Insert模式）：

3. `export PATH="/opt/homebrew/bin:$PATH"`

4. 按下esc键退出Insert模式，在命令行模式中输入:wq保存并退出

5. 在命令行中输入`source ~/.bash_profile`激活修改后的bash_profile文件

## 2.3 检查是否安装成功
此时打开终端，输入`brew -v`即可正常显示已安装的Homebrew版本号

