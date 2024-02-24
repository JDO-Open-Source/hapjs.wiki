## 快速上手 
本地环境调试环境配置同步Dockerfile如下
### Window系统:
**local.properties配置**  
sdk.dir=C\:\\Android\\Sdk   
本地机器使用Ndk目录，Dockerfile使用的17c对应17.2.4988734  
ndk.dir=C\:\\Android\\Sdk\\ndk\\17.2.4988734  
本地机器的cmake目录  
cmake.dir=C\:\\Android\\Sdk\\cmake\\3.6.4111459  

**gradle.properties配置**  
ANDROID_SDK_ROOT=C\:\\Android\\Sdk  
ANDROID_NDK_HOME=C\:\\Android\\Sdk\\ndk\\17.2.4988734  
  
### Mac系统：
**nvim .zshrc添加环境变量**  
ANDROID_NDK_HOME=/Users/xxx/Library/Android/sdk/ndk/17.2.4988734  
ANDROID_SDK_ROOT=/Users/xxx/Library/Android/sdk  
**注意:M1系统使用NDK17c需要修改修改 ndk-build**,参考：[stack overflow](https://stackoverflow.com/questions/69541831/unknown-host-cpu-architecture-arm64-android-ndk-siliconm1-apple-macbook-pro)  

通过IDEA或者AndroidStudio打开 hapjs/mockup/platform/android调试mockup  
通过IDEA或者AndroidStudio打开 hapjs/development/gradle-plugin调试gradle plugin  
通过IDEA打开 /hapjs/core/framework可以修改调试quickapp framework  
  
**注意:Gradle JVM需要设置成Java 1.8** 
![mockup](https://github.com/JDO-Open-Source/hapjs/blob/main/img/android%20mockup.png)  
![plugin](https://github.com/JDO-Open-Source/hapjs/blob/main/img/gradle%20plugin.png) 
![framework](https://github.com/JDO-Open-Source/hapjs/blob/main/img/quick%20framework.png)




