程序安装过后请及时**删除install目录**和**修改默认账号密码**

## 接口添加

接口添加示例请参考系统内置的API接口，需要注意的一点，`接口路径`为**相对路径**

例如你添加了一个随机一言接口，接口文件路径为`api/yiyan/index.php`，你只需要填写`api/yiyan`即可

## 开启登录告警

前往server酱注册账号，在后台`站点信息` - `Server酱Key`一栏填写`sendkey`即可
![image](https://user-images.githubusercontent.com/31686695/148489456-5d32b91a-26f8-40be-a519-4b18091106b8.png)

## 开启最新请求数据

在后台`站点信息` - `日志路径`一栏填写日志文件的**绝对路径**，示例如下
```
/var/log/httpd/access.log
```

## 开启调用数

需要在每个API头部引用
```php
include '../black.php';
$path = __FILE__;
$test = explode('\\',$path);
$path = $test[count($test)-3]."/".$test[count($test)-2];
file_get_contents('http://'.$_SERVER['HTTP_HOST'].'/getCount?id='.$path);";
```

待编写...
