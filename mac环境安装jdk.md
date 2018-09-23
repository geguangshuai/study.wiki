### 1. 查看系统信息<br/>
uname -a<br/>
### 2. jdk官网下载相应的安装包<br/>
https://www.oracle.com/technetwork/java/javase/downloads/index.html<br/>
### 3. 下载完成后直接点击安装<br/>
默认安装目录/Library/Java/JavaVirtualMachines/jdk-10.0.2.jdk/Contents/Home<br/>
### 4. 环境变量配置<br/>
vim ~/.bash_profile<br/>
`#jdk环境变量`<br/>
`export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk-10.0.2.jdk/Contents/Home`<br/>
`export PATH=.:$JAVA_HOME/bin:$PATH`<br/>
`export CLASSPATH=.:$JAVA_HOME/lib:$CLASSPATH`<br/>
source .bash_profile<br/>