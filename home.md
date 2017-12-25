## balloon-platform环境搭建
1、环境依赖
mysql 5.7

php 7.0

nginx 1.10.2

node 9.2.1

2、搭建步骤
拷贝root@173.255.245.27:/home/www/code/balloon-platform目录到目标机器

或直接git pull下来

拷贝nginx配置conf.d/balloon.conf到目标机器nginx/conf.d目录下

启动php-fpm

启动nginx

3、安装依赖
```
cd /home/www/code/balloon-platform/src
composer install
npm install
```
4、数据库操作
确保src/.env中的配置数据库名称、用户名称与密码同使用环境一直
src目录下执行
```
php artisan migrate //迁移数据库
php artisan make:admin //设置管理员 用户email admin@dgbuaa.net 密码password
php artisan add:user user_name user_name@email.com password //设置用户
```
管理员可添加设备，更改设备config，浏览数据等；用户只可以浏览数据

5、 数据上传
数据上传为tcp协议,端口为7801-7804，协议参见[protocol](./protocol)
