# 本地表
* User
* Issue
* IssueComment
* Label
* Repos
# 数据同步方案一：通过Event
测试了如下接口：  
1.List repository events `GET /repos/:owner/:repo/events`  
2.List issue events for a repository `GET /repos/:owner/:repo/issues/events`  
发现的问题：
1. 接口1返回的事件只有几种类型：IssueCommentEvent只有created状态没有修改和删除事件，IssuesEvent只有opened和closed状态没有修改的事件
2. 接口2返回的事件只发现了labeled和unlabeled，未发现关于修改的事件