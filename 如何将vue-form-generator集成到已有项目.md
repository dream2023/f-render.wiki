
首先本项目是开源免费，想要商用和公司内部使用都是没有问题，一下介绍如何集成到已有的项目

## 1. iframe方式

### 1.1 部署

你需要部署一个`vue-ele-form-generator` ，具体的部署细节已有[wiki介绍](https://github.com/dream2023/fgen-cli/wiki/%E5%A6%82%E4%BD%95%E4%BB%A5%E5%AE%88%E6%8A%A4%E8%BF%9B%E7%A8%8B%E6%96%B9%E5%BC%8F%E5%90%AF%E5%8A%A8fgen-cli) 或者 直接使用[线上的地址](https://dream2023.gitee.io/vue-ele-form-generator/)

2.2 iframe使用

```html
<template>
  <div>
    <!-- 具体宽高和边框, 可以自定义 -->
    <iframe
      width="100%"
      height="500px"
      frameborder="no"
      style="border: 1px solid #eee"
      src="https://dream2023.gitee.io/vue-ele-form-generator/"
    ></iframe>
  </div>
</template>
```

## 2.组件方式

> 这种方式虽然简单好用，但很可惜，目前还不支持。需要处理单独部署和组件形式的融合，因为如何以组件形式，则需要与主程序数据交互。不过已经筹备在做：

在支持后，将会用如下方式集成：

```bash
# 安装
yarn add vue-ele-form-generator
```

```html
<template>
 <div>
    <!-- 使用 -->
    <vue-ele-form-generator />
 </div>
</template>
```