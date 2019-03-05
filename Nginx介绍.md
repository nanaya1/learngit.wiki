#Nginx 介绍

### Nginx是什么

  Nginx（engine x）是一个轻量级的Web服务器/反向代理服务器以及电子邮件代理服务器，并在一个BSD-like协议下发行。其作用有**反向代理**，**负载均衡**，**邮件代理**和**HTTP缓存**。

  Nginx相较于Apache / lighttpd具有占有内存少，稳定性高等优势，并且依靠并发能力强，丰富的模块库以及友好灵活的配置而闻名。

  下图为W3Techs网络技术调查网站最新的Web服务器调查：
  ![](./1.png)

### 正向代理和反向代理

* 正向代理
  
    * 正向代理是什么 

    >    它一个位于客户端和原始服务器之间的服务器。它代理的是客户端。为了从原始服务器取得内容，客户端向代理发送一个请求并指定原始服务器，然后代理向原始服务器转交请求并将获得的内容返回给客户端。客户端必须知道代理副武器的IP地址和代理程序的端口，才能使用正向代理。例如浏览器翻墙访问Google。
    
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

    * 用途
    ① 访问原来无法访问的资源，如google，YouTube
    ② 对客户端访问授权，上网进行认证
    ③ 代理可以记录用户访问记录（上网行为管理），对外隐藏用户信息



