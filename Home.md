Welcome to the eve-manager wiki!
###前台使用Angular2 Cli 快速开发
具体可访问官网： https://cli.angular.io/

###具体使用内容：
1. 安装配置

提前完成typescript 的安装 ， 最后安装 angular-cli

`npm install -g typescript typings`

`npm install -g angular-cli`

2. cli操作

----创建----`ng generate`：`ng generate component my-new-component`

可创建的内容有Component、Directive、Pipe、Service

----运行----`ng server`:

`ng serve // 运行`

`ng serve --port 4201 --live-reload-port 49153 // 指定运行`

`ng serve -prod // 配置运行 相关联文件  src/client/app/environment.ts , config/environment.dev.ts ,config/environment.prod.ts`

`ng build -prod // 注意`

3. 测试

angular-cli实现了Karma和e2e两种测试
`ng test`     `ng e2e`



