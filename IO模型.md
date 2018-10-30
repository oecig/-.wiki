### I/O多路复用
![](http://blog.51cto.com/attachment/201310/202009980.jpg)

当用户进程调用了select，那么整个进程会被block，kernel会监听所有select负责的socket，当任何一个socket中的数据准备好了，select就会返回，这个时候用户进程在调用read操作，将数据从kernel拷贝到用户进程

如果处理的链接数不多的话，select/epoll的web server不一定比使用multi-threading + blocking IO的web server性能好,select/epoll的优势在于处理多个连接




