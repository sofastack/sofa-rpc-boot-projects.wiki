# 用户手册
在阅读该用户手册前建议先了解 [SOFARPC](https://github.com/alipay/sofa-rpc)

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
### 泛化调用
泛化调用方式能够在客户端不依赖服务端的接口情况下发起调用。目前支持 bolt 协议。由于不知道服务端的接口，因此需要通过字符串的方式将服务端的接口，调用的方法，参数及结果类进行描述。

* 接口描述
所有泛化调用都需要在服务引用的时候声明 interface 为 `com.alipay.sofa.rpc.api.GenericService`，这是 SOFARPC 提供的类。而真正的服务接口通过 sofa:global-attrs 元素的 generic-interface 属性声明。这样就完成了接口的描述。
```xml
<sofa:reference id="sampleGenericServiceReference" interface="com.alipay.sofa.rpc.api.GenericService">
   <sofa:binding.bolt>
      <sofa:global-attrs generic-interface="com.alipay.sofa.rpc.samples.generic.SampleGenericService"/>
   </sofa:binding.bolt>
</sofa:reference>
```

* 参数描述
由于客户端没有调用服务的参数类，因此通过 GenericObject 进行描述，GenericObject 持有一个 Map<String, Object> 类型的变量，你能够通过 GenericObject 提供的对该变量的操作方法将参数类的属性放到这个 Map 中，以此来描述参数类。如下就描述了参数类的一个 name 属性的值。
```java
GenericObject genericObject = new GenericObject("com.alipay.sofa.rpc.samples.generic.SampleGenericParamModel");
genericObject.putField("name", "Bible");
```

* 发起泛化调用
在上面讲到接口描述的时候已经通过 XML 配置声明了一个泛化引用的 bean ，通过这个泛化引用就能够发起调用了，调用的方式如下。如下发起泛化调用的第一个参数就是方法名，第二个参数就是参数类的全类名，第三个参数就是描述参数类的 GenericObject 。
```java
(GenericObject) sampleGenericServiceReference.$genericInvoke("sayGeneric",
            new String[] { "com.alipay.sofa.rpc.samples.generic.SampleGenericParamModel" },
            new Object[] { genericObject });
```

* 获取泛化结果
上面已经发起了泛化调用，如果客户端同样没有泛化结果的类，那么同样以 GenericObject 对调用结果进行描述。如下通过 GenericObject 的 getField 方法能够获取结果类的属性值，通过 GenericObject 的 getType 方法能够获取结果类的全类名。
```java
GenericObject result = (GenericObject) sampleGenericServiceReference.$genericInvoke("sayGeneric",
            new String[] { "com.alipay.sofa.rpc.samples.generic.SampleGenericParamModel" },
            new Object[] { genericObject });

System.out.println(result.getType());
System.out.println(result.getField("name"));
System.out.println(result.getField("value"));
```

* 泛化调用示例。
泛化调用还有其它的 API ,但是都和上文中的类似。下面给出一个示例演示泛化调用的其它 API 。
```java
/**
* Java Bean
*/
public class People {
    private String name;
    private int    age;
    
    // getters and setters
}


/**
 * 服务方提供的接口
 */
interface SampleService {
   String hello(String arg);
   People hello(People people);
   String[] hello(String[] args);
}

/**
 * 客户端
 */
public class ConsumerClass {
   GenericService genericService;

   public void do() {
      // 1. $invoke仅支持方法参数类型在当前应用的 ClassLoader 中存在的情况
      genericService.$invoke("hello", new String[]{ String.class.getName() }, "I'm an arg");
      
      // 2. $genericInvoke支持方法参数类型在当前应用的 ClassLoader 中不存在的情况。
      // 2.1 构造参数
      GenericObject genericObject = new GenericObject("com.alipay.sofa.rpc.test.generic.bean.People"); // 构造函数中指定全路径类名
      genericObject.putField("name", "Lilei"); // 调用putField，指定field值
      genericObject.putField("age", 15);
      
      // 2.2 进行调用，不指定返回类型，返回结果类型为GenericObject
      Object obj = genericService.$genericInvoke("hello", new String[]{"com.alipay.sofa.rpc.test.generic.bean.People"}, new Object[] { genericObject });
      Assert.assertTrue(obj.getClass == GenericObject.class);
      
      // 2.3 进行调用，指定返回类型
      People people = genericService.$genericInvoke("hello", new String[]{"com.alipay.sofa.rpc.test.generic.bean.People"}, new Object[] { genericObject }, People.class);
	  
      // 2.4 进行调用，参数类型是数组类型
      String[] result = (String[]) proxy.$genericInvoke("hello", new String[]{new String[0].getClass().getName()}, new Object[]{ new String[]{"args"} });
```

## 注册中心选择
SOFABoot RPC Starter 为用户提供多种注册中心选择和方便的配置。目前 bolt ， rest ， dubbo 都支持 Zookeeper 作为注册中心。另外 bolt ， rest 支持本地文件系统作为注册中心，该种模式一般用于测试。

* Zookeeper 模式
使用 Zookeeper 作为服务注册中心只需要在 application.properties 中如下配置即可：
```
com.alipay.sofa.rpc.registry.address=zookeeper://127.0.0.1:2181
```
SOFABoot RPC 也提供一个缓存文件，当 Zookeeper 不可用时，使用该缓存文件进行服务发现。配置该缓存文件的方式如下：
```
com.alipay.sofa.rpc.registry.address=zookeeper://xxx:2181?file=/home/admin/registry
```
如上 file 参数的值 `/home/admin/registry` 就是缓存文件。

* local 模式
使用本地文件作为服务注册中心在 application.properties 中如下配置即可：
```
com.alipay.sofa.rpc.registry.address=local:/home/admin/registry
```
其中 `/home/admin/registry` 就是使用的本地文件的目录。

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

* 方法级别配值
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

## Filter配置
SOFA-RPC 对请求与响应的过滤链处理方式是通过多个过滤器 Filter 来进行具体的拦截处理，该部分可由用户自定义 Filter 扩展。目前支持 bolt 协议。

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
2.服务生效方式。通过 sofa:global-attrs 元素的 filter 属性为该服务声明一个 Filter ，该Filter只对该服务生效。
```xml
<bean id="sampleFilter" class="com.alipay.sofa.rpc.samples.filter.SampleFilter"/>

<sofa:service ref="filterService" interface="com.alipay.sofa.rpc.samples.filter.FilterService">
    <sofa:binding.bolt>
        <sofa:global-attrs filter="sampleFilter"/>
    </sofa:binding.bolt>
</sofa:service>
```

## 自定义线程池
SOFARPC 支持自定义业务线程池。可以为指定服务设置一个独立的业务线程池，和 SOFARPC 自身的业务线程池是隔离的。多个服务可以共用一个独立的线程池。目前支持 bolt 协议。

在 SOFABoot 环境中可以如下为一个服务设置一个自定义线程池。
* 声明自定义线程池
如下声明一个自定义线程池，class必须为 `com.alipay.sofa.rpc.server.UserThreadPool`，这是 SOFARPC 提供的类， `init-method="init"` 也必须声明以进行初始化。
```xml
<bean id="customerThreadPool" class="com.alipay.sofa.rpc.server.UserThreadPool" init-method="init">
    <property name="corePoolSize" value="10"/>
    <property name="maximumPoolSize" value="10"/>
    <property name="queueSize" value="5"/>
    <property name="threadPoolName" value="customerThreadPool_name"/>
</bean>
```

* 为服务设置自定义线程池
如下通过 sofa:global-attrs 元素的 thread-pool-ref 属性为该服务设置自定义线程池。customerThreadPool 是上面自定义线程池的 bean id 。
```xml
<bean id="threadPoolServiceImpl" class="com.alipay.sofa.rpc.samples.threadpool.ThreadPoolServiceImpl"/>

<sofa:service ref="threadPoolServiceImpl" interface="com.alipay.sofa.rpc.samples.threadpool.ThreadPoolService">
    <sofa:binding.bolt>
        <sofa:global-attrs thread-pool-ref="customerThreadPool"/>
    </sofa:binding.bolt>
</sofa:service>
```

## 预热权重
SOFA RPC 提供了预热权重功能让客户端机器能够根据服务端的相应权重进行流量的分发。目前支持 bolt 协议。

在 SOFABoot 中，如下配置通过 sofa:global-attrs 的 warm-up-time 属性即可为该服务设置预热时间， warm-up-weight 属性为该服务设置预热期间权重， weight 属性为该服务设置预热完后的权重。客户端机器能够自动解析这些参数并进行按权重进行流量分发。
```java
<sofa:reference id="sampleRestFacadeReferenceBolt" interface="com.alipay.sofa.endpoint.facade.SampleFacade">
    <sofa:binding.bolt>
         <sofa:global-attrs warm-up-time="10000" warm-up-weight="10" weight="100"/>
     </sofa:binding.bolt>
</sofa:reference>
```
如上，该服务的预热期为10s，在预热期内权重为10，预热期结束后的正常权重为100。如果该服务一共发布在两个机器A,B上，A机器正处于预热期内，并使用上述配置，B已经完成预热，正常权重为200。那么客户端在调用的时候，此时流量分发的比重为10：200，A机器预热结束后，流量分发比重为100：200。

## 自动故障剔除
自动故障剔除会自动监控 RPC 调用的情况，对故障节点进行权重降级，并在节点恢复健康时进行权重恢复。目前支持 bolt 协议。

在 SOFABoot 中，只需要配置自动故障剔除的参数到 application.properties 即可。可以不完全配置，只配置自己关心的参数，其余参数会取默认值。需要注意的是 rpc.aft.regulation.effective 是该功能的全局开关，如果关闭则该功能不会运行，其他参数也都不生效。

* 自动故障剔除的配置参数意义

| 属性 | 描述 | 默认值 |
| :--- | :--- | :--- |
|com.alipay.sofa.rpc.aft.time.window | 时间窗口大小：对统计信息计算的周期。 | 10s |
|com.alipay.sofa.rpc.aft.least.window.count | 时间窗口内最少调用数：只有在时间窗口内达到了该最低值的数据才会被加入到计算和调控中。 | 10次 |
|com.alipay.sofa.rpc.aft.least.window.exception.rate.multiple | 时间窗口内异常率与服务平均异常率的降级比值：在对统计信息进行计算的时候，会计算出该服务所有有效调用ip的平均异常率，如果某个ip的异常率大于等于了这个最低比值，则会被降级。 | 6倍 |
|com.alipay.sofa.rpc.aft.weight.degrade.rate | 降级比率：地址在进行权重降级时的降级比率。 | 1/20 |
|com.alipay.sofa.rpc.aft.weight.recover.rate | 恢复比率：地址在进行权重恢复时的恢复比率。 | 2倍 |
|com.alipay.sofa.rpc.aft.degrade.effective | 降级开关：如果应用打开了这个开关，则会对符合降级的地址进行降级，否则只会进行日志打印。 | false(关闭) |
|com.alipay.sofa.rpc.aft.degrade.least.weight | 降级最小权重：地址权重被降级后的值如果小于这个最小权重，则会以该最小权重作为降级后的值。 | 0 |
|com.alipay.sofa.rpc.aft.degrade.max.ip.count | 降级的最大ip数：同一个服务被降级的ip数不能超过该值。 | 2 |
|com.alipay.sofa.rpc.aft.regulation.effective | 全局开关：如果应用打开了这个开关，则会开启整个单点故障自动剔除摘除功能，否则完全不进入该功能的逻辑。 | false(关闭) |

* 示例
```
com.alipay.sofa.rpc.aft.time.window=20
com.alipay.sofa.rpc.aft.least.window.count=30
com.alipay.sofa.rpc.aft.least.window.exception.rate.multiple=6
com.alipay.sofa.rpc.aft.weight.degrade.rate=0.5
com.alipay.sofa.rpc.aft.weight.recover.rate=1.2
com.alipay.sofa.rpc.aft.degrade.effective=ture
com.alipay.sofa.rpc.aft.degrade.least.weight=1
com.alipay.sofa.rpc.aft.degrade.max.ip.count=2
com.alipay.sofa.rpc.aft.regulation.effective=true
```
如上配置，打开了自动故障剔除功能和降级开关，当节点出现故障时会被进行权重降级，在恢复时会被进行权重恢复。每隔 20s 进行一次节点健康状态的度量，20s 内调用次数超过 30 次的节点才被作为计算数据，如果单个节点的异常率超过了所有节点的平均异常率的 6 倍则对该节点进行权重降级，降级的比率为 0.5 。权重最小降级到 1 。如果单个节点的异常率低于了平均异常率的 6 倍则对该节点进行权重恢复，恢复的比率为1.2 。单个服务最多降级 
 2 个ip。