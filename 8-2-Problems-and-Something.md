Let's begin with the some code.
Today work is programming a "spider" to get information from "http://www.bokeyuan.com"
Totally,this website has 200 pages.Not hard to me.

I finish the little code without any database. So the problems come out.
1. I can't install MySQL by brew or any other ways. The error is that:

Error: The `brew link` step did not complete successfully
The formula built, but is not symlinked into /usr/local
Could not symlink bin/mysql_config
Target /usr/local/bin/mysql_config
already exists. You may want to remove it:
rm '/usr/local/bin/mysql_config'
To force the link and overwrite all conflicting files:
brew link --overwrite mysql

To list all files that would be deleted:
brew link --overwrite --dry-run mysql

Possible conflicting files are:
/usr/local/bin/mysql_config -> /usr/local/mysql/bin/mysql_config

(显示我的mysql_config存在冲突，同时usr/local/我用了很多办法也无法找到这个路径，包括Terminal)

2.Then I learn pyquery and scrapy. So I want to use pip to install the develop environment. But it fails.

src/lxml/includes/etree_defs.h:14:10: fatal error: 'libxml/xmlversion.h' file not found

I solve it through "sudo"

3.My spider could work, but it isn't perfect. We want to deal with number instead of text. So I still make it better.

PM 9:15  MySQL connect successful but it doesn't work