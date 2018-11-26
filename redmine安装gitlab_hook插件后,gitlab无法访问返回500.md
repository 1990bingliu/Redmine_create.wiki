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
发现提示无法找到仓库

```
App 2861 stderr: Started POST "/redmine/gitlab_hook?project_id=web-test&key=hQZRjkpuKXEIOwUPQlvv" for 10.0.2.5 at 2018-11-26 19:48:18 +0800
App 2861 stderr: ActiveRecord::RecordNotFound (No project found with identifier 'web-test'):
App 2861 stderr:   plugins/redmine_gitlab_hook/app/controllers/gitlab_hook_controller.rb:123:in `find_project'
App 2861 stderr:   plugins/redmine_gitlab_hook/app/controllers/gitlab_hook_controller.rb:130:in `find_repository'
App 2861 stderr:   plugins/redmine_gitlab_hook/app/controllers/gitlab_hook_controller.rb:11:in `index'
```


```
http://10.0.2.7:8080/redmine/gitlab_hook?project_id=<redmine-project-name>&repository_name=<redmine-repos-name>&key=<redmine_key>
```