  Spring容器是Spring框架的核心。容器，用于创建对象并配置它们。此外，Spring IoC容器用于管理从创建到销毁的完整生命周期。它使用依赖注入(Dependency Injection, DI)来管理组件，这些对象称为Spring bean。容器使用配置元数据，这些元数据由Java代码、注释或XML以及Java POJO类表示.

Spring Bean的生命周期

Spring Bean生命周期回调
   为了与管理的Bean的生命周期相结合，以及定义Bean，Spring Framework 提供了大量的接口
     1：Lifecycle Callbacks
     2：ApplicationContextAware and BeanNameAware
     3：Other Aware Interfaces

Spring Bean生命周期回调方法
  1:初始化Bean之后回调方法
  2:预摧毁Bean前调用方法
在Spring bean生命周期中，初始化后回调方法是-


    

