#怎样使用

##目录结构
```
+ www/
    - application/
        + controllers/
        + models/
        + views/
            - 控制器名文件夹/
            - header.php
            - footer.php
    - config/
        + config.php
    - DATA/
        + Avatar/
        + Data/
        + Problems/
        + Users/
        + aboutSuggest.xml
    - fastphp/
    - public/
        + images/
        + language/
        + Addtion.php
        + favicon_32*32.ico
        + JudgeOnline.css
        + Menu.php
    - script/
        + js/
        + lib/
    - Submit/
        + check/
        + 提交号文件夹/
    - .htaccess
    - index.php
```

##www部分

##服务器测评部分
```
cd judge
./install.sh && bin/judged
#judged为守护进程，executor和compiler必须放在与judged同级目录下
```

##生成器部分
**编译项目前请先确保以下几点：**
>1. 编译器需支持c++11标准（windows下，若使用Visual Studio，请使用2010以上版本，2010不清楚；若是dev c++，请使用5.6以后的版本；linux/unix下，若使用g++，请保证是g++ 4.8之后的版本，其余编译器(如clang)请参考官网提供的信息）
>2. vc++6.0不支持，已经淘汰了
>3. vc++6.0不支持，已经淘汰了
>4. vc++6.0不支持，已经淘汰了
>5. 若想输出部分解析信息，可将config.h文件中的\_\_TEST\_\_置为0以外的值

windows: 
```
#未提供项目结构，比如vs中的sln文件
#建立项目前，首先使用提供的bat文件，转换文件编码和换行符
#使用ide建立项目后，无特殊要求，仅需将头文件(.h)放入头文件夹，源文件(.cpp)放入源文件夹即可
```
linux/unix: 
```
#已提供Makefile，依赖g++
make
./generator 参数1 参数2 ...
```