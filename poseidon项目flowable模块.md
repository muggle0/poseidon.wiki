[flowable官方文档](https://tkjohn.github.io/flowable-userguide/#chapterApi "flowable") 里面介绍很全面 

其中包括：
1.bpmn2.0的结构；
2.flowable的使用；
3.flowable在spring中的使用；
4.flowable在springboot中的使用

如果你想使用flowable ,那么这是最好的参考资料。

  flowable 对springboot的集成很高，只要引入它的starter就行，所有配置都是自动化的，（制作springboot的starter教程）数据源，事物这些都不用你配置，如果你引入其rest-api模块，连controller层都不用你写，就是这么贴心。

我们知道流程总是伴随着业务逻辑的，flowable只对流程进行管控，对业务逻辑不去管，由程序员自己去实现每一个流程该做哪些事情，做到了很好的解耦和职责的分离，那么flowable是怎么做到的呢？答案是通过bpmn文件和监听器。bpmn（或.bpmn20.xml）文件定义了工作流的步骤，flowable去加载这个bpmn然后解析出对应的步骤，在bpmn中我们可以指定每个步骤对应的监听器，当流程触发的时候