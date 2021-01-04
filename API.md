# [Garfish] API文档

# Garfish

## 属性

- `version` Garfish的版本号 

- `running` Garfish是否执行过run方法 

- `options` 获取当前的配置 

- `loader` 加载器loader实例 

- `channel` 事件通信channel实例 

- `externals` 共享的依赖 

- `apps` 加载过的app实例 

- `appInfos` 注册的app列表 

## 方法

### run: (options: Options) :  Garfish

Garfish基于路由驱动的入口函数，设置子应用应用和配置，Options包含下列参数
- `domGetter: () => Element | string | Promise<Element>` 

设置子应用的路由挂载节点，支持传入dom节点、用于querySelector查询的字符串或返回dom节点的Promise
- `apps: Array<AppInfo>` 必填 

传入需要注册的子应用列表
```typescript
interface AppInfo {
   name:string;
   entry:string;
   cache?:boolean;
   props?: Record<string,any>;
   activeWhen?:string| ((path:string) =>boolean);// 手动加载，可不填写路由
   active?:(appInfo: AppInfo, rootPath:string) =>void;
   deactive?:(appInfo: AppInfo, rootPath:string) =>void;
}
```
   - `name` 子应用的名称，也是唯一标志符，需要保持唯一 

   - `entry` 子应用的入口资源地址，支持JS entry 和 HTML entry 

      - 如果 entry以js结尾 或 `content-type` 为JavaScript相关类型，Garfish会作为JS entry处理 

      - 如果 entry以html结尾 或 `content-type` 为 `'text/html'` ，Garfish做作为HTML entry处理 

   - `cache` 是否缓存子应用，为true则再次加载子应用的时候不会重新去下载相关资源 

   - `props` 传递给子应用的props参数 

   - `activeWhen` 路由的激活条件，支持传递string 或 回调函数 

   - `active` 支持自定义路由激活时的加载逻辑，如果配置该回调，则Garfish不会执行默认的加载逻辑，如可以使用iframe来加载某个子应用 

   - `deactive` 自定义路由离开销毁逻辑，和 `active` 对应 


- `basename?: string` 可选，默认值为'/' 

