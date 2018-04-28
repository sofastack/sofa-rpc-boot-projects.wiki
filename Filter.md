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

<sofa:rpc-global-filter ref="sampleFilter"/>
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