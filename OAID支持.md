本`SDK`已支持`OAID`。  
无需单独导入`OAID相关配置`。  
可以直接使用`OAID`全部的自带功能。  
在项目`application` `oncreate`加入
```java
OaidManager.getOaid(this)
```
使用的时候通过
```java 
String oaid = OaidManager.getOaid(Context context)
```
查看返回`OAID`。  
**特别注意事项  
`Android Studio`可能存在缓存,建议更新`SDK`后进行以下操作。**
1. 清理工程clean project  
![](https://github.com/darkice1/JSdkDemo/blob/master/img/clean_project.png)
2. 同步Gradale  
![](https://github.com/darkice1/JSdkDemo/blob/master/img/sync_project.png)
![test](https://ss1.bdstatic.com/70cFvXSh_Q1YnxGkpoWK1HF6hhy/it/u=3363295869,2467511306&fm=26&gp=0.jpg)



