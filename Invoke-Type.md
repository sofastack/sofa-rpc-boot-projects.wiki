## 调用方式
文档上述部分都是使用的同步调用方式， SOFARPC 还提供了另外的调用方式，在 SOFABoot 环境中使用其它调用方式如下：

### Future方式
Future 方式下，客户端发起调用后不会等待服务端的结果，继续执行后面的业务逻辑。服务端返回的结果会被 SOFARPC 缓存，当客户端需要结果的时候，需要主动获取。目前支持 bolt 协议。

使用 Future 方式需要在服务引用的时候通过 sofa:global-attrs 元素的 type 属性声明调用方式为 future 。这样使用该服务引用发起调用时就是使用的 Future 方式了。
```xml
<sofa:reference id="helloFutureServiceReference" interface="com.alipay.sofa.rpc.samples.invoke.HelloFutureService">
    <sofa:binding.bolt>
        <sofa:global-attrs type="future"/>
    </sofa:binding.bolt>
</sofa:reference>
```
获取结果有两种方式：
* 直接获取结果。
第一个参数是获取结果的超时时间，第二个参数表示是否清除线程上下文中的结果。
```java
String result = (String)SofaResponseFuture.getResponse(0,true);
```
* 获取原生Futrue
该种方式会获取 jdk 原生的 Future ，参数表示是否清除线程上下文中的结果。结果放在了该 Future 中，获取结果的方式就是 jdk 的 Future 获取方式了。
```java
Future future = SofaResponseFuture.getFuture(true);
```

### 回调方式
回调方式下，客户端提前设置一个回调实现类，在发起调用后不会等待结果。 SOFA-RPC 在获取到服务端的接口后会自动执行该回调实现。目前支持 bolt 协议。

客户端回调类需要实现 `com.alipay.sofa.rpc.core.invoke.SofaResponseCallback` 接口。使用回调方式需要在服务引用的时候通过 sofa:global-attrs 元素的 type 属性声明调用方式为 callback ，再通过 callback-ref 声明回调的实现类。这样使用该服务引用发起调用时就是使用的回调方式了，并在结果返回时由 SOFARPC 自动执行该回调类。
```xml
<bean id="callbackImpl" class="com.alipay.sofa.rpc.samples.invoke.CallbackImpl"/>
<sofa:reference id="helloCallbackServiceReference" interface="com.alipay.sofa.rpc.samples.invoke.HelloCallbackService">
    <sofa:binding.bolt>
        <sofa:global-attrs type="callback" callback-ref="callbackImpl"/>
    </sofa:binding.bolt>
</sofa:reference>
```

### 单向方式
在单向方式下，客户端发送请求后不会等待服务端返回的结果，并且会忽略服务端的处理结果。目前支持 bolt 协议。

使用单向方式需要在服务引用的时候通过 sofa:global-attrs 元素的 type 属性声明调用方式为 oneway ，这样使用该服务引用发起调用时就是使用的单向方式了。
```xml
<sofa:reference id="helloOneWayServiceReference" interface="com.alipay.sofa.rpc.samples.invoke.HelloOneWayService">
    <sofa:binding.bolt>
        <sofa:global-attrs type="oneway"/>
    </sofa:binding.bolt>
</sofa:reference>
```