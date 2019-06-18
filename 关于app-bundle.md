官方文档  
https://developer.android.com/platform/technology/app-bundle  
github  
https://github.com/google/bundletool  

如果使用jar bundletool替换成 java -jar bundletool-all-xxxxx.jar  
打包命令-产出aab文件  
bundletool build-apks --bundle=<bundle_name>.aab --output=<bundle_name>.apks --ks=<your_keystorename>.jks/.keystore --ks-pass=pass:<your_keystore_pass> --ks-key-alias=<your_keystore_alias>  --key-pass=pass:<your_keystore_pass>  

打apks命令-产出apks  
bundletool build-apks --bunlde=<bundle_name>.aab --output=./<bundle_name>.apks  

安装命令  
bundletool install-apks --apks=<bundle_name>.apks  

使用Bundle测试的时候需要插上机器安装  