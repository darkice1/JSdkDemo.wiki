复制如下内容到AndroidManifest.xml
```xml
   <uses-permission android:name="android.permission.INTERNET"/>
   <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
   <uses-permission android:name="android.permission.ACCESS_WIFI_STATE"/>
   <uses-permission android:name="android.permission.READ_PHONE_STATE"/>
   <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
   <uses-permission android:name="android.permission.MOUNT_UNMOUNT_FILESYSTEMS"/>
```
在`application`标签下添加
```xml
android:requestLegacyExternalStorage="true"
android:usesCleartextTraffic="true"
```
在`project`的`build.gradle` `repositories`加入
```gradle
maven { url 'http://nexus.51tuiyi.com/repository/maven-releases/' }
```
在`app`的`dependencies` `build.gradle`加入 （oaid集成1.0.23）
```gradle
implementation 'com.tuiyi.sdk:jsdk-oaid:1.0.5'
```
或不含oaid (oaid推荐使用版本 1.0.10 到 1.0.23)
```gradle
implementation 'com.tuiyi.sdk:jsdk:1.0.5'
```
- [[OAID支持]]