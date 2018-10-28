### 1.Git设置忽略
### 2.相关插件:  
  SonarQube Scanner for Jenkins  
  运行Sonar环境用  
  Sonar Quality Gates Plugin  
### 3.Build Environment 中选择Prepare SonarQube Scanner environment
### 4.Build选择Execute SonarQube Scanner
  Analysis properties 中填写：  
  sonar.projectKey=voice-service(工程名字）  
  sonar.projectName=voice-service（工程名字）  
  sonar.projectVersion=1.0   
  sonar.sourceEncoding=UTF-8  
  sonar.language=java   
  sonar.sources=.  
  sonar.java.binaries=.  
  Additional arguments 中填写：  
  -x  
### 5.Post-build Actions 中选择Quality Gates Sonarqube Plugin
  作为内容是否正确的反馈  
