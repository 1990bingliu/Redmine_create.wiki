# gitlab中的集成功能，添加redmine的web_hook后无法正常使用redmine提供的hook
在gitlab的集成中，添加了一个指向redmine服务器的 web_hook
```
http://10.0.2.7:8080/redmine/gitlab_hook?project_id=<redmine-project-name>&key=<redmine_key>
```
点击`test`后，提示500报错
```
Internal error

An error occurred on the page you were trying to access.
If you continue to experience problems please contact your Redmine administrator for assistance.

If you are the Redmine administrator, check your log files for details about the error.

Back
```

# 如何解决
返回 500错误，查看日志apache2 error_log 后，发现
```
App 2861 stderr: Started POST "/redmine/gitlab_hook?project_id=<redmine-project-name>&key=JKLJIOJLKJHIWEcdsfw" for 10.0.2.5 at 2018-11-26 19:43:41 +0800
App 2861 stderr: Processing by GitlabHookController#index as HTML
App 2861 stderr:   Parameters: {"object_kind"=>"push", "event_name"=>"push", "before"=>"0dbdbcc59b913152827b58d404d5ce579d6a287d", "after"=>"420ff19248cd3eb6692b869e343ce36475300063", "ref"=>"refs/heads/master", "checkout_sha"=>"420ff19248cd3eb6692b869e343ce36475300063", "message"=>nil, "user_id"=>2, "user_name"=>"bing.liu", "user_username"=>"bing123306", "user_email"=>"bing@kf-robotics.com", "user_avatar"=>"https://www.gravatar.com/avatar/87351c6de543a835da4c1ff0c3397f00?s=80&d=identicon", "project_id"=>"<redmine-project-name>", "project"=>{"id"=>34, "name"=>"test-code", "description"=>"", "web_url"=>"http://10.0.2.5/bing123306/test-code", "avatar_url"=>nil, "git_ssh_url"=>"git@10.0.2.5:bing123306/test-code.git", "git_http_url"=>"http://10.0.2.5/bing123306/test-code.git", "namespace"=>"bing123306", "visibility_level"=>0, "path_with_namespace"=>"bing123306/test-code", "default_branch"=>"master", "ci_config_path"=>nil, "homepage"=>"http://10.0.2.5/bing123306/test-code", "url"=>"git@10.0.2.5:bing123306/test-code.git", "ssh_url"=>"git@10.0.2.5:bing123306/test-code.git", "http_url"=>"http://10.0.2.5/bing123306/test-code.git"}, "commits"=>[{"id"=>"420ff19248cd3eb6692b869e343ce36475300063", "message"=>"Add product model", "timestamp"=>"2018-11-26T09:54:49Z", "url"=>"http://10.0.2.5/bing123306/test-code/commit/420ff19248cd3eb6692b869e343ce36475300063", "author"=>{"name"=>"bing.liu", "email"=>"bing@abc.com"}, "added"=>["product.php"], "modified"=>nil, "removed"=>nil}, {"id"=>"0dbdbcc59b913152827b58d404d5ce579d6a287d", "message"=>"Add new file", "timestamp"=>"2018-11-22T09:16:27Z", "url"=>"http://10.0.2.5/bing123306/test-code/commit/0dbdbcc59b913152827b58d404d5ce579d6a287d", "author"=>{"name"=>"bing.liu", "email"=>"bing@kf-robotics.com"}, "added"=>["index.php"], "modified"=>nil, "removed"=>nil}], "total_commits_count"=>2, "repository"=>{"name"=>"test-code", "url"=>"git@10.0.2.5:bing123306/test-code.git", "description"=>"", "homepage"=>"http://10.0.2.5/bing123306/test-code", "git_http_url"=>"http://10.0.2.5/bing123306/test-code.git", "git_ssh_url"=>"git@10.0.2.5:bing123306/test-code.git", "visibility_level"=>0}, "key"=>"LKJSDOIlkjkl"}
App 2861 stderr: Completed 500 Internal Server Error in 58ms (ActiveRecord: 11.5ms)
App 2861 stderr: 
App 2861 stderr: TypeError (Project '<redmine-project-name>' ('<redmine-project-name>') has no repository or repository not found with identifier '<redmine-project-name>'):
App 2861 stderr:   plugins/redmine_gitlab_hook/app/controllers/gitlab_hook_controller.rb:138:in `find_repository'
App 2861 stderr:   plugins/redmine_gitlab_hook/app/controllers/gitlab_hook_controller.rb:11:in `index'
```
发现提示无法找到仓库，于是怀疑project_id应该是redmine中的配置的git仓库名数据库中设置的标识名
于是改成redmine中配置的标识名，发现报另一个错，返回404，无法找到项目

```
App 2861 stderr: Started POST "/redmine/gitlab_hook?project_id=web-test&key=hQZRjkpuKXEIOwUPQlvv" for 10.0.2.5 at 2018-11-26 19:48:18 +0800
App 2861 stderr: ActiveRecord::RecordNotFound (No project found with identifier 'web-test'):
App 2861 stderr:   plugins/redmine_gitlab_hook/app/controllers/gitlab_hook_controller.rb:123:in `find_project'
App 2861 stderr:   plugins/redmine_gitlab_hook/app/controllers/gitlab_hook_controller.rb:130:in `find_repository'
App 2861 stderr:   plugins/redmine_gitlab_hook/app/controllers/gitlab_hook_controller.rb:11:in `index'
```


于是猜测redmine中的项目名应该与git仓库的标识名应该要一至，方可默认能正确读取项目名与仓库名!

打开redmine站点>配置>仓库，删除原来的仓库记录，重新创建仓库，并把标识名设置成与项目名相同，于再打开gitlab，的集成web_hook

`测试成功`。

# 如果一个项目有多个不同的仓库怎么处理呢？

继续摸索，打开redmine安装目录，找到并打开`public/htdocs/plugins/redmine_gitlab_hook/app/controller/redmine_gitlab_hooke.rb`
研究代码，发现定义
```
  def get_project_identifier
    identifier = params[:project_id] || params[:repository_name]
    raise ActiveRecord::RecordNotFound, 'Project identifier not specified' if identifier.nil?
    return identifier
  end
```
可见，如果未设置repository_name，将默认设置成project_id，于是可知道，在gitlab的webhook中，需要多传一个repository_name的参数，如下设置

```
http://10.0.2.7:8080/redmine/gitlab_hook?project_id=<redmine-project-name>&repository_name=<redmine-repos-name>&key=<redmine_key>
```
完成解决问题
