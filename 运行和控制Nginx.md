#### Nginx命令行参数
1. **-c**  为Nginx制定一个默认配置文件,来代替缺省的
1. __-t__  不运行，仅仅是检查配置文件，并尝试打开配置文件所引用到的文件
1. __-v__  显示nginx的版本
1. __-V__  显示nginx的版本，编译器版本和配置文件
---
#### Nginx控制信号
可以试用信号系统来控制主进程，默认，nginx将主进程的pid写到/usr/local/nginx/nginx.pid 文件中。通过传递参数给./configure或使用pid指令，来改变文件的位置

主进程可以处理以下的信号：</br>

<table>
 <tr>
    <td>TRAM,INT</td>
    <td>快速关闭</td>
 </tr>
 <tr>
    <td>TRAM,INT</td>
    <td>快速关闭</td>
 </tr>
 <tr>
    <td>HUP</td>
    <td>重载配置<br>用新的配置开始新的工作进程<br>从容关闭旧的工作进程</td>
 </tr>
 <tr>
   <td>USR1</td>
   <td>重新打开配置文件</td>
 </tr>
 <tr>
   <td>USR2</td>
   <td>平滑升级可执行程序</td>
 </tr>
 <tr>
   <td>WINCH</td>
   <td>从容关闭工作进程</td>
 </tr>
</table>

---

#### 启动，停止，重启命令
* nginx启动
  * sudo /usr/local/nginx/nginx (nginx二进制文件绝对路径，根据实际安装文件决定)

* nginx从容停止命令，等所有请求结束后关闭服务
  * ps -ef|grep nginx
  * kill -QUIT  nginx主进程号

* nginx快速停止命令,立即关闭nginx进程
  * ps -ef|grep nginx 
  * kill -TERM nginx主进程号<br>
  **如果以上命令都不管用可以强制停止**<br>
      kil -9 nginx主进程号<br>
  **查看进程号**  <br>
      kill  -(HUP|TERM|QUIT)  cat  /usr/local/nginx/nginx.pid

* nginx重启命令
  * 先关闭进程，修改你的配置后，重启进程
     *  kill -QUIT cat /usr/local/nginx/nginx.pid
     *  sudo /usr/local/nginx/nginx

