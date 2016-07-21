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