主应用路由的basename，如你的应用类似 [xxx.com/a/b/xxx,](http://xxx.com/a/b/xxx,) 其中/a/b/为固定的前缀，则basename需要配置为'/a/b'

- `sandbox?：SandboxConfig` 可选 

```typescript
interface SandboxConfig{
   open:boolean;
   snapshot:boolean；
   modules?: Record<string, (sandbox: SandBox) => OverridesData>;
}
```
   - `open` 是否开启沙箱环境隔离 

   - `snapshot` 是否启用快照沙箱，沙箱分为VM沙箱（推荐使用，基于Proxy）和快照沙箱（兼容性更好） 

   - `modules Record<string, (sandbox: SandBox) => OverridesData>;` 

【高级用法】自定义沙箱环境的覆盖，目前Garfish会对产生副作用的全局变量进行覆盖和重写，如LocalStorage、addEventListeners等，一般不建议配置
```typescript
interface OverridesData{
   recover?: () =>void;
   override?: Record<string, any>;
   created?: (context: SandBox['context']) =>void;
}
```

- `autoRefreshApp?: boolean` 

默认为true，主应用跳转子应用子路由会更新组件。

- `props?: Record<string, any>;` 

提供参数作为子应用的 `provider` 参数

- `disablePreloadApp?: boolean` 

默认为false，是否禁用自动预加载子应用，Garfish提供了根据子应用访问频率自动预加载子应用的功能

- `protectVariable?: (string | number | symbol)[]` 

受保护的全局变量，不会被沙箱环境切换。如配置 `protectVariable：['a']` ，则子应用写入的window.a = 123，在其他子应用里也能访问到。

- `insulationVariable?: (string | number | symbol)[]` 

被完全隔绝的变量，如子应用访问window.a，如果子应用沙箱环境没有，则Garfish会从主应用的window里读取，当配置这个属性后，只能从子应用沙箱环境里读取。Garfish内部内置了 `webpackjsonp` 、 `webpackHotUpdate` ，用于解决webpack编译工具运行时的变量冲突问题

- 生命周期 

```typescript
type LifeCycleFn = (
   appInfo: AppInfo,
   path:string,
) => Promise<any> |void;
```
   - `beforeLoad: (appInfo: AppInfo) => Promise<any> | void;` 加载子应用的钩子，返回falsy的值则子应用不会加载 

   - `beforeEval: LifeCycleFn` 子应用代码编译前 

   - `afterEval: LifeCycleFn` 子应用代码编译后 

   - `beforeMount: LifeCycleFn` 子应用挂载前 

   - `afterMount: LifeCycleFn` 子应用挂载后 

   - `beforeUnmount: LifeCycleFn` 子应用卸载前 

   - `afterUnmount: LifeCycleFn` 子应用挂载后 

   - `errorLoadApp: (err: Error, appInfo: AppInfo) => void;` 加载子应用出错 

   - `errorMountApp: (err: Error, appInfo: AppInfo) => void;` 挂载子应用出错 

   - `errorUnmountApp: (err: Error, appInfo: AppInfo) => void;` 卸载子应用出错 


- `onNotMatchRouter?: (path: string) => Promise<any> | void;` 

路由匹配不到子应用的回调

- `customLoader?: ( provider: Provider,  appInfo: AppInfo, path: string) => Promise<LoaderResult | any> | void` 

自定义mount/unmout逻辑，不使用Garfish的默认机制进行挂载。

### setExternal: (externals: string | Record<string, any>, value?: any) => Garfish


- `externals` : `string | Record<string, any>, value?: any` 

支持两种写法，若传入string，则需要传入value，也支持传入object。

- `value: any` 

当externals为string时，需要传入value。

示例：
```typescript
// 主应用共享组件
import Vuefrom'vue';
import Vuexfrom'vuex';
import VueRouterfrom'vue-router';
import Componentfrom'./components'

Garfish.setExternal({
   'vue': Vue,
   'vuex': Vuex,
   'vue-router': VueRouter,
});

Garfish.setExternal('component','Compoennt')

// 可在子应用共用依赖，配置webpack，不将共享的依赖打包进入源码。
// 子应用webpack配置
module.exports= {
externals: {
   'vue':'vue',
   'vuex':'vuex',
   'vue-router':'vue-router',
   'Compoennt':'Compnoent'
},
}
```
**注意：目前资源共享能力，不会校验子应用间的包版本差异，在使用时需要保证共享资源之间的版本相同，否则可能会导致意外的异常场景，后续会增加版本校验等高级特性**

### registerApp(app: AppInfo | AppInfo[]) : Garfish

用于注册子应用信息，除了在 Garfish.run 启动时注册信息外，还允许通过此方法注册子应用信息。
```typescript
Garfish.registerApp({
   name:'childApp',
   entry:'sourceUrl',
   activeWhen:'/xx',
})

// 也可以通过传入一个数组，注册多个 app
Garfish.registerApp([
{
   name:'childApp',
   entry:'sourceUrl',
   activeWhen:'/xx',
},
])
```
### loadApp(name: string, options?: LoadAppOptions) : App

用于手动加载子应用，除了路由驱动外，还可以通过此方法来手动加载子应用。
- `name: string` 

通过 `run` 或 `registerApp` 进行注册的子应用名称
- `LoadAppOptions: Options` 

同run的参数，还可以通过 `cache: boolean` 来决定应用是否缓存
#### 

**示例**
```typescript
async function loadApp(name){
const app = await Garfish.loadApp(name);
// 如果在 beforeLoad 中返回 false，将阻止加载 app，此时就可能没有 app
if(!app) {
   return() =>{};
}

const{ mount, unMount, provider } = await app.run({
   sandbox:true,
   domGetter:'#submoduleByCunstom',
});

// 记得一定要 await，mount 方法内部会调用钩子，可能会含有异步行为
await mount();
   returnunMount;
};
```
### getGlobalObject() : Window

用于获取原生的全局对象，无论此时处于主应用还是子应用中。
```typescript
const nativeWindow = Garfish.getGlobalObject();
nativeWindow.localStorage.setItem();// 可以逃逸garfish的localstorage隔离
```
### setGlobalValue(key: string | symbol, value: any) : Garfish

用于给全局对象设置一个值，这会允许逃逸沙箱。
```typescript
Garfish.setGlobalValue('a',1);
console.log(Garfish.getGlobalObject().a);// 1
```
### clearEscapeEffect(key: string | symbol): Garfish

我们发现有一些特殊的行为会逃逸沙箱系统，我们可以使用此方法来清除逃逸的变量，正常情况用户不需要关注。
```typescript
// 由于目前使用this在非严格模式下会使得变量声明逃逸，可以避免这种写法，或手动清除
this.a =123;
Garfish.clearEscapeEffect('a');
```

# Router

Garfish通过Router来实现应用的切换以及路由守卫的功能。
### 注意

- 目前主应用仅支持history模式自动挂载子应用（可将activeWhen配置为函数激活条件来激活主应用为hash模式下应用） 

- 目前Garfish通过basepath隔离应用间的路由，避免发生像上面主应用和子应用路由冲突 

   - Garfish将会把主应用根路径+应用激活路径传递给子应用，子应用将其作为自己的基础路径，这样便会保证主子应用路由正常 

- 当主应用和子应用都具备路由时，请将主应用改造成history模式（由于目前Garfish并未将子应用路由和主应用路由进行环境隔离） 

   - 由于主应用路由和子应用处于同一路由执行环境，如果主应用为hash路由，子应用是history路由将会导致路由不符合规范 

      - 主应用进入详情页后地址为 [http://gar.byted.com#/gar-example/detail](http://gar.byted.com/#/gar-example/detail) ，加载为history的子应用后 

      - 路由变为 [http://gar.byted.com/app1#/gar-example/detail](http://gar.byted.com/app1#/gar-example/detail) 

- 主应用根路径为 [http://gar.byted.com/gar-example](http://gar.byted.com/gar-example) ，子应用激活路径为/app1 

- 子应用将会在provider中接收到 [http://gar.byted.com/gar-example/app1](http://gar.byted.com/gar-example/app1) 

- 子应用将其将其作为基础路径，在上面变更路由 

#### router.push({ path: string, query?: Record<string, string> }) : void

想要导航到不同的 URL，则使用 router.push 方法。这个方法会向 history 栈添加一个新的记录，所以，当用户点击浏览器后退按钮时，则回到之前的 URL。
> 注意点

- 如果有在 run 时配置，basename。将在跳转时增加 basename 作为跳转前缀。 

- 使用 Garfish 提供的路由方法，在已经打开子应用的场景下跳转对应子应用的子路由会触发组件更新（在非 Garfish 微前端环境，直接使用 history.pushState 跳转路由是不会触发对应路由的组件更新的，原因在于 vue 和 react 不是监听路由变化和触发组件更新）。 

- 本 api 可以在 react-router-prompt 触发多次时，配合 autoRefreshApp 配置。关闭其他跳转方法触发子应用刷新组件，可限制 prompt 触发多次或子应用额外卸载多次的场景。 

```typescript
<a onclick="window.Garfish.router.push({path: '/vue-a'})">Vue A</a><br/>
<a onclick="window.Garfish.router.push({path: '/vue-a/todo'})">Vue A sub route</a><br/>
<a onclick="window.Garfish.router.push({path: '/vue-b'})">Vue B</a><br/>
<a onclick="window.Garfish.router.replace({path: '/react2'})">react2</a><br/>
<a onclick="window.Garfish.router.push({path: '/error'})">error path</a><br/>
```
#### router.replace({ path: string, query?: Record<string, string> }) : void

跟 router.push 很像，唯一的不同就是，它不会向 history 添加新记录，而是跟它的方法名一样，替换掉当前的 history 记录。
### 路由守卫

正如其名，提供的导航守卫主要用来通过跳转或取消的方式守卫导航。在微前端环境中，跳转路由时，路由守卫在未调用 next 函数时，将会阻塞子应用的渲染（但是不能阻塞子应用内的路由跳转，因为子应用内的路由跳转不能被 Garfish 阻塞）。
#### router.beforeEach(to: RouterInfo, from: RouterInfo, next: Function): void

在路由跳转后，子应用挂载前触发。
```typescript
interface RouterInfo {
   fullPath:string;
   path:string;
   query:Object;
   matched:Array<AppInfo>;
}
```
- 每个守卫方法接收三个参数： 

   - to: 即将要进入的目标路由信息。 

- from: 即将离开的路由信息。 

- next: 阻塞执行回调。 

```typescript
Gar.router.beforeEach((to,from, next) =>{
// console.log(to, from);
   next();
})
Gar.router.afterEach((to,from, next) =>{
// console.log(to, from);
   next();
})

Gar.run(...);
```
> 注意点

- 将路由守卫注册放在 Gar.run前执行，否则将无法接收到首次加载是的路由钩子。 

- 若使用了路由守卫，请确保 next 函数被执行，否则将会阻塞路由内部加载逻辑。 

#### router.afterEach(to: RouterInfo, from: RouterInfo, next) : void

跟 router.afterEach 很像，唯一的不同就是，在路由跳转后，子应用挂载后触发。

# Channel

Garfish.channel 用于应用之间的通信。实际上，他有着与 node evnets(v11.13.0) 模块相同的 [api](https://nodejs.org/dist/v11.13.0/docs/api/events.html) 。
> 实际上Channel 也是继承自 EventEmitter 类，但是仅仅供内部使用，如果你是在开发插件，可以使用 Garfish 来通信，我们会在后面的版本中提供 **更加强大** 的应用间通信方式。

```typescript
Garfish.channel.on('event',function(a, b){
   console.log(a, b);// 'a', 'b'
   console.log(this=== Garfish.channel);// true
});

Garfish.channel.emit('event','a','b');
```
## 具体 case


```typescript
const App =() => {
   const handleLogin =userInfo=>{
      console.log(`${userInfo.name}has login`);
   }

   useEffect(() =>{
      window.Garfish.channel.on('login', handleLogin);
      return() =>{
         window.Garfish.channel.removeListener('login', handleLogin);
      }
   })
}
```
主应用触发登录事件：
```typescript
api.getLoginInfo.then(res=>{
   if(res.code ===0) {
      window.Garfish.channel.emit('login', res.data);
   }
})
```
# Props

## 简介

Garfish.props用于获取主应用传递过来的公共内容，用起共享数据，或传递指定内容给子应用。
可与mobx搭配使用，用于共享数据。 [mobx中文文档](https://cn.mobx.js.org/)
> 主应用共享数据

```typescript
import Garfish from '@byted/gar';
import{ observable, computed, action } from "mobx";

classStore {
   @observableprice =0;
   @observableamount =1;

   @computed get total() {
      return this.price *this.amount;
   }

   @action.bound
   increment() {
      this.amount++;
   }
}

Garfish.run({
   appID:'test_master_react',
   domGetter:'#submodule',
   basename: basePath,
   apps,
   props: {
      store:newStore()
   }
});
```
> 子应用获取数据

```typescript
let store =window.Garfish.props.store;
let price = store.price;
let amount = store.amount;
store.increment();
```
// => 或者从provider获取
```typescript
exportprovider({ dom, basename, store }) {
   return{
      render:()=>{
         //...
      },
      destroy:()=>{
         // ...
      }
   }
}
```

