
Build Github Wiki
paul_华   2016-05-29 15:47:23阅读数：0
Github Wiki非常适合当作个人知识管理系统使用，结合gollum，可在离线情况下查看wiki信息。
导读
构建 Github Wiki
Mardown语法介绍
安装 gollum
笔记本
    工欲善其事，必先利其器。作为一名互联网从业者(码农)来说，不断学习是最基本的要求，所以选择一款(多款)称心的笔记本就尤为重要。为了方便个人知识的管理，我选择了：Github Wiki + 印象笔记 + Git(开源中国) + 博客，这个组合可以满足跨平台同步、版本管理、三层以上分类、导航、图片表格、字体设置、布局简单等要求。本篇文章主要介绍Github Wiki的构建、Markdown语法、gollum安装。

Git是一个分布式版本控制系统，Github的东西都是公开的，每个人都可以无偿获取，当然也可以付费创建私有项目，下面就开始我们的Github wiki创建：
注册 Github 账号、登录
创建一个新的仓库(New Repository)
图1

点击wiki，new first page(每个项目都对应一个wiki，我们单独创建一个项目workspace作为wiki系统使用)
图2

在编辑框内填写信息，点击save page,（同理点击New Page就可以创建新页面，以后所有的页面都是这样的方式创建，页面存放在Pages下)
图3

点击 Add a custom sidebar（wiki的导航栏，快速定位到其他页面，非常重要）
图5

编辑sidebar文件，选择Markdown模式，Markdown语法在后面介绍，效果如图7
图7


编辑footer (作用整个wiki)
图8

Markdown语法介绍（可以参考  Markdown语法 ）

表示字体大小： # First size，## Second size
表示字体加粗：** 加粗 ** 或者 -- 加粗 --
表示字体斜体：* 斜体 * 或者 - 斜体 -
表示字体删除线：~~ 删除线 ~~
代码块：``` 代码 ```
添加链接：[链接名称](链接地址）
字体列表：- 清单 或者 *
任务清单：- [ X ] 列表
示例如下：
图9

    Github的Wiki系统就是基于gollum的，简单实用，直接集成了git，不需要数据库，可以在本地编辑查看网页，也可以同步到远程github仓库。



安装gollum( gollum安装教程 )
根据自己的系统找到对应的安装教程，我的是OS X 10.11.3
clone一个项目到本地 git clone "username@xxx.git"
brew install icu4c
gem install charlock_holmes -- --with-icu-dir=/usr/local/opt/icu4c
gem install gollum
如果出现错误：Errno::ECONNRESET: Connection reset by peer - SSL_connect (https://rubygems.org/specs.4.8.gz)  wiki
解决方法( 参考解决方法 ​)：
sudo gem sources --remove https://rubygems.org/
sudo gem sources -a https://ruby.taobao.org/
sudo gem sources -l
cd 到clone的git项目目录，执行gollum,输入127.0.0.1:4567就可以在本地查看编辑wiki

图片



为什么选择 印象笔记 + 私有Git + Github Wiki + 博客？
印象笔记和私有Git用来存放个人及工作相关的非公开内容，在工作中用到的工具、遇到的技术难题、工作生活感悟等梳理总结后发布到公开的Github和博客上。下图是我的笔记目录：