* 反向代理
  
  * 反向代理是什么 
    > 实际运行方式是代理服务器接受网络上的连接请求，并将请求转发给内部网络上的服务器，并将从服务器上得到的结果返回给网络上请求连接的客户端，此时代理服务器对外就表现为一个服务器。它代理的是服务端。

    ![blockchain](https://upload-images.jianshu.io/upload_images/6152595-ad86af969bb284a6.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

  * nginx 配置
  
    ```
    ...
    server {
        server_name www.baidu.com;
        location / {
                proxy_pass http://www.baidu.com/;
        }
    }
    ...
    ```
    > 其中，
    server_name字段用于匹配用户访问资源的主机名称
    proxy_pass字段同样表示转交的访问
  
    如，访问百度时，显示的是百度；如果访问的是新浪，依旧显示的是百度。只能访问代理允许访问的网址。
  * 反向代理的作用

    ① 保护网站安全：任何来自Internet的请求都必须先经过代理服务器 
    ![](https://simg.open-open.com/show/7dab1327f574fb5bdd3871fd4c60a3ed.jpg) 
    ② 实现负载均衡：充当负载均衡服务器均衡地分发请求，平衡集群中各个服务器的负载压力 
    ![](https://simg.open-open.com/show/aacebc1a38b6d3ae78a5da94f592f9b9.jpg)
    
    ③ 通过配置缓存功能加速Web请求：可以缓存真实Web服务器上的某些静态资源，减轻真实Web服务器的负载压力
  
### 负载均衡
* 负载均衡是什么
  > 负载均衡是高可用网络基础架构的关键组件，通常用于将工作负载分布到多个服务器来提高网站、应用、数据库或其他服务的性能和可靠性。
  通常通过建立很多个服务器，把这些服务器组成一个服务器集群，然后，当用户访问我们网站的时候，先访问一个中间服务器，再让这个中间服务器在服务器集群中选择一个压力较小的服务器，然后将该访问请求引入该选择的服务器。这样，用户的每次访问，都会保证服务器集群中的每个服务器的压力趋于平衡，分担了服务器压力，避免了服务器崩溃的情况。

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

    2.levels在/path/to/cache/设置了一个两级层次结构的目录。将大量的文件放置在单个目录中会导致文件访问缓慢，所以针对大多数部署，我们推荐使用两级目录层次结构。

    3.keys_zone设置一个共享内存区，该内存区用于存储缓存键和元数据。将键的拷贝放入内存可以使NGINX在不检索磁盘的情况下快速决定一个请求是HIT还是MISS，大大提高检索速度。一个1MB的内存空间可以存储大约8000个key，那么上面配置的10MB内存空间可以存储差不多80000个key。

    4.max_size设置了缓存的上限。 

    5.inactive指定了项目在不被访问的情况下能够在内存中保持的时间。在上面的例子中，如果一个文件在60分钟之内没有被请求，则缓存管理将会自动将其在内存中删除，不管该文件是否过期。

    6.NGINX最初会将注定写入缓存的文件先放入一个临时存储区域， use_temp_path=off命令指示NGINX将在缓存这些文件时将它们写入同一个目录下。
    ```

* nginx缓存特性

    当无法从原始服务器获取最新的内容时，NGINX可以分发缓存中的陈旧（即过期内容）内容。这种情况一般发生在关联缓存内容的原始服务器宕机或者繁忙时。比起对客户端传达错误信息，NGINX可发送在其内存中的陈旧的文件。NGINX的这种代理方式，为服务器提供额外级别的容错能力，并确保了在服务器故障或流量峰值的情况下的正常运行。为了开启该功能，只需要添加proxy_cache_use_stale命令即可。

### Nginx请求处理

nginx启动后，会有一个master进程和多个workder进程。

master进程主要用来读取并验证配置文件nginx.conf和管理worker进程，包含：接收来自外界的信号，向各worker进程发送信号，监控worker进程的运行状态，当worker进程退出后(异常情况下)，会自动重新启动新的worker进程。

每一个Worker进程都维护一个线程（避免线程切换），处理连接和请求；注意Worker进程的个数由配置文件决定（worker_processes   4;），一般和CPU个数相关（有利于进程切换），配置几个就有几个Worker进程。

![blockchain](https://upload-images.jianshu.io/upload_images/6807865-7fab22104f710d74.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/700/format/webp)

一个请求，只可能在一个worker进程中处理，一个worker进程，不可能处理其它进程的请求。多个worker进程之间是对等的，他们同等竞争来自客户端的请求，这就引起了“惊群”现象。


  ![blockchain](https://upload-images.jianshu.io/upload_images/6807865-b1413f8b819b7d44.png?imageMogr2/auto-orient/)                                                               
> * 什么是惊群现象？
> 多个workder同时监视同个接口，一旦该接口出现请求，就将引发所有worker去争抢这个请求，能争抢到的肯定只有某一个工作进程，而其他工作进程注定要无功而返，在一定程度上降低了系统性能，这种现象即为“惊群”。
> * nginx如何避免惊群现象带来的问题？
> 通过控制争抢处理socket的进程数量和抢占ngx_accept_mutex锁解决惊群现象。只有一个ngx_accept_mutex锁，谁拿到锁，谁处理该socket的请求。
如果当前进程的连接数>最大连接数*7/8，则该进程不参与本轮竞争。
```
//nginx的每个worker进程在函数ngx_process_events_and_timers中处理事件。下面代码是ngx_process_events_and_timers()函数的核心部分。
void ngx_process_events_and_timers(ngx_cycle_t *cycle)  
{  
    //ngx_use_accept_mutex表示是否需要通过对accept加锁来解决惊群问题。当nginx worker进程数>1时且配置文件中打开accept_mutex时，这个标志置为1         
    if (ngx_use_accept_mutex) 
    {
    //ngx_accept_disabled表示此时满负荷，没必要再处理新连接了，nginx.conf配置了每一个nginx worker进程能够处理的最大连接数，当达到最大数的7/8时，ngx_accept_disabled为正，说明本nginx worker进程非常繁忙，将不再去处理新连接，这也是个简单的负载均衡  
        if (ngx_accept_disabled > 0) 
        {      
            ngx_accept_disabled--;  
        } 
        else 
        {  
            //工作进程抢占锁，抢占成功的进程将ngx_accept_mutex_held变量置为1。拿到锁，意味着socket被放到本进程的epoll中了，如果没有拿到锁，则socket会被从epoll中取出。  
            //此处trylock是非阻塞锁，如果没有抢占到锁，进程会立刻返回，处理自己监听的描述符上的读写事件。
            if(pthread_mutex_trylock(&ngx_accept_mutex))
            {
                ngx_accept_mutex_held = 1;
            }
            else
            {
                //设置time时间，500ms后就去争抢锁，使得没有拿到锁的worker进程，去拿锁的频繁更高，确保每个进程可以处理几乎相同数量的fd的读写。
                timer = 500;
                ngx_accept_mutex_held = 0;
            }

             //拿到锁的话，置flag为NGX_POST_EVENTS，这意味着ngx_process_events函数中，任何事件都将延后处理，会把accept事件都放到ngx_posted_accept_events链表中，epollin|epollout事件都放到ngx_posted_events链表中  
            if (ngx_accept_mutex_held) 
            {   
                flags |= NGX_POST_EVENTS;
            }
        }
        //继续epoll_wait等待处理事件
        int num = epoll_wait(epollfd, events, length, timer);
        for(int i=0; i<num; ++i)
        {
            ......
            //如果是读事件
            if (revents & EPOLLIN)
            {
                //有NGX_POST_EVENTS标志的话，就把accept事件放到ngx_posted_accept_events队列中，把正常的事件放到ngx_posted_events队列中延迟处理
                //新连接事件队列ngx_posted_accept_events
                //用户读写事件队列ngx_posted_events
                if (flags & NGX_POST_EVENTS)
                {
                    queue = rev->accept ? 
                        &ngx_posted_accept_events:
                        &ngx_posted_events;

                    ngx_post_event(rev, queue);
                }
                else//处理
                {
                    rev->handler(rev);
                }
            }

            //如果是写事件
            if (revents & EPOLLOUT)
            {
                //同理，有NGX_POST_EVENTS标志的话，写事件延迟处理，放到ngx_posted_events队列中 
            if (flags & NGX_POST_EVENTS) 
            {
                ngx_post_event(rev, &ngx_posted_events);
            }
            else//处理
            {
                rev->handler(rev);
            }
        }
    }

    //先处理新用户的连接事件
        ngx_event_process_posted(cycle, &ngx_posted_accept_events);

    //释放处理新连接的锁
    if(ngx_accept_mutex_held)
    {
        pthread_mutex_unlock(&ngx_accept_mutex);
    }

    //再处理已建立连接的用户读写事件
    ngx_event_process_posted(cycle, &ngx_posted_events);
}

```
> 1.先处理新用户的连接事件，再释放处理新连接的锁，为什这么设计？ 
如果刚释放锁，就有新连接，刚获得锁的进程要给等待队列中添加sockfd时，此时原获得锁的进程也要从等待队列中删除sockfd，TCP的三次握手的连接是非线程安全的。为了避免产生错误，使得将sockfd从等待队列中删除后，再让新的进程抢占锁，处理新连接。

> 2.拿到锁，将任务放在任务队列中，不是立刻去处理，为什这么设计？ 
每个进程要处理新连接事件，必须拿到锁，当前进程将新连接事件的sokect添加到任务队列中，立即释放锁，让其他进程尽快获得锁，处理用户的连接。

> 你可能有个疑问，如果没有加锁，有新事件连接时，所有的进程都会被唤醒执行accept，有且仅有一个进程会accept返回成功，其他进程都重新进入睡眠状态。现在有了锁，在发生accept之前，进程们要去抢占锁，也是有且仅有一个进程会抢到锁，其他进程也是重新进入睡眠状态。即：不论是否有accept锁，都会有很多进程被唤醒再重新进入睡眠状态的过程，那惊群现象如何解释？

> 其实，锁不能解决惊群现象，惊群现象是没办法解决的，很多进程被同时唤醒是一个必然的过程。Nginx中通过检查当前进程的连接数是否>最大连接数*7/8来判断当前进程是否能处理新连接，减少被唤醒的进程数量，也实现了简单的负载均衡。锁只能保证不让所有的进程去调用accept函数，解决了很多进程调用accept返回错误，锁解决的是惊群现象的错误，并不是解决了惊群现象！

### 常用Web服务器对比

![](https://images2018.cnblogs.com/blog/1202586/201804/1202586-20180406180800726-1252546625.png)