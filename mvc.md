##首先我先解释下什么是Model以及MVC的核心##

why we need model ?  
<span> 没有model我们就需要每次print很多内容而不是仅仅做占位符替换</span>
什么是model ？(view和controller就不解释了，大家都懂)

这里我用一个最简单的模型解释
$if($nameExist == 1)
<span>$people.name</span>

模板引擎实现的功能分为两部分
>1.parse 模板

>2.渲染模板

模板渲染
>1.管理动态上下文 ，数据源

>2.执行逻辑元素 (条件判断,改变界面元素)

>3.实现数据访问

当然这里仅仅model核心功能的介绍，一般来说Model还有以下特性

>Template inheritance and inclusion

>Custom tags

>Automatic escaping

>Arguments to filters

>Complex conditional logic like else and elif

>Loops with more than one loop variable

>Whitespace control

<em> 如果想了解如何实现的同学可以参加python的 500 line or less  </em>


MVC的主要工作是什么 ?

<span>我个人建议去用用Python的flask MVC框架就懂了</span>

<span>mvc框架主要做了两件事情: 请求的分发，过滤</span>





