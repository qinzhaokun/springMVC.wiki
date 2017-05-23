# Welcome to the springMVC wiki!

在web的世界里，都是用客户端发出请求，web服务器进行接收、处理并产生相应。

## MVC模型

Model（模型）：提供要展示的数据，包括数据和行为，用javabean表示。不过现在一般都分离出来，分为数据（数据层）和行为（服务层）。模型提供了数据和数据查询，状态更新等功能。

View （视图）：负责进行模型的展示，就是用户界面。

Controller （控制器）：接收用户请求，委派给模型出来，并把模型返回给视图进行展示。起到调度的作用。

Model2：在Java EE中，可认为它就是Web MVC模型，即控制器采用Servlet、模型采用javbean、视图采用JSP。

WEB MVC: 控制逻辑比较复杂，改进后采用前端控制器+应用控制器+页面控制器。前端控制器负责表现层的统一访问点，由其统一回调相应的功能方法，并且可以为多个请求提供共用的上下文。应用控制器选择具体的视图（视图管理）和具体的功能（页面控制器）。页面控制器是具体的功能处理代码，收集参数，封装参数到模型，转调具体业务对象处理模型。并返回逻辑视图名给前端控制器。上下文：将相关数据放置在上下文中，实现与协议无关，用ThreadLocal模式实现。

## Spring WEB MVC架构

1、用户发送请求到DispatchServlet，它是请求的统一访问点，进行全局的流程控制。

2、DispatchServlet会将请求转发给HandlerMapping，它会将请求映射为HandlerExecutionChain对象，包含一个Handler处理器（页面控制器）和多个拦截器。

3、DispatchServlet会将控制器传递给HandlerAdapter,它会将处理器包装成适配器，从而支持多种类型的处理器，这里是适配器模式的应用。

4、HanderAdapter会调用处理器的功能处理方法，完成处理，并返回一个ModelAndView对象。

5、ViewResolver将逻辑视图名解析为具体的view。view根据model进行渲染。

6、控制权返回给DispatchServlet，将其返回给用户。

几个重点关注的点：

DiaspatchServlet负责整个流程的控制；HandlerMapping负责请求映射出来。HandlerAdapter将页面处理器进行包装，使其支持多种类型的处理器。ViewResolver将逻辑视图名解析为具体的视图技术。

```
<!-- HandlerMapping -->  
<bean class="org.springframework.web.servlet.handler.BeanNameUrlHandlerMapping"/>  
   
<!-- HandlerAdapter -->  
<bean class="org.springframework.web.servlet.mvc.SimpleControllerHandlerAdapter"/> 

<!-- ViewResolver -->  
<bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">  
    <property name="viewClass" value="org.springframework.web.servlet.view.JstlView"/>  
    <property name="prefix" value="/WEB-INF/jsp/"/>  
    <property name="suffix" value=".jsp"/>  
</bean>  
```

BeanNameUrlHandlerMapping表示url为/hello，则去寻找配置中名字为"/hello"的bean。

```
<!-- 处理器 -->  
<bean name="/hello" class="cn.javass.chapter2.web.controller.HelloWorldController"/>  
```

让Spring Ioc管理相应的处理器。也可通过注解来实现。

##上下文Context
JavaEE规定，servlet容器在启动时，应该初始化一个ServletContext作为公共环境容器存放公共信息。

在Spring MVC中，web.xml除了定义初始的DispatchServlet外，还需要定义context-param和listener。

作为一个web项目启动，首先Tomcat容器会读取web.xml配置文件，创建ServletContext,并把context-param转化为键值对，交给它；然后容器创建listen对应的类对象，作为监听器；而在监听器必须实现ServletContextListener接口，在contextInitialized(ServletContextEvent event)方法中可以获取context-param来执行一些初始化的操作。具体的操作有初始化WebApplicationContext上下文环境，加载context-param指定配置文件到IOC容器中。WebApplicationContext就是整个工程的IOC容器，它会被存放在ServletContext中（以键值对的形式）。以上的都是在servlet被创建之前。

之后便是servlet的启动了，每个servlet都会有自己的applicationcontext，同样存储在ServletContext中，并且设置器父上下文是WebApplicationContext。

两个applicationcontext是什么关系呢？

由ContextLoaderListener创建的WebApplicationContext是整个Web应用程序需要的共享组件，比如DAO，数据库的ConnectionFactory，而每个Servlet的ApplicationContext则是拥有该Servlet相关的组件，如Controller，ViewResovler等。作用范围不同。因此，在ApplicationContext.xml文件中，应该排除掉controller。

```
<context:component-scan base-package="com.linkage.edumanage">
      <context:exclude-filter expression="org.springframework.stereotype.Controller"    type="annotation" /> 
 </context:component-scan>
```

## DispatchServlet

在web.xml配置，保证它是整个程序的入口。它默认使用WebApplicationContext作为上下文，默认的上下文配置文件是“/WEB-INF/[servlet名字]-servlet.xml”，也可通过指定contextConfigLocation来指定配置文件的位置和名字。

## 拦截器

对处理器进行预处理和后处理，常用于日志记录，权限检查和性能监控等通用的行为。本质是spring的AOP，面向切面的编程。

```
public interface HandlerInterceptor{
       boolean preHandle(...) throws Exception;
       boolean postHandle(...) throws Exception;
       boolean afterCompletion(...) throws Exception;
}
```

以上拦截器需要实现3个函数。，比较麻烦，spring还提供了拦截器适配器HandlerInterceptorAdapter，这是一种适配器模式的实现，允许我们实现自己的回调方法。

在DispatchServlet中，处理器拦截器的preHandle方法是需要在controller之前调用的
```
HandlerInterceptor[] interceptors = mappedHandler.getInterceptors();  
if (interceptors != null) {  
    for (int i = 0; i < interceptors.length; i++) {  
    HandlerInterceptor interceptor = interceptors[i];  
        if (!interceptor.preHandle(processedRequest, response, mappedHandler.getHandler())) {  
            //1.1、失败时触发afterCompletion的调用  
            triggerAfterCompletion(mappedHandler, interceptorIndex, processedRequest, response, null);  
            return;  
        }  
        interceptorIndex = i;//1.2、记录当前预处理成功的索引  
} 
```
而在controller执行完后，需要逆序执行postHandle
```
//3、处理器拦截器的后处理（逆序）  
if (interceptors != null) {  
for (int i = interceptors.length - 1; i >= 0; i--) {  
      HandlerInterceptor interceptor = interceptors[i];  
      interceptor.postHandle(processedRequest, response, mappedHandler.getHandler(), mv);  
}  
```
