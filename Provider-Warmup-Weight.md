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
