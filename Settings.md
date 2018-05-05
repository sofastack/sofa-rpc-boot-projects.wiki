## 参数设置

SOFABoot RPC Starter 提供了方便的参数设置方式。这些参数目前可以分为两个部分，一部分是如端口，注册中心地址等配置，这类配置在 
 application.properties 中。另一部分是如超时时间等配置，这类配置在 XML 中。

### XML 配置
* 调用超时时间

如下是设置超时时间的方式，单位为ms。如果调用超过了这个时间则会抛出异常。服务端和客户端都可以设置，以客户端的超时时间设置优先。默认客户端为3000，服务端无。目前对 bolt ， rest ， dubbo生效。
```xml
<sofa:binding.bolt>
    <sofa:global-attrs timeout="3000"/>
</sofa:binding.bolt>
```

* 获取地址等待时间

如下是设置获取地址等待时间，单位为ms。在启动时如果服务引用方等待超过了这个时间则不会再等待地址，会继续启动。客户端设置，默认为-1，表示会一直等待到地址为止。目前对 bolt ， rest 生效。
```xml
<sofa:binding.bolt>
    <sofa:global-attrs address-wait-time="30000"/>
</sofa:binding.bolt>
```

* 建立连接超时时间

如下是设置建立连接超时时间，单位为 ms 。在建立连接时如果耗时超过了这个时间则会抛出异常。客户端设，默认为 5000 。目前对 bolt ， rest 生效。
```xml
<sofa:binding.bolt>
    <sofa:global-attrs connect.timeout="30000"
</sofa:binding.bolt>
```

* 权重

如下是设置权重。客户端在发起调用时，如果采用的算法是随机调用，则会根据该权重来进行随机。服务端设置，默认为 100 。目前对 bolt生效。
```xml
<sofa:binding.bolt>
    <sofa:global-attrs weight="200"/>
</sofa:binding.bolt>
```

* 方法级别配置

如下， sofa:method 元素是方法级别的配置。 方法级别的配置优先级比服务级别的更高。name 属性指定了方法的名字。支持调用超时时间，调用方式，回调类的设置。方法级别的配置与服务级别的配置所生效的协议一样。
```xml
<sofa:binding.bolt>
    <sofa:method name="sayHi" timeout="3000" type="sync" callback-ref="xxx"/>
</sofa:binding.bolt>
```

* 其它设置

其它配置还包括 filter ， thread-pool-ref ,  warm-up-weight , warm-up-time , callback-ref , type ,  generic-interface 等和具体功能相关，已在本文档其它部分有讲解。

### application.properties 配置

| 属性 | 描述 | 默认值 |
| :--- | :--- | :--- |
| spring.application.name | 应用名 |  |
| logging.path | 日志路径 |  |
| com.alipay.sofa.rpc.bolt.port | bolt 端口 | 22000 |
| com.alipay.sofa.rpc.bolt.io.thread.count | bolt 的 io 线程数 |  |
| com.alipay.sofa.rpc.bolt.executor.thread.count | bolt 的业务线程最大值 | 200 |
| com.alipay.sofa.rpc.bolt.accepts.count | bolt 能够支持的最大长连接数 | 100000 |
| com.alipay.sofa.rpc.rest.hostname | rest 的 hostname |  |
| com.alipay.sofa.rpc.rest.port | rest 端口 | 8341 |
| com.alipay.sofa.rpc.rest.io.thread.count | rest 的 io 线程数 | cpu 核数 * 2 |
| com.alipay.sofa.rpc.rest.executor.thread.count | rest 的业务线程数 | 200 |
| com.alipay.sofa.rpc.rest.max.request.size | rest 的最大 byte 请求长度 | 1024 * 1024 * 10 |
| com.alipay.sofa.rpc.rest.telnet | rest 是否支持 telnet | true |
| com.alipay.sofa.rpc.rest.daemon | rest 是否支持 daemon | true |
| com.alipay.sofa.rpc.dubbo.port | dubbo 的端口 | 20880 |
| com.alipay.sofa.rpc.dubbo.io.thread.count | dubbo 的 io 线程数 | cpu 核数 + 1 |
| com.alipay.sofa.rpc.dubbo.executor.thread.count | dubbo 的业务线程数| 100 |
| com.alipay.sofa.rpc.dubbo.accepts.count | dubbo能够支持的最大长连接数 | 0，表示不限制 |