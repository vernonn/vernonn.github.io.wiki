页面采用hexo的FTPSync方式部署，此仓库用于不定期更新存放public文件夹。

如果本地仓库被删除或者消失，重复如下步骤：
1、在public内git init
2、git remote add origin https://github.com/vernonn/vernonn.github.io.git （本地远程仓库互相关联）
3、git add .
4、git commit -m "my commit"
5、git push origin master --force （强制覆盖）