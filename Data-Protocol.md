实现原理
====

## 原则
- 尽量使用GitHub原生功能和数据
- 尽量降低碎片数据的数量

## 关系映射

1. Oauth

   具体实现流程如下：
   
   (1)创建Oauth APP[链接点我去创建OAuth app](https://github.com/settings/developers)

   (2)引导用户跳转 github 授权登录页面 webView 页面实现 使用api  [参考文档api 1. Request a user's GitHub identity](https://developer.github.com/apps/building-oauth-apps/authorizing-oauth-apps/)
      同意授权后，会回执 code 值。

   (3) 根据(1)中获取的client id client secret 和 (2)中获取的code 实现post 请求api[实现获取用户token  2. Users are redirected back to your site by GitHub](https://developer.github.com/apps/building-oauth-apps/authorizing-oauth-apps/)
      请求成功会回执token eg:

         {
            "access_token" = 2ee1163deb7f5fd74e101e818805cd7296e7dd68;
             scope = "";
             "token_type" = bearer;
         }


   (4) 存储token 作为认证 可实现其他用户相关功能
        
  


     
 
   
2. 遍历仓库 code根目录有`.graan/config.json`
3. 如果没有
  - 创建
  - [ ] 现有的(不推荐)

### label
- _review 总结
- _note 笔记

- 自己创建的label


### 笔记
新建一条issue 自动打上`_note`label

### 日记
**_只使用1条issue记录所有日记_**. 每条评论就是一天日记, 一天可以记多条. 每条都可以使用reaction表情来记录当时的情绪. 每一个修改都有版本历史. 自动打上`_review`label

缺点: 时间无法修改

### 书签
通过软件或小工具, 将链接内容抓取并存为一条issue, 同时打上`书签`标签.
close这条issue就是将这个书签存档, 同时还可以全文被搜索.

默认第一条comment里缓存原文
- [ ] 通过接口直接拿到可读性更好的内容


## 同步数据(客户端)
客户端中, 缓存数据可以提高访问速度(书签保存的内容可以选择不同步, 只同步链接/文字内容)

离线时, 添加和修改内容是一个很麻烦的问题, 暂时做只读处理, 这可以作为一个收费的理由

## 附件存储
直接拖拽附件会生成一个匿名可访问的公开链接, 注意保密