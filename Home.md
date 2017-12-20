## 简介
气球数据管理平台。
## 项目词典
设备：device  
站点：station  
云端：server    
客户端：client  
用户：user  
管理平台：platform  
数据接收服务：  collector  
配置：config
## 需求

设备上传离散数据或图像数据；   
设备可上传多个多种类型值，用户可自定义数据字段名称；  
用户可通过云端进行设备的配置；  
用户可下载自定义时间段设备数据；  
## 概要设计
设备数据接收服务与管理平台分离，避免互相影响；  
设备数据接收后第一时间文本存储，随后入库，避免数据丢失；  
## 技术选型
管理平台：使用mysql 5.7进行数据存储；使用php 7 + Laravel 5.5；  
管理平台前端：vuejs+highcharts+高德map；  

## 功能拆解
基本模型：station、device、device config，设备配置包含设备基本配置和数据采集字段自定义配置；  
基于角色的管理系统；?  
文件下载：数据格式csv，图片jpg，zip包；    
服务器：vps;  
操作日志：数据库记录用户敏感操作；  
测试、联调、上线；  

## 排期
原型：数据流打通、图表、地图，1.1节前；
升级:数据下载、用户管理；  

## 分工
A：终端  
B：数据接收、管理平台前端  
C：数据库、管理平台整体  

## 参考
Laravel，现代化的PHP框架：http://www.golaravel.com/  
vagrant，虚拟机管理软件，快速部署开发、测试环境：http://www.golaravel.com/laravel/docs/5.1/homestead/