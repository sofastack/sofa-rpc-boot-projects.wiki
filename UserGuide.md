# 用户手册
在阅读该用户手册前建议先了解 [SOFARPC](https://github.com/alipay/sofa-rpc)

## 服务发现和引用
在 XML 中配置如下，就能够发布和引用 SOFARPC 服务：
```xml
<bean id="helloSyncServiceImpl" class="com.alipay.sofa.rpc.samples.invoke.HelloSyncServiceImpl"/>
<sofa:service ref="helloSyncServiceImpl" interface="com.alipay.sofa.rpc.samples.invoke.HelloSyncService">
    <sofa:binding.bolt/>
</sofa:service>

<sofa:reference id="helloSyncServiceReference" interface="com.alipay.sofa.rpc.samples.invoke.HelloSyncService">
    <sofa:binding.bolt/>
</sofa:reference>
```
其中 service 元素表示发布该服务 binding 元素声明了该服务提供的调用协议。一个服务也可以如下发布多种协议：
```xml
<sofa:service ref="helloSyncServiceImpl" interface="com.alipay.sofa.rpc.samples.invoke.HelloSyncService">
    <sofa:binding.bolt/>
    <sofa:binding.dubbo/>
</sofa:service>
```

## 参数设置
在声明服务发布或引用的同时也可以设置需要的参数。
```xml
<sofa:reference id="helloSyncServiceReference" interface="com.alipay.sofa.rpc.samples.invoke.HelloSyncService">
    <sofa:binding.bolt>
        <sofa:global-attrs timeout="3000" address-wait-time="2000"/>
        <sofa:route target-url="127.0.0.1:22000"/>
        <sofa:method name="saySync" timeout="3000"/>
    </sofa:binding.bolt>
</sofa:reference>
```
如上示例， global-attrs 元素中可以设置调用超时，地址等待时间等参数； target-url 能够设置直连调用的地址； method 标签能够设置方法级别参数。

## 调用方式
在 SOFABoot 环境中使用不同的调用方式如下啊：

### future方式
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
该种方式会获取jdk原生的Future，参数表示是否清除线程上下文中的结果。
```java
Future future = SofaResponseFuture.getFuture(true);
```

### 回调方式
```xml
<bean id="callbackImpl" class="com.alipay.sofa.rpc.samples.invoke.CallbackImpl"/>
<sofa:reference id="helloCallbackServiceReference" interface="com.alipay.sofa.rpc.samples.invoke.HelloCallbackService">
    <sofa:binding.bolt>
        <sofa:global-attrs type="callback" callback-ref="callbackImpl"/>
    </sofa:binding.bolt>
</sofa:reference>
```

### 单向方式
```xml
<bean id="helloOneWayServiceImpl" class="com.alipay.sofa.rpc.samples.invoke.HelloOneWayServiceImpl"/>
<sofa:service ref="helloOneWayServiceImpl" interface="com.alipay.sofa.rpc.samples.invoke.HelloOneWayService">
    <sofa:binding.bolt>
        <sofa:global-attrs type="oneway"/>
    </sofa:binding.bolt>
</sofa:service>
```
### 泛化调用
客户端在不需要依赖服务端的接口情况下就能够发起调用。
```xml
<sofa:reference id="sampleGenericServiceReference" interface="com.alipay.sofa.rpc.api.GenericService">
   <sofa:binding.bolt>
      <sofa:global-attrs generic-interface="com.alipay.sofa.rpc.samples.generic.SampleGenericService"/>
   </sofa:binding.bolt>
</sofa:reference>
```
这样就可以获取该服务引用发起泛化调用了。
```java
GenericService sampleGenericServiceReference = (GenericService) applicationContext.getBean("sampleGenericServiceReference");

GenericObject genericObject = new GenericObject("com.alipay.sofa.rpc.samples.generic.SampleGenericParamModel");
genericObject.putField("name", "Bible");

GenericObject result = (GenericObject) sampleGenericServiceReference.$genericInvoke("sayGeneric",
            new String[] { "com.alipay.sofa.rpc.samples.generic.SampleGenericParamModel" },
            new Object[] { genericObject });

System.out.println(result.getType());
System.out.println(result.getField("name"));
System.out.println(result.getField("value"));
```


## Filter配置
在 SOFABoot 环境中可以方便的进行 Filter 的配置。首先自定义一个 Filter ，需要继承 `com.alipay.sofa.rpc.filter.Filter` 。
```java
public class SampleFilter extends Filter {
    @Override
    public SofaResponse invoke(FilterInvoker invoker, SofaRequest request) throws SofaRpcException {

        System.out.println("SampleFilter before");

        try {
            return invoker.invoke(request);
        } finally {
            System.out.println("SampleFilter after");
        }
    }
}
```
然后需要生效该自定义Filter，生效方式有两种。

1.全局生效方式。通过 rpc-global-filter 元素配置一个对所有服务都会生效的 Filter 。
```xml
<bean id="sampleFilter" class="com.alipay.sofa.rpc.samples.filter.SampleFilter"/>

<sofa:rpc-global-filter ref="com.alipay.sofa.rpc.samples.filter.SampleFilter"/>
```  
2.服务生效方式。只对指定的服务生效。
```xml
<bean id="sampleFilter" class="com.alipay.sofa.rpc.samples.filter.SampleFilter"/>

<sofa:service ref="filterService" interface="com.alipay.sofa.rpc.samples.filter.FilterService">
    <sofa:binding.bolt>
        <sofa:global-attrs filter="sampleFilter"/>
    </sofa:binding.bolt>
</sofa:service>
```

## 自定义线程池
在 SOFABoot 环境中可以如下为一个服务设置一个自定义线程池。
```xml
<bean id="customerThreadPool" class="com.alipay.sofa.rpc.server.UserThreadPool" init-method="init">
    <property name="corePoolSize" value="10"/>
    <property name="maximumPoolSize" value="10"/>
    <property name="queueSize" value="5"/>
    <property name="threadPoolName" value="customerThreadPool_name"/>
</bean>

<bean id="threadPoolServiceImpl" class="com.alipay.sofa.rpc.samples.threadpool.ThreadPoolServiceImpl"/>

<sofa:service ref="threadPoolServiceImpl" interface="com.alipay.sofa.rpc.samples.threadpool.ThreadPoolService">
    <sofa:binding.bolt>
        <sofa:global-attrs thread-pool-ref="customerThreadPool"/>
    </sofa:binding.bolt>
</sofa:service>
```

## 预热权重
在 SOFABoot 中，如下配置预热时间，预热期间权重和预热完后的权重即可。
```java
<sofa:reference id="sampleRestFacadeReferenceBolt" interface="com.alipay.sofa.endpoint.facade.SampleFacade">
    <sofa:binding.bolt>
         <sofa:global-attrs weight="100" warm-up-time="10000" warm-up-weight="10"/>
     </sofa:binding.bolt>
</sofa:reference>
```
如上，该服务的预热期为10s，在预热期内权重为10，预热期结束后的正常权重为100。如果该服务一共发布在两个机器A,B上，A机器正处于预热期内，并使用上述配置，B已经完成预热，正常权重为200。那么客户端在调用的时候，此时流量分发的比重为10：200，A机器预热结束后，流量分发比重为100：200。

## 自动故障剔除
在 SOFABoot 中，只需要配置自动故障剔除的参数到application.properties即可。可以不完全配置，只配置自己关心的参数，其余参数会取默认值。
```
rpc.aft.time.window=20
rpc.aft.least.window.count=30
rpc.aft.least.window.exception.rate.multiple=6
rpc.aft.weight.degrade.rate=0.5
rpc.aft.weight.recover.rate=1.2
rpc.aft.degrade.effective=ture
rpc.aft.degrade.least.weight=1
rpc.aft.degrade.max.ip.count=2
rpc.aft.regulation.effective=true
```
自动故障剔除的配置参数意义如下

| 属性 | 对应 SOFAPRC API 属性 | 描述 | 默认值 |
| :--- | :--- | :--- | :--- |
|rpc.aft.time.window| timeWindow | 时间窗口大小：对统计信息计算的周期。 | 10s |
|rpc.aft.least.window.count| leastWindowCount | 时间窗口内最少调用数：只有在时间窗口内达到了该最低值的数据才会被加入到计算和调控中。 | 10次 |
|rpc.aft.least.window.exception.rate.multiple| leastWindowExceptionRateMultiple | 时间窗口内异常率与服务平均异常率的降级比值：在对统计信息进行计算的时候，会计算出该服务所有有效调用ip的平均异常率，如果某个ip的异常率大于等于了这个最低比值，则会被降级。 | 6倍 |
|rpc.aft.weight.degrade.rate| weightDegradeRate | 降级比率：地址在进行权重降级时的降级比率。 | 1/20 |
|rpc.aft.weight.recover.rate| weightRecoverRate | 恢复比率：地址在进行权重恢复时的恢复比率。 | 2倍 |
|rpc.aft.degrade.effective| degradeEffective | 降级开关：如果应用打开了这个开关，则会对符合降级的地址进行降级，否则只会进行日志打印。 | false(关闭) |
|rpc.aft.degrade.least.weight| degradeLeastWeight | 降级最小权重：地址权重被降级后的值如果小于这个最小权重，则会以该最小权重作为降级后的值。 | 0 |
|rpc.aft.degrade.max.ip.count| degradeMaxIpCount | 降级的最大ip数：同一个服务被降级的ip数不能超过该值。 | 2 |
|rpc.aft.regulation.effective| regulationEffective | 全局开关：如果应用打开了这个开关，则会开启整个单点故障自动剔除摘除功能，否则完全不进入该功能的逻辑。 | false(关闭) |

