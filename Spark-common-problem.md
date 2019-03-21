### 3.数据本地化级别    
3.1.概念：task在执行前都会获取数据的分区信息进行分配，总是会优先将其分配到它要计算的数据所在节点，尽可能的减少网络传输    

3.2.过程：    
一般会默认3s,重试5次的去分配，一旦超时失败，将会选择一个比上一个本地级别差的级别再一次分配，如果发生了数据传输，那么task首先通过blockmanager获取数据，如果本地没有数据，则通过getRemote方法从数据所在节点的blockmanager获取数据并返回至task所在节点    

3.3.级别    
PROCESS_LOCAL：进程本地化，性能最好。指代码和数据在同一个进程中，也就是同一个executor中；计算数据的task由executor执行，此时数据在executor的blockmanager里    
NODE_LOCAL：节点本地化。代码和数据在同一个节点中，数据存储为节点的hdfs block数据块，task在节点的某个executror执行；或者数据和task在同一个节点不同的executor中，数据需要跨进程传输    

NO_PREF：数据从哪里获取都一样，比如从数据库中获取数据，对于task而言没有区别    

RACK_LOCAL：数据和task在一个机架的两个节点上，数据需要通过网络在节点之间进行传输    

ANY：数据和task可能在集群中的任何地方，而且不在一个机架中，性能最差    

3.4.调节：spark.locality.wait参数默认是3s,默认情况下，以下几个参数都是以spark.locality.wait为默认值，    

    spark.locality.wait.process
    spark.locality.wait.node
    spark.locality.wait.rack

案例:spark streaming计算准实时衍生指标的数据倾斜问题    
过程:读取数据库衍生指标计算公式等配置信息，读取hbase基础指标值，分配任务计算    
问题:spark任务是根据指标计算公式配置信息分配任务，但是HBase基础指标存在数据倾斜（例如:品牌指标数据多，大区指标数据少），导致数据多的节点执行特别慢，影响整个任务执行效率；首先采用repartition方式将数据重分区，但是发现数据并没有重分区；    
解决:最终发现，spark为了避免网络传输会优先分配任务在数据所在节点执行，数据本地化级别默认为NODE_LOCAL，通过修改参数spark.locality.wait为100ms（RACK_LOCAL），避免本地分配任务；    