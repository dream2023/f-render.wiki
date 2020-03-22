> [fgen-cli](https://github.com/dream2023/fgen-cli) 是`vue-ele-form-generator`的cli工具，具体介绍请点击[链接](https://github.com/dream2023/fgen-cli)

> 如果需要将[fgen-cli](https://github.com/dream2023/fgen-cli)部署到服务器，就需要以守护进程的方式启动，这里推荐 [forever](https://www.npmjs.com/package/forever) 进行管理

## 安装 forever
``` bash
npm install forever -g
```

## 基本使用

```bash
forever start $(which fgen)
```

## 指定端口
```bash
forever start $(which fgen) -p 9090
```

然后打开浏览器，输入IP + 端口就可以愉快的访问了(*^▽^*)

> 可以通过 `forever list` 查看进程情况， 并通过 `logfile` 查看输出结果