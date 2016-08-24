##Spring Bean容器源码解析

核心容器类 AbstractBeanFactory

如何获取Bean || 既是获取也是创建

@Param name 待获取的bean的名字

@Param requiredType  待获取bean的类型

@Param args  创建bean需要的参数列表

doGetBean(final String name, final Class<T> requiredType, final Object[] args, boolean typeCheckOnly)

//以下代码是简化版的去掉了一些不重要的步骤
<code> 
       
        beanName = getRealName(name)
      
        Object sharedInstance = getSingleton(beanName) ; //获取已经创建的bean
       
        if(sharedInstance != null )
       {
          //判断这个bean是否是工厂bean，如果不是直接返回
          //如果是，那么判断是需要通过工厂bean创建实例还是需要工厂bean
          //FactoryBeanRegistrySupport.doGetObjectFromFactoryBean（） 通过工厂创bean
          bean = getObjectForBeanInstance(sharedInstance,name,beanName,null);

          //如果该bean在本容器内没有定义，并且有父容器，则将创建bean的工作交给父容器
          BeanFactory parentBeanFactory = getParentBeanFactory();
	  if (parentBeanFactory != null && !containsBeanDefinition(beanName)) {
	     return parentBeanFactory.getBean();
	  }

          //自身没有创建过，也没有父容器，那么我们就需要自己干了
          //首先获取依赖的类，并准备依赖
          RootBeanDefinition mbd = getMergedLocalBeanDefinition(beanName);
          String[] dependsOn = mbd.getDependsOn();
	  if (dependsOn != null) {
		for (String dependsOnBean : dependsOn) {
		getBean(dependsOnBean);
		registerDependentBean(dependsOnBean, beanName);
		}
	   }
        
         //依赖加载好了，就可以装载bean了 (单例，泛型，普通)
         //首先判断是不是单例
         //每个bean的创建都有before post 操作，还有上面的 getObjectForBeanInstance 检查，下面省略
         //DefaultSingletonBeanRegistry.getSingleton()创建单例
         if(mbd.isSingleton())
            getSingleton(String beanName, ObjectFactory<?> singletonFactory) 
         if(mbd.isPrototype())
            createBean(beanName, mbd, args);
         else
            scope.getBean(beanName,ObjectFactory);     

       }
</code>
		
从上面可以总结到下面几点:<p></p>
Bean容器是层级化的<p></p>

Bean类型分为 单例，模板，其他Scope<p></p>

Bean实例创建前确保依赖的类都已经实例化<p></p>

补充:
Scope对应着几种不同的生命周期，不用Scope创建出来的对象生命周期依赖于寄存的context