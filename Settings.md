## 参数设置

SOFABoot RPC Starter 提供了方便的参数设置方式。这些参数目前可以分为两个部分，一部分是如端口，注册中心地址等配置，这类配置在 
 application.properties 中。另一部分是如超时时间等配置，这类配置在 XML 中。

### XML 配置
* 调用超时时间

如下是设置超时时间的方式，单位为ms。如果调用超过了这个时间则会抛出异常。服务端和客户端都可以设置，以客户端的超时时间设置优先。默认客户端为3000，服务端无。目前对 bolt ， rest ， dubbo 生效。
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

* lazy 连接

默认情况下客户端在注册中心推送地址到客户端时就立即建立好连接，这个过程通常是在第一次调用之前进行的。如果设置服务引用的属性 lazy 为 true ，客户端在第一次调用时才和所要调用的远程地址建立连接。默认为 false 。

如下设置 lazy 连接方式，将 lazy 属性设为 true 。目前支持 bolt 和 dubbo 协议。
```xml
<sofa:reference id="lazyServiceReferenceBolt" interface="com.alipay.sofa.rpc.samples.lazy.LazyService">
    <sofa:binding.bolt>
        <sofa:global-attrs lazy="true"/>
    </sofa:binding.bolt>
</sofa:reference>
```

* check 属性

默认情况下客户端在启动时，服务引用不要求存在可用的地址和连接。如果设置服务引用的属性 check 为 true，客户端在启动时，服务引用会检查是否存在对应的地址和连接，如果不存在会抛出异常。默认为 false 。

如下设置 check 连接方式，将 check 属性设为 true 。目前支持 bolt 和 dubbo 协议。
```xml
<sofa:reference id="checkServiceReferenceBolt" interface="com.alipay.sofa.rpc.samples.check.CheckService">
    <sofa:binding.bolt>
        <sofa:global-attrs check="true"/>
    </sofa:binding.bolt>
</sofa:reference>
```

* 重试次数

重试次数，即在第一次调用失败后重试的最大次数，如果重试成功则不再继续重试。默认为 0 。

如下设置调用次数，利用 retries 属性指定重试次数。目前支持 bolt 和 dubbo 协议。
```xml
<sofa:reference id="retriesServiceReferenceBolt" interface="com.alipay.sofa.rpc.samples.retries.RetriesService">
    <sofa:binding.bolt>
        <sofa:global-attrs retries="2"/>
    </sofa:binding.bolt>
</sofa:reference>
```

* 负载均衡

如下选择负载均衡的方式，利用 loadBalancer 属性指定调用时候使用的负载均衡策略。默认为 random 。

目前支持 random ， localPref ， roundRobin ， consistentHash ， weightRoundRobin 五种负载均衡策略，具体可见 [SOFARPC 负载均衡相关介绍](https://github.com/alipay/sofa-rpc/wiki/Load-Balance)。目前支持bolt协议。
```xml
<sofa:reference id="loadBalancerServiceReference" interface="com.alipay.sofa.rpc.samples.loadBalancer.LoadBalancerService">
    <sofa:binding.bolt>
        <sofa:global-attrs loadBalancer="random"/>
    </sofa:binding.bolt>
</sofa:reference>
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
| logging.level.com.alipay.sofa.rpc.boot | sofa-rpc-boot-start的日志级别(starter自身的日志) |info |
| logging.level.com.alipay.sofa.rpc| sofa-rpc的日志级别(sofa-rpc核心日志基本在这里) | info|
| com.alipay.sofa.rpc.bolt.port | bolt 端口 | 12200 |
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