## 1. 概述
  * Unix-like操作系统：**Mac/Ubuntu**  
  * RVM(Ruby Version Manager ruby版本管理工具) (参考网址：https://rvm.io/  或者自己搜索)
  * Rails
  * 开发IDE:RubyMine(需要先安装JDK) 
  * 版本控制系统: Git
  * #required to use `/bin/bash --login` as the command.</br>   
终端->  右键-> 配置文件->  首选项 -> 命令 -> 以shell方式登录命令.

## 2. 安装RVM  
`(参考网址：https://ruby-china.org/wiki/install_ruby_guide)`
```shell
  # only for Mac  安装系统需要的包
$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
$ brew install libxml2 libxslt libiconv

---------------------------------------------------------------
  #for all 安装 RVM
$ gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
$ curl -sSL https://get.rvm.io | bash -s stable
    ## 如果上面的连接失败，可以尝试: 
$ curl -L https://raw.githubusercontent.com/wayneeseguin/rvm/master/binscripts/rvm-installer | bash -s stable
```
```shell
  #载入rvm环境
$ source ~/.rvm/scripts/rvm（或者新开一个终端）
  #修改 RVM 下载 Ruby 的源，到 Ruby China 的镜像(国内镜像更方便，你懂的）
$ echo "ruby_url=https://cache.ruby-china.org/pub/ruby" > ~/.rvm/user/db
  #检查一下是否安装正确
$ rvm -v
```