Jenkins中添加GitHub相关权限和Web_Hook:
## 1.需要拥有一个较高读写权限的账号。
## 2.在该账号中添加一个新的token
### 路径为:Settings-> Developer settings -> Personal access tokens
## 3.复制token在Jenkins的凭据中使用Secret text方式添加一个全局token
## 4.Jenkins中系统管理 -> 系统设置 -> Git -> GitServices 中添加token进行测试并开启Hook管理(获取webhook url)。
## 5.GitHub对应组织中添加Web_Hook.
### 进入组织 -> Settings -> Webhooks -> Add webhook 
### Payload URL中添加Jenkins Hook管理下的url
### Content type选择application/json
### Secret添加GitHub中新建的Jenkins的token(与Hook管理中选择的一致)
### 检查webhook是否正常

