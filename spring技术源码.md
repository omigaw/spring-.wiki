# 一、IOC和DI
    IOC:控制反转，是Spring的核心。控制反转指的是将对象的创建交给Spring容器管理，这样做一方面有利于代码解耦，另一方面便于对bean的生命周期统一管理，也就是提取bean的一些共有属性：前置处理函数、后置处理函数、销毁等进行封装。
    DI:依赖注入。依赖注入是控制反转的实现方式，通过依赖注入给bean对象添加依赖的各种属性。
# 二、Spring的IOC容器设计
    Spring中有两个系列的容器：1.实现BeanFactory接口的简单IOC容器，这些容器提供了IOC容器的基本功能。2.实现ApplicationContext接口的应用上下文，这些应用上下文不仅提供了IOC容器的基本功能，而且提供了一些高级功能，是IOC容器的高级形式。
## 1.BeanFactory 系列容器接口
    BeanFacotory是IOC容器最顶层的接口，定义了IOC容器的基本规范。Beanfactory共有三个直接的子接口：
    * ListableBeanFactory:Bean是可列表化的。
    * HierarchicalBeanFactory：Bean是有继承关系的，可以管理父IOC容器。
    * AutowireCapableBeanFactory：Bean是自动装配的。
    BeanFactory接口定义了IOC容器最基本的形式，DefaultListableBeanFactory、XmlBeanFactory等是基本IOC容器的具体实现。
## 2.ApplicationContext系列容器接口
    ApplicationContext作为一系列重要的容器产品，一方面继承了BeanFactory基本的IOC容器功能；另一方面，对BeanFactory进行了功能扩展。ApplicatonContext继承了一系列接口，为基本的IOC容器扩展了高级的容器特性，例如：
    * ApplicationEventPublisher：支持应用事件
    * MessageSource：支持国际化信息源
    * ResourcePatternResolver：允许以路径模式定位Resource
    * EnvironmentCapable：应用上下文环境检查
   FileSystemXmlApplicationContext和ClassPathXmlApplicationContext是常用的应用上下文，二者分别实现了从文件系统和类路径读取以XML格式定义的BeanDefinition的功能
# 三、IOC容器初始化 —— Resource定位
   在使用IOC容器之前，需要定义一个Resource来定位容器BeanDefinition的资源文件，以FileSystemXmlApplicationContext为例，ApplicationContext的Resource定位过程为：
   * refresh
   * obtaionFreshBeanFactory
   * refreshBeanFactory
   * loadBeanDefinitions
   * loadBeanDefinitios
   * getResources
   * getResource
   * 
# 四、IOC容器初始化 —— BeanDefinition载入
# 五、IOC容器初始化 —— BeanDefinition注册
# 六、IOC容器初始化 —— BeanDefinition解析
# 七、依赖注入过程
