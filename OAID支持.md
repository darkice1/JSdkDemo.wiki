本`SDK`已支持`OAID`。  
无需单独导入`msa_mdid`。  
可以直接使用`msa_mdid`全部的自带功能。  
可以使用
```java 
OaidManager. getOaid(Context context)
```
查看返回`OAID`。  
**特别注意事项  
`Android Studio`可能存在缓存,建议更新`SDK`后进行以下操作。**
1. 清理工程clean project  
![](https://github.com/darkice1/JSdkDemo/blob/master/img/clean_project.png)
2. 同步Gradale  
![](https://github.com/darkice1/JSdkDemo/blob/master/img/sync_project.png)

