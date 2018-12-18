# 环境依赖

目前大部分的网页开发都需要依赖webpack，用来压缩js代码。

## node
这个是必不可少的，首先肯定是需要安装的。

## webpack
相关依赖的安装，如果你安装的是全局的，就全部安装全局的，如果你安装本地项目，就都安装到本地项目。

如果你使用 webpack 4+ 版本，你还需要安装 CLI。
```
npm install --save-dev webpack-cli
```
**安装到本地**
```
npm install --save-dev webpack 
npm install --save-dev webpack@<version> 安装特定版本
```

**安装到全局**
```
npm install --global webpack
```