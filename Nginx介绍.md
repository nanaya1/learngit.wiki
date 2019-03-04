#Nginx 介绍

### Nginx是什么

  Nginx（engine x）是一个Web服务器，用作**反向代理**，**负载均衡器**，**邮件代理**和**HTTP缓存**。

### 正向代理和反向代理

* 正向代理
  
    * 正向代理是什么 

    >    它代理的是客户端。它是一个位于客户端和原始服务器之间的服务器，为了从原始服务器取得内容，客户端向代理发送一个请求并指定原始服务器，然后代理向原始服务器转交请求并将获得的内容返回给客户端。客户端必须要进行一些特别的设置才能使用正向代理。例如浏览器翻墙访问Facebook。
    
    ![blockchain](https://upload-images.jianshu.io/upload_images/6152595-d78bb9a776bbe12b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
    
    * nginx 配置

    ```
        ...
        server {
            resolver 192.168.0.1;
            location / {
                    proxy_pass http://$http_host$request_uri;
            }
        }
        ...
    ```
    > 其中， 
    resolver表示DNS服务器 
    location表示匹配用户访问的资源，并作进一步转交和处理，可用正则表达式匹配 
    proxy_pass表示需要代理的地址 
    `$http_host` 表示用户访问资源的主机部分 
    `$request_uri` 表示用户访问资源的URI部分

    如，访问`http://nginx.org/download/nginx-1.6.3.tar.gz`，则`$http_host=nginx.org`，`$request_uri=/download/nginx-1.6.3.tar.gz`。
    对于正向代理，只是对用户的访问进行一个转发，不做其他处理。

* 反向代理
  
  * 反向代理是什么 
    >它代理的是服务端。它将请求转发给内部网络上的服务器，并将从服务器上得到的结果返回给网络上请求连接的客户端，此时代理服务器对外就表现为一个服务器。

    ![blockchain](https://upload-images.jianshu.io/upload_images/6152595-ad86af969bb284a6.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

  * nginx 配置
  
    ```
    ...
    server {
        server_name www.baidu.com;
        location / {
                proxy_pass http://www.sina.com.cn/;
        }
    }
    ...
    ```
    > 其中，
    server_name字段用于匹配用户访问资源的主机名称
    proxy_pass字段同样表示转交的访问
  
    如，访问`http://www.baidu.com`时，proxy_pass会将网址替换为`http://www.sina.com.cn`。
* 总结
  > 对于正向代理，Nginx没法控制用户访问的资源，对于所有访问只管转发。这对于内网需要管理网络访问来说肯定是不行的。而对比反向代理，是可以控制用户访问的网络资源的。只代理允许访问的网址，不允许访问的网址到了代理服务器也出不去。

  ```
  参考blog：https://blog.csdn.net/u010039418/article/details/80011127
  ```
  
### 负载均衡器
*