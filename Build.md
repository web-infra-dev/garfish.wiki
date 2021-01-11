如果你想参与 Garfish 的开发或贡献代码，确保你安装以下依赖和插件（vscode 插件）
- 安装Eslint插件 

- 安装EditorConfig for VS Code插件 


克隆完本仓库后
```shell
$ npm install
$ lerna bootstrap
```
## 项目结构

- dev: 完整的 Garfish 调试模板，里面存放一个 main 模块和多个子模块 

- packages: 存放所有的子包（包括 runtime、tools 和 private 的包） 

   - core: rumtime 和 plugin 相关的包 

      - garfish: garfish runtime 的入口包 

      - router: 路由 

      - sandbox: 沙箱 

      - statistics: 信息收集上报的插件 


   - tool: garfish cli 和其他工具包 

      - cli: cli 的基础包 

      - cli-create: 创建微前端工程模板 

      - cli-dev: 调试微前端 

      - proxy: whistle 相关代理 api 的封装 

      - shared: tool 公共依赖包 


- scripts: 与构建调试相关的相关脚本，熟悉他们会很有帮助 

   - dev.js: 调试开发的自动化脚本，启动 dev 工程并自动 watch 源码 

   - build.js: 使用 rollup 打包成多种格式的包 

   - createPackage.js: 生成新的子包模板工程 

   - utils.js: 一些工具函数 

   - verifyCommit.js: commit 信息的校验 


## 打包介绍
Garfish runtime 相关的包使用 rollup 来构建，每个子包使用同一份脚本来构建，当然也可以做差异化的配置，在子包下的 package.json 下面中增加 buildOptions，他有以下字段，打包的文件将生成到 dist 下，使用 npm run build:core 可以打包 core 下面所有的包

```javascript
  "buildOptions": {
    "name": "garfish", // 当打包成 umd 或者 esm-browser，以此为例，将以 Garfish 的 namespace 注入到 window 中。没有指定时，默认用子包文件夹转为驼峰后的名字
    "devTemplate": "complete", // 选择需要调试的模板，complete 或 module
    "formats": [ // 制定需要打包的格式
      "umd",
      "cjs",
      "esm-browser",
      "esm-bundler"
    ]
  }
```
我们以 garfish 这个子包为例介绍打包的流程
```shell
$ yarn build core -n
```
- -f: formats，指定打包格式 

- -n: nocheck，打包时不检查 ts 类型错误 

- -s: sourcemap，打包后生成 sourcemap 

- -m: mergetypes，打包完成后合并类型声明为一个 .d.ts 

- -e: noExternal，garfish 内部所用到的包都打进一个文件中 

- dist/garfish.cjs.js: cjs 的包，里面包含所有的警告和提示信息 

- dist/garfish.cjs.prod.js: cjs 的包，所有的警告信息都被删除掉了 

- dist/garfish.esm-browser.js: esm 的包，子包用到依赖都被打进来了 

- dist/garfish.esm-bundler.js: esm 的包，子包的依赖都没有被打进来，供使用者在类 webpack 的打包工具的帮助下的场景使用 

## 打包产物介绍
- dist/garfish.cjs.js: cjs 的包，里面包含所有的警告和提示信息
- dist/garfish.cjs.prod.js: cjs 的包，所有的警告信息都被删除掉了
- dist/garfish.esm-browser.js: esm 的包，子包用到依赖都被打进来了
- dist/garfish.esm-bundler.js: esm 的包，子包的依赖都没有被打进来，供使用者在类 webpack 的打包工具的帮助下的场景使用
- dist/garfish.umd.js: umd 的包，兼容多种格式，子包的依赖都被打进来了

