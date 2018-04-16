# 开发者指南

## rpc-sofa-boot-starter 模块设计
包路径全部放在 `com.alipay.sofa.rpc.boot` 下。

目前分为如下几个包：
- `com.alipay.sofa.rpc.boot.common`:  公共包
- `com.alipay.sofa.rpc.boot.config`:  负责领域配置的初始化及维护，以及运行时参数读取。
- `com.alipay.sofa.rpc.boot.container`:  将各种编程界面解析出的数据转换为 SOFARPC 数据模型，对应到 SOFARPC 的API。
- `com.alipay.sofa.rpc.boot.context`:  监听 Spring 上下文事件，并发布自定义事件，帮助控制整个框架的生命周期。
- `com.alipay.sofa.rpc.boot.health`:  集成 SOFABoot 的监控检查能力。
- `com.alipay.sofa.rpc.boot.log`: 集成 SOFABoot 的日志管控能力
- `com.alipay.sofa.rpc.boot.runtime`: 负责解析各种类型的编程界面，注册到 SOFABoot runtime 中。 

## RoadMap
* 支持注解形式的服务发布与引用。
