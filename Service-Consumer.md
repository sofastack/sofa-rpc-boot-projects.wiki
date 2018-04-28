## 服务引用

在 XML 中配置如下，就能够引用 SOFARPC 服务：
```xml
<sofa:reference id="helloSyncServiceReference" interface="com.alipay.sofa.rpc.samples.invoke.HelloSyncService">
    <sofa:binding.bolt/>
</sofa:reference>
```
如上通过 sofa:reference 元素引用了一个服务，其中 id 属性表示该服务引用在 Spring 上下文中的唯一标识， interface 表示该服务的接口。 
 sofa:binding.bolt 表示该服务引用调用时使用的协议为 bolt 。

应用在启动时， SOFABoot RPC Starter 会为每一个服务引用生成一个远程调用的代理。

如下通过 id 获取到服务引用进行使用：
```java
HelloSyncService helloSyncServiceReference = (HelloSyncService) applicationContext
            .getBean("helloSyncServiceReference");
String result = helloSyncServiceReference.saySync("sync");
```
当然这只是从 Spring 中获取 bean 的一种方式。你也可以采用其它方式获取该引用。

每一个服务引用对应一个 sofa:binding 元素，也就是说如果想对同一个服务发起不同协议的调用，需要如下配置：
```xml
<sofa:reference id="boltHelloSyncServiceReference" interface="com.alipay.sofa.rpc.samples.invoke.HelloSyncService">
    <sofa:binding.bolt/>
</sofa:reference>
<sofa:reference id="restHelloSyncServiceReference" interface="com.alipay.sofa.rpc.samples.invoke.HelloSyncService">
    <sofa:binding.rest/>
</sofa:reference>
<sofa:reference id="dubboHelloSyncServiceReference" interface="com.alipay.sofa.rpc.samples.invoke.HelloSyncService">
    <sofa:binding.dubbo/>
</sofa:reference>
```