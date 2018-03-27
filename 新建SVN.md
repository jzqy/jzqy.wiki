```
1. mkdir -p /data/repos/svntiger/code/
2. /usr/bin/svnadmin create /data/repos/svntiger/code
3. 在  /etc/httpd/conf/httpd.conf 加入
<Location /svntiger>
DAV svn
SVNParentPath /data/repos/svntiger
AuthzSVNAccessFile /data/repos/svntiger/authz
AuthType Basic
AuthName "dxc-svn-repository"
AuthUserFile /data/repos/svn/conf/passwd
Require valid-user
</Location>

4. service httpd restart
5. cp /data/repos/svnxxxx/authz /data/repos/svntiger/
6. 在 /data/repos/www/projects.ini 添加项目配置
7. 在 /data/repos/svn/conf/ 目录下创建link
8. chmod 777 /data/repos/svn/conf/authz.tiger
```