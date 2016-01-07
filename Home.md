>谷歌2013Google I/O 年发布的HTTP库。（HTTP library announced by google in I/O 2013）

#如何设计一个网络请求框架?  
##一个简单的网络请求处理过程
![App network basic design](https://github.com/zzhifu/volley/blob/master/app-network-1.jpg)  
    1. 应用程序（App）发起发送一个请求（request）。  
    2. 发送请求（request）到网络Network。  
    3. 网络（Network）处理请求，并获取反馈（response）  
    4. 发送请求（response）到应用程序（App）。  
该框架对于一个简单的网络请求是满足的，但如果请求的数据是固定的，又会频繁的去请求，因此，必要的缓存机制（Cache）是需要的。
##加入本地缓存机制
![App network basic design](https://github.com/zzhifu/volley/blob/master/app-network-2.jpg)  
    1. 应用程序（App）发起发送一个请求（request）。  
    2. 发送请求（request）。  
      2.1 如果需要缓存，那么对请求作缓存处理。  
        2.1.1 如果本地已有缓存，并且没有过期，那么返回缓存结果（cached response）给App。  
        2.1.2 如果本地没有缓存，或者存已经过期的缓存，那么发送请求（request）到网络（Network）。  
    3. 网络（Network）处理请求，并获取反馈（response）    
      3.1 如果request需要缓存，那么将反馈结果（response）写入本地缓存。  
      3.2 发送反馈结果（network response）到应用程序（App）。   
引入本地缓存之后，对于启用本地缓存机制的网络请求处理的速度可以大大的增加。但是对于现在的应用程序，大多是一个主线程负责UI交互，多个辅助线程负责数据处理，而且多个网络请求，需要并发处理（Concurrent Processing），因此需要引入**[线程池（Thread Pool）]**，多个网络请求需要作排队处理，那么就需要引入**[请求队列（Reqeust Queue）]**：对于需要作缓存处理的请求，将其加入**[缓存请求队列（Cache Queue）]**，对于其它网络请求，将其加入[网络请求队列（NetworkQueue）]**。
##加入线程池和并发处理
![App network basic design](https://github.com/zzhifu/volley/blob/master/app-network-3.jpg)
    1.[UI]应用程序（App）发起发送一个请求（request）。  
    2.[UI]将请求（request）添加到请求队列（Request Queue）。  
      2.1 如果需要缓存，将请求添加到缓存请求队列（Cache Queue）。  
      2.2 否则，将请求添加到网络请求队列（Network Queue）。  
    3.[Worker]缓存处理。  
      3.1 从缓存队列中，取出一个请求作缓存处理，得到一个缓存结果（Cached Network Response）  
      3.2 如果存在本地缓存并且没有过期，那么将缓存结果反馈给应用程序。  
      3.3 否则，将请求添加到网络请求队列。  
    4.[Worker]网络处理。  
      4.1 从网络请求队列中，取出一个请求作网络处理，得到一个网络反馈结果（Network Response）   
      4.2 如果request需要缓存，那么将反馈结果（response）写入本地缓存。  
      4.3 将网络反馈结果反馈给应用程序。    

Android提供了两种Http客户端（Http Clients）：**HttpURLConnection** 和 **Apache Http Client**，都支持HTTPS、流上传和下载（streaming uploads and downloads)、可配置超时时间（configurable timeout）、IPv6和连接池（connection pooling）。  
有两个扩展的[Apache HTTP Client](http://developer.android.com/about/versions/marshmallow/android-6.0-changes.html#behavior-apache-http-client)：DefaultHttpClient 和其同胞兄弟 AndroidHttpClient，但均已经被Android废弃，并且在Android6.0中移除。[HttpURLConnection](http://developer.android.com/reference/java/net/HttpURLConnection.html)是一个通用的、轻量级的HTTP客户端（HTTP client），并且适用于大多数应用程序。
***
Most network-connected Android apps will use HTTP to send and receive data. Android includes two HTTP clients: HttpURLConnection and Apache HTTP Client. Both support HTTPS, streaming uploads and downloads, configurable timeouts, IPv6 and connection pooling.



Android has provided two HTTP Clients AndroidHttpClient (Extended from apache HTTPClient) and HttpUrlConnection to make a HTTP Request. Both has its own pros and cons. When an application is developed, we write HTTP connection classes which handles all the HTTP requests, creating THREADS to run in background, managing THREAD pool, response parsing, response caching, handling error codes, SSL connections, running requests in parallel and others stuffs around that. Every developer has his own way of implementing these functionalities.Some might use AsyncTask for running network operations in background, or some might use passing handlers created from UI thread to HTTP connection classes which then executes network operation in worker thread and uses the handler to pass back the parsed HTTP response back to the main thread.

But we end up writing same boilerplate codes repeatedly and we try to reinvent the wheel in our application development.

For example, in the below snippet, a HTTP request is made in the AysncTask's doBackground method. When the response is obtained, data is copied from HttpUrlConnection's InputStream to OutputStream and then it tries to convert the string obtained from outputStream to JSONObject which is our final response. On the course, all the necessary try, catch block is handled. All these boilerplate codes are repeated throughout our code.

#参考引用［References］
1. [Android’s HTTP Clients](http://android-developers.blogspot.com/2011/09/androids-http-clients.html)
2. [Github-Volley-demo](https://github.com/smanikandan14/Volley-demo)
3. [Apache HTTP Client Removal](http://developer.android.com/about/versions/marshmallow/android-6.0-changes.html#behavior-apache-http-client)

**
  1. a
  2. b 