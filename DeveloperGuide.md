# 开发者指南

## 模块设计
目前分为如下几个模块：

### 编程界面解析。
* 负责解析各种类型的编程界面。
* 主要在com.alipay.sofa.rpc.boot.runtime包。

### 数据生效到RPC组件。
* 负责将编程界面解析出的数据模型生效于 SOFARPC 。
* 主要在com.alipay.sofa.rpc.boot.container包。

### 上下文及生命周期事件。
* 监听Spring上下文事件，并发布自定义事件。帮助控制整个框架的生命周期。
* 主要在com.alipay.sofa.rpc.boot.context包。

### 配置。
* 负责领域配置的初始化及维护。
* 负责运行时参数读取。

## 迭代计划
* 支持注解形式的服务发布与引用。
