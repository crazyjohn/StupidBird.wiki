# stupidbird

![](http://i.imgur.com/T6rMWW8.jpg)

stupid是一个基于java语言的框架，设计用来开发高性能的游戏服务器但是不限于游戏服务器。

1. 架构简述
----------
设计初衷出发于游戏服务器引擎，所以我从游戏服务器的角度来描述。游戏服务器的承载最后都会摊派到服务器的几个资源：CPU，内存，硬盘等。这其中CPU负责运算，内存用来存储游戏热数据，经常会用到一些时空权衡的思想，硬盘用来最终落地数据，或者叫做数据固化，考量的主要是容量和iops以及带宽。

那么设计良好的引擎模型一定是有以下特点：

1. 可以最大限度（或者最优或者最合适）的利用其这些资源，也就是首先要做到可以合理的scale up纵向扩展。
2. 接口足够少，设计足够简单。方便程序员学习和快速上手。
3. 设计足够灵活。方便功能切入和扩展。
4. 代码如湿。

下面来个stupidbird的内部组件鸟瞰：

![](http://i.imgur.com/qGbrrB0.png)

这基本是所有的切入组件，了解这些你就已经get到了引擎的一切：

1. Node。代表一个服务节点，目前有两个实现：ServerNode和Commander。接口也足够简单和少。
	1. config。来为节点加载配置。当然不调用的话节点会使用默认的配置。
	2. setDispatcher。用来设置节点的分发器，用来分发节点收到的消息。
	3. executor。用来获取节点的执行器。
	4. registerShutdownHook。用来注册停机钩子。
	5. setIoHandler。用来设置io处理器，也是业务的切入入口。

2. NodeDispatcher。是分发器，设计用来分发消息。

3. NodeExecutor。是执行器，用来处理网络消息或者系统内部事件。

4. ObjectKeyGenerator。是key生成器，执行器用此来生成绑定对象的key。

5. NodeIoHandler。是io处理器，也是业务的入口，这里用来创建和业务对象绑定的网络会话。

6. NodeBindableSession。这就是绑定业务对象的网络会话。


然而在其中，你只需要切入实现两个部分：`NodeIoHandler`和`NodeBindableSession`。

	public class CommanderServerApp {
	
		public static void main(String[] args) throws Exception {
			Commander commander = new Commander();
			commander.setIoHandler(new ServerExampleIoHandler(commander));
			commander.startup();
		}
	
	}

上面这几行码你就可以启动一个Commander服务器，并且使用telnet与之交互。然后再在上头说到的两个部分注入你的业务。


0.2. 整体层次
----------
1. 消息层 : protobuf packet
2. 网络层 : mina
3. 序列化层 : protobuf
4. 业务层 : guice + Fronter + module
5. 执行层 : actor
6. 缓存层 : local + redis + memcached strategy
7. 数据层 : strategy - mongo + morphia

1. 线程结构
----------
多线程驱动，graceful stop。actor communication。

2. 并发安全
----------
thread bind object and use actor communicate way

3. 缓存层
----------

使用策略多种策略，可配置，灵活切换。

1. Local LRU。
2. redis。
3. memcached。

4. 数据层
----------

支持实体sql化;停机超时dump文件;考虑集群方案cluster。


1. orm
2. cassandra
3. redis
4. mysql
5. mongodb

5. java8的使用
----------
目前只使用了lambda表达式的部分，后续可能会尝试stream处理，但是首先要保证性能。


0.1. dependency injection
----------
引擎开发到2016.1.6这天，我准备在其中加入di的东西。其实之前在生产中用过类似的东西，用的是spring来托管，但是进入上线后期发现spring在di这里的效率堪忧，所以去掉了大部分依赖，说以可以说之前对di是一次不愉快的使用（其实很大程度源于时间问题以及对spring di的不了解）。

这次我准备使用guice作为di驱动。原因是看了一个项目使用这个还挺简单方便的，而且据说它的效率是spring的100倍。而且主要这里的思路是源于业务层的架构：

1. 业务层有Module模块的概念，用来管理玩家指定模块的数据。
2. 模块之前的交互通过对对指定模块抽象出交互接口。

		/**
		 * 玩家物品模块;
		 * 
		 * @author crazyjohn
		 *
		 */
		public class HumanItemModule extends BaseHumanModule implements ItemModule {
			protected List<HumanItemEntity> items = new ArrayList<HumanItemEntity>();
			@Inject
			protected EquipModule itemModule;
			private Logger logger = LoggerFactory.getLogger("Action");
		
			@Inject
			public HumanItemModule(Human human) {
				super(human);
			}
		
			@Override
			public void onLogin(HumanEntity entity) {
				items = entity.getItems();
			}
如上，物品模块和装备模块交互的时候，通过注入`EquipFronter`接口来实现。

		public interface EquipFronter {
			public void addEquip(HumanEquipEntity equipEntity);
		}
3. 通过guice来进行方便的di注入管理。
4. 以上就是整体的思路，或许后面发现有问题（效率？），还会再次去掉。
5. 目前不爽的地方就是guice尼玛还需要引入javax.inject和aopalliance这两个包，让整体体积又变大了。


888. 版本状况
----------


【version1】

1. 模板层。使用wow机制。（done）
2. 缓存层：本地缓存 + memcached + redis + ssdb的方案接入。（done）
3. 对象间通信，如何更好的封装actor，使用和理解起来都更容易？（done）

【version1.1】

1. 慢查询日志
2. 更快更容易的启动。
3. 更少的接口，facade化，更容易学习。
4. 模板层类自动生成。


【version1.2】

1. cassandra需要实体层自动生成的功能，或者寻找类似mongo-morphia这样的框架。
2. db的集群采用自己开发的router层或者使用mongos类似的方案。
3. 设计cluster集群方案或可以参考gossip协议实现。
4. 资源监控以及异常报警处理
5. 脚本机制（java或者js类脚本）
6. 消息拦截机制
