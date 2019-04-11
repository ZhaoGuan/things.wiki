1.安装Publish Over SSH  
2.获取Jenkins公共密钥  
sudo su -s /bin/bash jenkins    
cat ~/.ssh/id_rsa.pub/id_rsa.pub    
2.将Jenkins下的id_rsa.pub密钥复制到目标机器的~/.ssh/authorized_keys 中  
3.Jenkins中ssh username@目标机进行测试  
4.在Publish Over SSH插件中添加私钥路径，或填写私钥（不推荐，如果填写了会有优先填写的）  
5.目标机添加名字(任意），ip，用户，路径   
6.点击测试  
