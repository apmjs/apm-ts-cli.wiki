## 简介

> APM (AMD Package Manager) is a npm-based package manager for AMD.

APM是一种包管理的方式，APM发布时满足AMD及APMJS规范即可，而内部实现是自由的。本文结合基于APM-TS-CLI实践，介绍一个标准的APM Package工程的内部设计。

[APM-TS-CLI](https://github.com/apmjs/apm-ts-cli)是一个能够快速创建APM Package工程的cli工具，构建出的工程集成TS编译、测试、覆盖率、本地server等功能。

## 快速实践

### 安装cli

```bash
sudo npm i apm-ts-cli -g
```

### 创建项目

在当前目录新建hello-apm目录，并以此目录创建工程，过程中的选择皆回车选择默认

```bash
apm-ts init hello-apm
```

进入到工程目录，并完成安装（如果网络不好，请自行使用镜像或cnpm等安装）
```bash
cd hello-apm
npm install
cd demo && apmjs install
```

### 预览项目

默认配置下，工程会包含一个简单的示例，现在让我们本地运行起这个示例。

回到工程目录，进行第一次编译（默认发布产出到dist目录）
```bash
# 回到hello-apm目录
cd ../ && pwd
# xxxxx/hello-apm

npm run build
npm start
```

按照提示访问 http://127.0.0.1:8077/demo/?debug 即可预览demo

### 目录结构

以下是安装完成后，项目的主要目录结构
```
.
├── package.json
├── tsconfig.json                   本地编译、测试ts编译配置
├── tscompile.json                  amd发布编译配置
├── tslint.json                     tslint规范配置
├── gulpfile.js                     构建代码
├── .travis.yml                     travis持续集成配置（Github等平台）
├── src                             代码目录
│   └── *.ts                        ts源码
├── dist                            发布目录
│   └── *                           编译后的js文件
├── test                            测试目录
│   └── *.ts                        测试源码
└── demo                            本地Server测试项目目录
│   ├── amd_modules                 测试项目依赖的apm包安装目录
│   ├── package.json                测试项目配置（主要配置其他apm依赖）
│   ├── index.html                  入口文件
│   └── *
├── docs                            执行npm run doc后生成的文档目录
├── coveralls                       执行npm run cover后生成的测试报告目录
└── README.md

```


## 原则与建议

## 编写一个APMJS包



