## 泛化调用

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
