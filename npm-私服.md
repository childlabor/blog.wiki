npm官方托管，开源免费，私有包需付费7刀/月。因此如果不打算开源项目，需要建立一个npm私服。

#### 选型一

[verdaccio](https://verdaccio.org/zh-CN/)，一个开源轻量的npm私服。

##### 要求：

- Node 版本10+
- npm >=5.x
- Web 界面支持 Chrome, Firefox, Edge, 和 IE11 浏览器。

##### 使用：

1. 安装
```
$ npm install --global verdaccio
```

2. 启动服务
```
$ verdaccio
```

```
// 配置ip访问
$ verdaccio -l 192.168.31.165:4873
```

3. 添加用户
```
$ npm adduser --registry http://localhost:4873
```

cd到私有库

4. 发布私有库
```
$ npm publish --registry http://localhost:4873
```

cd到项目

5. 安装私有库
```
$ npm install <package name> --registry http://localhost:4873
```

##### 可视化界面：

打开`http://localhost:4873`可以查看UI界面，点击对应包可进入查看README文档。

![示例1](https://raw.githubusercontent.com/836939563/printscreen/master/verdaccio/verdaccio示例1.jpg)

![示例2](https://raw.githubusercontent.com/836939563/printscreen/master/verdaccio/verdaccio示例2.jpg)


PS: 部署也有[官方](https://verdaccio.org/zh-CN/)的 Docker 镜像可供使用。

#### 选型二

通过`npm+git`的方式直接安装git私有仓库的项目。

```
// 示例
$ npm install git+https://github.com/childlabor/repo-component.git
or
$ npm install git+ssh://git@github.com:childlabor/repo-component.git
```

#### 总结
推荐使用verdaccio。部署简单方便，方便模块集中管理，权限控制等。

