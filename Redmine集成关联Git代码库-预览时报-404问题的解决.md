# ubuntu 安装redmine后， 集成关联git仓库后，打开web的“版本库”时，报错
web页面报错 `版本库中不存在该条目和（或）其修订版本`

# 背景描述
git仓库的主目录名为`gitlab-data` 该目录同时也是NFS所共享的目录，并作为gitlab服务器的仓库目录

当在home目录下，克隆一个git仓库后(仓库名为`test.git`)，在redmine指定该路径进，可以正常使用，但是在`gitlab-data` 目录的仓库却无法使用。考虑是权限问题。

`gitlab-data` 目录设置的是git:git用户组，权限为`rwx--x--x` ，此时redmine无法访问，查看home目录下的`test.git`的权限为`rwx------`却能正常读写，用户组为录前登录的用户组。 于是可知，redmine是使用安装redmine时的用户来作为默认执行用户的。方案有两个，一个是把`gitlab-data`目录修改为当前用户拥有者，第二是给`gitlab-data`其它用户的读与可执行权限

# 解决方案
开放其它用户可读与可执行权限给`gitlab-data`目录 
``
sudo chmod o+rx -R gitlab-data
``



