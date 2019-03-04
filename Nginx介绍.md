#Nginx 介绍

### Nginx是什么

  Nginx（engine x）是一个Web服务器，用作**反向代理**，**负载均衡器**，**邮件代理**和**HTTP缓存**。

### 正向代理和反向代理

* 正向代理
  
    * 正向代理是什么 

    >    它代理的是客户端。它是一个位于客户端和原始服务器之间的服务器，为了从原始服务器取得内容，客户端向代理发送一个请求并指定原始服务器，然后代理向原始服务器转交请求并将获得的内容返回给客户端。客户端必须要进行一些特别的设置才能使用正向代理。例如浏览器翻墙访问Google。
    
    ![blockchain](https://upload-images.jianshu.io/upload_images/6807865-2cede76e2384c39f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/349/format/webp)
    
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
  
### 负载均衡
* 负载均衡是什么
  > 当一台服务器的单位时间内的访问量越大的时候，服务器的压力会越大。当一台服务器压力大得超过自身的承受能力的时候，服务器会崩溃。为了避免服务器崩溃，让用户有更好地体验，我们通常通过负载均衡的方式来分担服务器的压力。那么什么是负载均衡呢？我们通过建立很多个服务器，把这些服务器组成一个服务器集群，然后，当用户访问我们网站的时候，先访问一个中间服务器，再让这个中间服务器在服务器集群中选择一个压力较小的服务器，然后将该访问请求引入该选择的服务器。这样，用户的每次访问，都会保证服务器集群中的每个服务器的压力趋于平衡，分担了服务器压力，避免了服务器崩溃的情况。负载均衡就是采用反向代理的思想。

* nginx 实现负载均衡的分配策略
  * 轮询
    * none(默认轮询)
    * weight(按权重轮询)    
  * ip_hash

https://www.cnblogs.com/ftl1012/p/9570846.html
https://www.jianshu.com/p/6215e5d24553
https://www.jianshu.com/p/bed000e1830b
https://blog.csdn.net/qq_2300688967/article/details/81261461
https://docs.nginx.com/nginx/admin-guide/load-balancer/http-load-balancer/
https://blog.csdn.net/wy757510722/article/details/75267431
https://blog.csdn.net/liutengteng130/article/details/46724081