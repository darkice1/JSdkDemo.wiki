```java
jn.show()
```
 广告被展示时调用。如果广告没返回执行无效。
```java
jn.click()
```
 广告被点击时调用。如果广告没返回执行无效。
```java
jn.getDetail()
``` 
返回原生内容详情`JSON`，具体参数说明如下
| 名称 | 参数名称 | 类型 | 选项| 说明 |
|:----------|:----------:|:----------:|:----------:|:----------|
| 曝光计费地址 | pm | Stinrg[] | 必填 | 广告展示时需要请求地址，<br/>曝光地址是数组，<br/>需要执行每个曝光监测。pm为数组。 | 
| 点击监测地址 | cm | Stinrg[] | 可选 | 点击监测地址。<br/>点击时对这些地址发送请求。<br/>cm为数组。<br/> （**支持点击坐标宏，详细信息参照文档8**）| 
| Deeplink监测地址 | dpcm | Stinrg[] | 可选 | Deeplink监测地址，<br/>deeplink被触发时上报 | 
| 开始下载监测地址 | startdownloadmonitorUrls | Stinrg[] | 可选 | 广告开始下载监控地址 | 
| 下载完成监测地址 | finishdownloadmonitorUrls | Stinrg[] | 可选 | 广告下载完成监控地址 | 
| 安装开始监测地址 | startInstallmonitorUrls | Stinrg[] | 可选 | 应用开始安装监控地址 | 
| 安装完成监测地址 | finishInstallmonitorUrls | Stinrg[] | 可选 | 应用安装完成监控地址 | 
| 上报激活监测 | active | Stinrg[] | 可选 | 点击打开APP按钮上报激活 | 
| 视频开始播放上报地址 | start | Stinrg[] | 可选 | 
| 视频播放至少25%上报 | firstQuartile | Stinrg[] | 可选 | 
| 视频播放至少50%上报 | midpoint | Stinrg[] | 可选 | 
| 视频播放至少75%上报 | thirdQuartile | Stinrg[] | 可选 | 
| 视频播放完毕上报地址 | complete | Stinrg[] | 可选 | 
| 视频广告跳过上报地址 | skip | Stinrg[] | 可选 | 
| 视频广告关闭上报地址 | closeLinear | Stinrg[] | 可选 |
| 素材地址 | adurl | Stinrg | 必填 | 主素材地址<br/>（图片/native视频广告位此字段返回视频素材） | 
| 多图素材地址 | adurls | Stinrg[] | 可选 | 多图广告位会同时返回adurl和adurls，<br/>优先获取adurls | 
| 图片地址 | imgurl | Stinrg | 可选 | 图片地址(原生视频时有效) | 
| 视频时长 | duration | Int | 可选 | 视频时长(原生视频时有效；单位秒) | 
| 素材ID | creative_id | Stinrg | 必填 | 
| 广告主id或者名称 | seat | String | 必填 | 
| Native原生广告标题 | title | Stinrg | 可选 | 
| Native原生广告到达页地址 | landingpage_url | Stinrg | 可选 | 若landingpage_url和app_download_url<br/>同时存在，优先下载<br/>（**支持点击坐标宏，详细信息参照文档8**） | 
| Native原生广告下载地址 | app_download_url | Stinrg | 可选 | （**支持点击坐标宏，详细信息参照文档8**） | 
| 广点通下载地址 | gdt_download_url | Stinrg | 可选 | 如果有广点通下载地址优先使用广点通下载地址。<br/>需要按照广点通下载协议处理 | 
| Native原生广告介绍 | body | Stinrg | 可选 | 
| Native原生广告图标 | app_icon | Stinrg | 可选 |
| Native原生广告星级 | star | int | 可选 | 
| Native原生广告价格 | price | Stinrg | 可选 | 
| Native原生广告广告主 | adveristiser | Stinrg | 可选 |
| Native原生deeplink地址 | deeplink | Stinrg | 可选 | （**支持点击坐标宏，详细信息参照文档8**） | 
| 素材模板id | template_id | String | 可选 | 位置使用多模板时返回这个id默认不返回 | 
| 广告来源图标 | source_logo | String | 可选 |
| 错误信息 | error | Stinrg | 可选 | 没有广告为no ad |