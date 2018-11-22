# gitlab更新仓库后，自动更新触发更新redmine中的仓库
通过gitlab的web hooks功能，添加一个指向指向redmine服务的接口，使每次更新gitlab中的仓库时，都自动触发该api
 [参考地址](https://blog.csdn.net/hxpjava1/article/details/78522411)

redmine需要安装插件
[redmine_gitlab_hook 插件下载地址](https://github.com/phlegx/redmine_gitlab_hook)