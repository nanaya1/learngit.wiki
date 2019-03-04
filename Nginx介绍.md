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
  
    如，访问`http://www.baidu.com`时，proxy_pass会将网址替换为`http://www.sina.com.cn`
  * 作用

    ① 保护网站安全：任何来自Internet的请求都必须先经过代理服务器 
    ![](https://simg.open-open.com/show/7dab1327f574fb5bdd3871fd4c60a3ed.jpg) 
    ② 实现负载均衡：充当负载均衡服务器均衡地分发请求，平衡集群中各个服务器的负载压力 
    ![](https://simg.open-open.com/show/aacebc1a38b6d3ae78a5da94f592f9b9.jpg)
    
    ③ 通过配置缓存功能加速Web请求：可以缓存真实Web服务器上的某些静态资源，减轻真实Web服务器的负载压力
    ![](https://simg.open-open.com/show/2d39f2e22e1d638802969b212cdf5191.jpg)
    
* 总结
  > 对于正向代理，Nginx没法控制用户访问的资源，对于所有访问只管转发。这对于内网需要管理网络访问来说肯定是不行的。而对比反向代理，是可以控制用户访问的网络资源的。只代理允许访问的网址，不允许访问的网址到了代理服务器也出不去。

  ```
  参考blog：https://blog.csdn.net/u010039418/article/details/80011127
  ```
  
### 负载均衡
* 负载均衡是什么
  > 当一台服务器的单位时间内的访问量越大的时候，服务器的压力会越大。当一台服务器压力大得超过自身的承受能力的时候，服务器会崩溃。为了避免服务器崩溃，让用户有更好地体验，我们通常通过负载均衡的方式来分担服务器的压力。那么什么是负载均衡呢？我们通过建立很多个服务器，把这些服务器组成一个服务器集群，然后，当用户访问我们网站的时候，先访问一个中间服务器，再让这个中间服务器在服务器集群中选择一个压力较小的服务器，然后将该访问请求引入该选择的服务器。这样，用户的每次访问，都会保证服务器集群中的每个服务器的压力趋于平衡，分担了服务器压力，避免了服务器崩溃的情况。负载均衡就是采用反向代理的思想。

* nginx 实现负载均衡的分配策略
  * Round Robin (轮询)
    * none(默认轮询)

         把每个请求按顺序逐一分配到不同的server，如果server挂掉，能自动剔除。
        ```
        upstream  myapp {   
            server   srv1.example.com; 
            server   srv2.example.com;  
            server   srv3.example.com;  
        }
        ```
    * weight(按权重轮询)
    
        权重数据越大，被分配到请求的几率越大；该权重值，主要是针对实际工作环境中不同的后端服务器配置进行配置的。比如说有些服务器的硬件配置高，比重就会比较大一点。
        ```
        upstream  myapp {   
            server   srv1.example.com weight=1; 
            server   srv2.example.com weight=2;  
            server   srv3.example.com weight=3; 
        }

        ```
        ![](https://images2015.cnblogs.com/blog/398358/201602/398358-20160202133753382-1863657242.jpg)
  * Least Connections(最少连接)
    
    使用最少连接负载均衡时，nginx试图尽量不给负荷较高的应用服务器增加过度的请求， 而是分配新请求到相对空闲的服务器实例。
    nginx中通过在服务器集群配置中使用 least_conn 指令来激活最少连接负载均衡方法：
    ```
    upstream myapp {
        least_conn;
        server srv1.example.com;
        server srv2.example.com;
        server srv3.example.com;
    }
    ```
  * ip_hash

    每个请求会按照访问ip的hash值分配，这样同一客户端连续的Web请求都会被分发到同一server进行处理，可以解决session的问题。如果server挂掉，能自动剔除。
    ```
    upstream myapp {
        ip_hash;
        server srv1.example.com;
        server srv2.example.com;
        server srv3.example.com;
    }
    ```
    ![blockchain](https://images2015.cnblogs.com/blog/398358/201602/398358-20160201162405944-676557632.jpg)

    根据服务器的本身的性能差别及职能，可以设置不同的参数控制。
    down 表示负载过重或者不参与负载

    weight 权重过大代表承担的负载就越大

    backup 其它服务器时或down时才会请求backup服务器

    max_fails 失败超过指定次数会暂停或请求转往其它服务器

    fail_timeout 失败超过指定次数后暂停时间

###  Web缓存
* 是什么

    Web缓存技术的基本思想是利用客户访问的时间局部性原理，对客户已经访问过的内容在Nginx服务器本地建立副本，这样在一段时间内再次访问该数据，就不需要通过Ｎginx服务器再次向后端服务器发出请求，所以能够减少Ｎginx服务器与后端服务器之间的网络流量，减轻网络拥塞，同时还能减小数据传输延迟，提高用户访问速度。同时，当后端服务器宕机时，Nginx服务器上的副本资源还能够回应相关的用户请求，这样能够提高后端服务器的鲁棒性(robust)。

* nginx 配置

    只需要两个命令就可以启用基础缓存： proxy_cache_path和proxy_cache。

    proxy_cache_path用来设置缓存的路径和配置，proxy_cache用来启用缓存。

    ```
    proxy_cache_path /path/to/cache levels=1:2 keys_zone=my_cache:10m max_size=10g inactive=60m
    use_temp_path=off;
    server {
        ...
        location / {
        proxy_cache my_cache;
        proxy_pass http://my_upstream;
        }
    }
    ```
    proxy_cache_path命令中的参数及对应配置说明如下：
    ```
    1.用于缓存的本地磁盘目录是/path/to/cache/

    2.levels在/path/to/cache/设置了一个两级层次结构的目录。将大量的文件放置在单个目录中会导致文件访问缓慢，所以针对大多数部署，我们推荐使用两级目录层次结构。如果levels参数没有配置，则NGINX会将所有的文件放到同一个目录中。

    3.keys_zone设置一个共享内存区，该内存区用于存储缓存键和元数据，有些类似计时器的用途。将键的拷贝放入内存可以使NGINX在不检索磁盘的情况下快速决定一个请求是HIT还是MISS，这样大大提高了检索速度。一个1MB的内存空间可以存储大约8000个key，那么上面配置的10MB内存空间可以存储差不多80000个key。

    4.max_size设置了缓存的上限（在上面的例子中是10G）。这是一个可选项；如果不指定具体值，那就是允许缓存不断增长，占用所有可用的磁盘空间。当缓存达到这个上线，处理器便调用cache 
    manager来移除最近最少被使用的文件，这样把缓存的空间降低至这个限制之下。

    5.inactive指定了项目在不被访问的情况下能够在内存中保持的时间。在上面的例子中，如果一个文件在60分钟之内没有被请求，则缓存管理将会自动将其在内存中删除，不管该文件是否过期。该参数默认值为10分钟（10m）。注意，非活动内容有别于过期内容。NGINX不会自动删除由缓存控制头部指定的过期内容（本例中Cache-Control:max-age=120）。过期内容只有在inactive指定时间内没有被访问的情况下才会被删除。如果过期内容被访问了，那么NGINX就会将其从原服务器上刷新，并更新对应的inactive计时器。

    6.NGINX最初会将注定写入缓存的文件先放入一个临时存储区域， use_temp_path=off命令指示NGINX将在缓存这些文件时将它们写入同一个目录下。我们强烈建议你将参数设置为off来避免在文件系统中不必要的数据拷贝。use_temp_path在NGINX1.7版本和NGINX Plus R6中有所介绍。
    ```

* nginx缓存特性

    当无法从原始服务器获取最新的内容时，NGINX可以分发缓存中的陈旧（即过期内容）内容。这种情况一般发生在关联缓存内容的原始服务器宕机或者繁忙时。比起对客户端传达错误信息，NGINX可发送在其内存中的陈旧的文件。NGINX的这种代理方式，为服务器提供额外级别的容错能力，并确保了在服务器故障或流量峰值的情况下的正常运行。为了开启该功能，只需要添加proxy_cache_use_stale命令即可

### Nginx请求处理
Nginx在启动时会以daemon形式在后台运行，采用多进程+异步非阻塞IO事件模型来处理各种连接请求。多进程模型包括一个master进程，多个worker进程，一般worker进程个数是根据服务器CPU核数来决定的。master进程负责管理Nginx本身和其他worker进程。如下图：
    ![blockchain](https://upload-images.jianshu.io/upload_images/6807865-7fab22104f710d74.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/700/format/webp)
    ![blockchain](https://upload-images.jianshu.io/upload_images/6807865-b1413f8b819b7d44.png?imageMogr2/auto-orient/)

> 从上图中可以很明显地看到，4个worker进程的父进程都是master进程，表明worker进程都是从父进程fork出来的，并且父进程的ppid为1，表示其为daemon进程。
 
> 需要说明的是，在nginx多进程中，每个worker都是平等的，因此每个进程处理外部请求的机会权重都是一致的。

> Master进程的作用是？                                                                    
 读取并验证配置文件nginx.conf；管理worker进程；

> Worker进程的作用是？                                                                    
每一个Worker进程都维护一个线程（避免线程切换），处理连接和请求；注意Worker进程的个数由配置文件决定，一般和CPU个数相关（有利于进程切换），配置几个就有几个Worker进程。


https://www.jianshu.com/p/6215e5d24553
http://tengine.taobao.org/book/chapter_02.html#id12