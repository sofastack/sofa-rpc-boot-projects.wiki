## 服务发布

在 XML 中配置如下，就能够发布 SOFARPC 服务：
```xml
<bean id="helloSyncServiceImpl" class="com.alipay.sofa.rpc.samples.invoke.HelloSyncServiceImpl"/>
<sofa:service ref="helloSyncServiceImpl" interface="com.alipay.sofa.rpc.samples.invoke.HelloSyncService">
    <sofa:binding.bolt/>
</sofa:service>
```
如上，声明了一个服务实现 helloSyncServiceImpl 。通过 sofa:service 元素将该服务发布，其中 ref 属性表示发布的服务实例， interface 属性表示该服务的接口。而 sofa:binding.bolt 元素表示该服务会提供 bolt 协议调用通道。

服务发布会将该服务实例注册到对应协议的 server 上，并发布该服务的元数据信息到注册中心。

一个服务也可以通过多种协议进行发布，如下：
```xml
<sofa:service ref="helloSyncServiceImpl" interface="com.alipay.sofa.rpc.samples.invoke.HelloSyncService">
    <sofa:binding.bolt/>
    <sofa:binding.rest/>
    <sofa:binding.dubbo/>
</sofa:service>
```