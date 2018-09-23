* linux下安装nginx<br/>
依赖库安装<br/>
`yum -y install gcc zlib zlib-devel pcre-devel openssl openssl-devel`<br/>
下载nginx安装包<br/>
nginx-1.15.3.tar.gz [下载地址](http://nginx.org/en/download.html)<br/>
配置编译安装nginx<br/>
`./configure --prefix=安装路径`<br/>
`make && make install`<br/>
启动停止重启命令<br/>
`./nginx`<br/>
`./nginx -s stop`<br/>
`./nginx -s reload`<br/>

