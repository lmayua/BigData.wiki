### 基本概念
**Nimbus**: 主控节点，负责资源分配、任务调度、集群监控等。    

**Supervisor**: 负责接受nimbus分配的任务,启动和停止属于自己管理的worker进程｡  
  
**Worker**: 运行具体处理组件逻辑的进程｡    

**Executor**: 由worker进程创建的线程。Executor创建task线程，默认一个executor创建一个task，可通过setNumTask()函数指定每个executor的task数量。executor将实例化后的spout/bolt传递给task。    

**Task**: worker中每一个spout/bolt的线程称为一个task｡同一个spout/bolt的task可能会共享一个物理线程,该线程称为executor｡    


**Spout**: 
Storm中的消息源,用于为Topology生产消息(数据),一般是从外部数据源不间断地读取数据并发送给Topology消息(tuple元组)。    

**Bolt**:
Storm中的消息处理者,用于为Topology进行消息的处理,Bolt可以执行过滤, 聚合, 查询数据库等操作,而且可以一级一级的进行处理。    

### 并行度
所谓并行度可以理解为：    
一个Topology指定多少个Worker进程并行运行；    
一个Worker进程指定多少个Executor线程并行运行；    
一个Executor线程指定多少个Task并行运行。    

**Worker**:
Storm集群中的一台机器会为一个或者多个Topolopy运行一个或者多个工作进程。每个工作进程执行Topology的一个子集，一个工作进程属于一个特定的Topology。（不设置默认为1）    

    Config conf = new Config();
    conf.setNumWorkers(4);// 设置Work并行数为4
**Executor**:    
Executor是由一个工作进程启动的线程，在一个工作进程中可以有一个或者多个Executor。（不设置默认为1）    

**Task**:    
Task是真正处理数据的实体，每一个Spout或则Bolt都在集群中运行一个多则多个任务，在每个Topology中每个组件的任务数都是不变的，但是每个组件的Executor数是可以修改的。即线程数<任务数。默认情况下任务数和线程数设置为相等    

    TopologyBuilder topoBuilder = new TopologyBuilder();// 创建TopologyBuilder
    topoBuilder.setSpout("demoSpout", new DemoSpout()).setNumTasks(4);// 设置Spout，Task并行数为4
    topoBuilder.setBolt("demoBolt1", new DemoBolt()).setNumTasks(4).shuffleGrouping("demoSpout");// 设置Bolt1
    topoBuilder.setBolt("demoBolt2", new DemoBolt(), 1).shuffleGrouping("demoBolt1");// 设置Bolt2



    
