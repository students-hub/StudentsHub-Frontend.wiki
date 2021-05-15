1. 首先fork并下载本项目，搭建好开发环境。
```shell
git clone git@github.com:students-hub/StudentsHub-Frontend.git
npm run predev  # Install all dev-dependencies
```
2. 先在Github和本地上创建一个新的分支，然后用相应脚手架，在项目**根目录**下创建子应用项目。
```shell
git checkout -b <micro-app-name>
# Then you shall use all kinds of cli to create your project
```
3. 根据[qiankun](https://qiankun.umijs.org/zh/guide/getting-started)官网上的教程编写你的微应用。<br/>
你的微应用应该能**独立运行**。也就是说，当开启node服务之后，你可以在浏览器中以`localhost:\<port\>/\<url\>`的形式来访问你的页面。

4. 将此分支上传到Github，然后**开一个pull request**，指定reviewer为[Sh-Zh-7](https://github.com/Sh-Zh-7)，让他来帮你整合进基应用中。
```shell
git push origin <micro-app-name>
```