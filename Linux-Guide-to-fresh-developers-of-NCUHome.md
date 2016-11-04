# 写给开车部的linux guide

不想看这么长？[直接点我](#写在最后)

写这个纯属无聊- -给各位开<del>车</del>发部的安利Linux。

首先各位一定想知道，啥是Linux，简单的说，Linux是Linus在不满GNU hurd龟速开发进度的情况下自己写的一个开源内核，之后和GNU的自由软件一起，拼接成的操作系统。因此现在说的Linux系统实际上应该说GNU/Linux。时至今日，linux已经拥有了各种各样的发行版，又有着各自的社区，X系统也发展的很完善了，足以应付我们日常的各种开发（除了Apple邪教）。

![Linus](https://raw.githubusercontent.com/tyan-boot/tyan-boot.github.io/master/image/linus.jpg)

↑Linus

上面提到了“Linux发行版”这个概念，那么啥是发行版呢，百度百科这么写的

>Linux 主要作为Linux发行版（通常被称为”distro”）的一部分而使用。这些发行版由个人，松散组织的团队，以及商业机构和志愿者组织编写。它们>通常包括了其他的系统软件和应用软件，以及一个用来简化系统初始安装的安装工具，和让软件安装升级的集成管理器。大多数系统还包括了像提供GUI界面的XFree86之类的曾经运行于BSD的程序。 一个典型的Linux发行版包括：Linux内核，一些GNU程序库和工具，命令行shell，图形界面的X Window系统和相应的桌面环境，如KDE或GNOME，并包含数千种从办公套件，编译器，文本编辑器到科学工具的应用软件。

简单的说，就是有一群人，自己维护了一个由GNU组件和linux内核组成的系统，然后发布出来，供其它人方便的实用。现在不同的发行版可能有几百个，常见/用的大概有十几个的样子。那么问题来了，常用的有哪几个？初学者选哪个？

常见的大概有这么几个：
* Ubuntu （变种：Kubuntu,Lubuntu,Xubuntu，Kylin等）
* Debian
* CentOS
* Fedora
* ArchLinux （及其变种ArchStrike）
* Kali Linux
* Gentoo
* OpenSuSE
* slackware
* Red Hat
* SteamOS（滑稽）
* LFS（大滑稽）

上面这么多你自个<del>谷歌</del>百度一下就会蹦出官网。哦对，直接检索名字，别搞个“Ubuntu简体中文绿色免安装破解版下载”啥的幺蛾子。

上面这么一大堆，不知道你们看晕没- -你估计想问，哪个最好？事实上，没用什么是好不好的，只有用不用得惯的问题。下面我讲几个重要的，你们自个看着选一下。

## Ubuntu
貌似是世界上用的最多的？这货的优点就是，<del>用的人多！</del>拆箱即用，安装方便快捷，不少新人第一选择就是这个（我第一选择是Fedora，后来用了Ubuntu，没几个星期就换Arch至今了），这货安装完可以不怎么配置就直接用，友好的界面，大量的用户群和强大的社区支持，可以让你在出问题的时候很快找到解决办法，内置的一个新立德软件中心，可以让你在无需命令行的情况下安装各种软件。同时有很多不提供源码的软件都只提供ubuntu的安装包，steam也推荐用ubuntu。

至于缺点，太臃肿，老年机跑不起来的。万年不变的内部错误，至少在我五年前用的时候就是，动不动就报个内部错误，然后还无法解决，到现在也是这样子的。开机速度嘛，参考部长那天讲数据库的时候的开机速度。

至于他的变种，只是桌面环境不同罢了，现在ubuntu用的是unity桌面，以前是gnome。他的三个变种用的桌面是KDE,lxde和xfce4，最后一个麒麟则是针对中国用户出的中文版。

![Ubuntu](https://raw.githubusercontent.com/tyan-boot/tyan-boot.github.io/master/image/ubuntu.jpg)

Ubuntu

## Debian

debian这个我基本没怎么用过，服务器上用的比较多，和ubuntu是有点关系的，同样都是apt系的包管理器，部分情况下源也可以混用。
最重要的是，debian默认是不带桌面的，你安装完可能只会看到黑黑的界面，然后可能你都不知道怎么登陆系统- -||

鉴于我没怎么用过，不好评价，反正和ubuntu是有点类似的，最小安装的情况下缺的东西较多，需要自己安装桌面，配置各种环境，新手可能，，，，不容易搞定。当然好像也有自带桌面的版本。下面丢个图片。可能你看起来觉得和ubuntu一样，那是因为，图片上用的是gnome桌面，ubuntu以前也是gnome，再加上unity和gnome也有点点相似。

![Debian](https://raw.githubusercontent.com/tyan-boot/tyan-boot.github.io/master/image/debian.jpg)


## CentOS

服务器上用的很多的一个发行版，全程是，社区企业操作系统，看名字你就知道是干啥用的了，不过这并不代表你不能拿来自己用，他也是免费的。

CentOS在服务器上有很广泛的应用，用户群也不少，有啥问题同样可以google到，不过拿来当做桌面版本用的话，我也没用过，我基本上只在服务器上用CentOS，个人更偏向systemd版本的CentOS 7. 当然CentOS也是很稳定的一个发行版。

CentOS用的则是yum包管理器，好像还有个新的，忘记叫啥了，centos主要有6.x和7.x两大版本，5.x太老了就go die吧。两个的区别是，前者用sysvinit，后者用的是systemd。啥，你问我这是啥玩意，以后你就知道了。

同样的，CentOS默认最小安装也不带桌面的，需要自己安装想要的桌面，然后配置一些软件，当然也有带xfce和lxde桌面的版本可以选择。
图片是xfce版本的centos。

![CentOS](https://raw.githubusercontent.com/tyan-boot/tyan-boot.github.io/master/image/centos.jpg)


## Fedora和Red Hat
为啥把这两个放在一起说呢，首先Red Hat很早就出现了，当Red Hat 9.0发布之后，官方就停止了Red Hat的开发，而出现了两个分支，Fedora和Red Hat Enterpr Linux（RHEL），前者面向桌面使用，后者是给服务器用的收费支持的发行版。

同时Fedora也是试验场，新的技术会首先用在Fedora上，等技术稳定可以用的时候，将会考虑合并到RHEL当中。虽然Fedora是试验场，但这不代表他不稳定，他也是可以拿来稳定使用的版本，更新周期为半年一次。

和Ubuntu一样，Fedora基本上也算是开箱即用的一个版本，装完直接就有现成的桌面环境可以使用，不过没有ubuntu的软件商店这功能，需要什么同样是用包管理器去安装。图为fedora。同样是gnome。

![fedora](https://raw.githubusercontent.com/tyan-boot/tyan-boot.github.io/master/image/fedora.jpg)


## ArchLinux
arch和上面最大的区别就是，arch是滚动发行版，即软件和系统不定期会更新，基本上有新的版本出来就会第一时间加到软件仓库里面，包括内核，截至我写这篇的时候，arch的内核已经滚到了4.8.x了，而且很快就要上4.9 lts版本了。

同时arch也是一个高自定义，轻量级的发行版，你可以自己定义系统需要安装什么，更改你想要的任何部分，默认安装完也很小，不足1G，你想要啥就装啥，ABS和AUR的存在使得arch能够拥有巨量的软件，large已经不能形容了，huge也不足以形容。当然高自定义带来的问题就是，新手不友好，安装没有图形界面，需要你自己去操作分区，安装系统，设定引导，一切都得你来！好在有无数用户的共同努力维护的arch wiki来指导你一切。

这是一个面向高级用户的发行版，你如果想试试也可以，只要你有耐心去看wiki上的介绍和帮助。

至于他的变种archstrike，你百度可能搜不到任何有用的信息，因为他是新出的，基于arch linux的黑客发行版，集成很多渗透注入等hack工具。在中国不懂的话你安装不上的，原因参考本博客上一篇。

最后，来跟我念，Arch大法好！万物基于Arch！

## Kali Linux

这是一个backtrack的代替项目，和archstrike一样，也是一个面向hack的发行版，安装完即可用，自带图形界面，不过貌似官方给的ISO不支持UEFI启动，需要自己手动改改

## Gentoo

gentoo和archlinux同样都是滚动发行版，不一样的是，后者除了ABS和AUR之外，不需要你去编译什么东西，直接用包管理器去下载安装即可。而前者从你安装系统，到安装软件，全部需要你手动编译安装，内核都需要你去配置然后编译安装，相比arch来说，gentoo更加激进的滚动，你不需要等官方去准备新的版本，自己就可以下载源码包安装。

即便是gentoo，安装的时候好像也会提供一个现成的微环境，集合常用工具来让你编译其他的东西。

## OpenSuSE

这货没怎么用过，只在服务器上用过，不过也是可以拿来做桌面系统的，也不麻烦，貌似也是自带桌面？和SuSE的最大区别就是，后者收费- -。

## slackware

没听过，没用过，有问必答不知道，下一个

## LFS
lfs全程是Linux From Scratch，这货只给你一本PDF手册，告诉你应该去哪里下载xx包，怎么配置，然后你自己编译吧23333，他都不给你一个像gentoo的stage包，反正，自己动手，丰衣足食！

## SteamOS

你爱Steam吗？你想一边写代码一边完steam吗？还等什么，不要三四千，不要九九八，G胖带回家！快来装steamos吧！

## 写在最后
上面说了一大堆废话，实际上还是没说到底怎么安装- -等有空再说怎么安装，怎么和蜡鸡win10双系统，多系统，想怎么搞就怎么搞。
至于新手入门，ubuntu或者fedora吧。现成桌面= =

<del>妹子来装linux免费，汉子一次10块</del>