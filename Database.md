# 本地表
* User
* Issue
* IssueComment
* Label
* Repos

# 数据同步

## 方案一：通过Event
测试了如下接口：  
1. List repository events `GET /repos/:owner/:repo/events`  
2. List issue events for a repository `GET /repos/:owner/:repo/issues/events`   

发现的问题：
1. 接口1返回的事件只有几种类型：IssueCommentEvent只有created状态没有修改和删除事件，IssuesEvent只有opened和closed状态没有修改的事件
2. 接口2返回的事件只发现了labeled和unlabeled，未发现关于修改的事件

综上所述，目前通过Event方式暂时行不通
## 方案二：每次拉取所有Issue，IssueComment，Label更新
定时从github上传本地修改和拉取所有内容  
缺点：同步时会把所有数据都同步一遍，数据量比较大且繁琐
## 方案三：在.graan文件夹创建一个log文件
定时上传修改的数据和log文件，拉取时先拉取log文件再根据log文件内容拉取相应内容  
大体逻辑：
1. 本地修改内容后首先同步到数据库中，同时在log文件中标记该数据（**类型,id,isSync,time ...** ）
2. 定时向下拉取log文件，跟本地log文件对比，把差异内容做同步
3. 上传新log文件到github

存在的问题：  
1. log文件的处理比较复杂，怎么对比，怎么解决多端登录后的冲突
2. 用户手动在github修改内容后无法写入到标记文件中，因此无法同步到最新内容