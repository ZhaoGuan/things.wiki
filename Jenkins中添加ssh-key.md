### 1.获取Jenkins的ssh-key
  sudo su -s /bin/bash jenkins // 务必以用户jenkins身份登录到centos中  
  ssh-keygen // 一路回车  
  cat /var/lib/jenkins/.ssh/id_rsa.pub //获取公钥key  
  cat /var/lib/jenkins/.ssh/id_rsa.pub //获取私钥key  
### 2.在Jenkins凭证中添加一个sshkey的全局变量 内容为私钥
### 3.在GitHub账户中添加这个shhkey 内容为公钥