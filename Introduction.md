# 1. 项目骨架
本项目是一个微前端项目。其中，根目录下各个文件夹下都是微前端中应用的各种实例：
|  应用名  | 分类 | 功能 |
|  :-:  | :-:  |  :-:  |
| [login](https://github.com/students-hub/StudentsHub-Frontend/tree/main/login) | 主应用 |  用户登录，注册，忘记密码 |
| [storage](https://github.com/students-hub/StudentsHub-Frontend/tree/main/storage)  | 子应用 | 网盘页面  |

# 2. 开发过程
### (1). 单独运行的微应用
按照SingleSPA规范，每个微应用只需要暴露`bootrap`,`mount`和`unmount`等hooks即可，不必单独运行。
但是为了尽可能地实现**模块之间的解耦**和**各个团队的自治**，我们要求每个微服务都是可以单独运行的。
为了实现这一点，我们需要用`window.__POWERED_BY_QIANKUN__`来判断这个应用是否是独立运行的。
主要做两件事：
1. 为单独运行的应用设置路由base。主应用可能会给子应用的activeRule统一设置一个prefix，如果你子应用的路由不带prefix，那么就直接404。
2. 为单独运行的应用单独render。这是显然的，如果你不render，那么视图就不会显示。
```javascript
// vue example
router = new VueRouter({
  base: window.__POWERED_BY_QIANKUN__ ? '/' : '/child/vue/',
  mode: 'history'
});
if (!window.__POWERED_BY_QIANKUN__) {
  render();
}

```
### (2). 微应用和基应用联调
我们选择在主应用的[main.ts](https://github.com/students-hub/StudentsHub-Frontend/blob/main/login/src/main.ts)中注册我们的微应用。<br/>
`localhost`是我们的开发环境，而Github Pages则是我们的生产环境。在开发环境中，我们的各个微应用运行在不同的端口上，Github Pages则不会考虑这一点，但是需要带上仓库名作为前缀：
```typescript
// Register vue micro app
registerMicroApps([
  {
    name: 'vue3 app for storage',
    entry: environment.production? '/StudentsHub-Frontend/child/vue/' : '//localhost:3000/child/vue/',
    container: '#vue',
    activeRule: '/vue'
  },
]);

```
上述配置说明：当路由为`/vue`时，符合`#vue`这个selector的所有元素都会被挂载子应用中暴露的组件。<br/>
在Angular中，我把这种特殊的元素封装成组件，并注册到路由中，工作如下：
```typescript
// app-routing.module.ts
// 1. 注册路由，否则angular-router会给你跳转到'/'
const routes: Routes = [
  { path: 'vue', component: VueComponent },
  // ...
]

// src/app/pages/micro/vue/vue.component.ts
// 2. 用`ng g c pages/micro/vue`封装成组件
@Component({
  selector: 'app-vue',
  template: '<div id="vue"></div>'
})
export class VueComponent implements OnInit { /**/ }
```
之后我们只需开启每一个应用的服务即可。在实际开发过程中，你需要进入每一个应用开启服务。我们并没有提供批量开启服务的脚本，这是因为我们只有一个控制台，那么绝大多数服务只能在后台运行，这样我们就不能看到编译器的报错和警告，不利于我们的调试。
### (3). 本地打包
只有在本地打包确认无误之后，我们才能push到Github上，让CI为我们打包。选择这么做的原因是方便，如果不在本地打包，而是每次都让Github为我们打包，然后我们看效果的话，我们将会有很多无效的git commit。如果不覆盖这些commit，会显得我们的history凌乱，而要覆盖这些commit的话，又比较麻烦。所以还不如在本地打包。<br/>
打包的命令也封装好了，就是：<br>
```shell
npm run build
```
无论是本地打包，还是生产环境的打包。我们都采用"微应用都放在在一个特殊名称的文件夹下"这种方法。用这种方法打包后的目录树如下：
```
└─ dist/
  |
  ├── child/
    ├── vue/
    ├── react/
  ├──index.html
```
本地打包的目的就是为了预览，浏览器的CORS策略不支持`file:\\`这种协议，所以我们需要开一个服务，这里推荐使用live-server。
```shell
# -g安装到全局的npm中，以后什么项目都能用了
# 而且不会影响你当前项目的devDependencies和dependencies
npm install -g live-server
# 实际上使用的可能是.cmd或者.ps1(Windows平台上)
live-server <path-of-dist>
```
注意本地打包和部署到服务器上的一个很重要的差别就是使用的环境不同，本地打包使用的是development环境，服务器的部署使用的是production环境。这两者的差别写在主应用的[main.ts](https://github.com/students-hub/StudentsHub-Frontend/blob/main/login/src/main.ts)和各个子应用的webpack配置文件(如storage中[这一行](https://github.com/students-hub/StudentsHub-Frontend/blob/main/storage/vue.config.js#L15))中，简而言之就是采用不同的前缀。

# 3. 生产环境部署
我已经写好了Github Action的CI脚本，其功能就是能帮你自动打包部署。核心逻辑就是调用项目根目录中`package.json`定义的`npm run build`。然后这个命令实际上又去调用各个应用`package.json`的`npm run build`。`build`和`dev`的区别就在于前者有仓库名前缀，后者没有，这个可以通过在不同环境中设置不同的变量；或者直接指定depoly-url即可，见下:<br/>
【P.S. 我个人认为后者更加正确一点，你打包还分啥开发环境和生产环境啊？直接按生产环境标准来不就得了呗，你要开发看效果直接`npm run serve`好了】<br/>
vue的:
```json
"dev": "vue-cli-service build --mode development && mv dist/* ../dist/child/",
"build": "vue-cli-service build --mode production && mv dist/* ../dist/child/",
```
Angular的：
```json
"build": "ng build --prod --optimization --progress --extractCss --deploy-url=/StudentsHub-Frontend/ && mv dist/* ../dist/",
"dev": "ng build --prod --optimization --progress --extractCss && mv dist/* ../dist/",
```
生产环境部署和本地打包的目录结构是一样的，这里不再赘述。未来可能会把项目移植到students-hub.github.io这个仓库中，或者用vercel这个服务器中。