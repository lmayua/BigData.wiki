* [Flink架构、原理](https://www.cnblogs.com/fanzhidongyzby/p/6297723.html)
* [Flink官方文档](https://ci.apache.org/projects/flink/flink-docs-release-1.7/)
****
**exactly-once** ->    
&nbsp;&nbsp; Two phase commit ->    
&nbsp;&nbsp; Phase 1: Pre-commit    
&emsp;&emsp; Flink的JobManager向source注入checkpoint barrier以开启这次snapshot.    
&emsp;&emsp; barrier从source流向sink.    
&emsp;&emsp; 每个进行snapshot的算子成功snapshot后,都会向JobManager发送ACK.    
&emsp;&emsp; 当sink完成snapshot后, 向JobManager发送ACK的同时向kafka进行pre-commit.    
&nbsp;&nbsp;	Phase 2:Commit    
&emsp;&emsp; 当JobManager接收到所有算子的ACK后,就会通知所有的算子这次checkpoint已经完成.    
&emsp;&emsp; Sink接收到这个通知后, 就向kafka进行commit,正式把数据写入到kafka    	
&nbsp;&nbsp;	不同阶段fail over的recovery举措:    
&nbsp;&nbsp;	(1)在pre-commit前fail over, 系统恢复到最近的checkponit    
&nbsp;&nbsp;	(2)在pre-commit后,commit前fail over,系统恢复到刚完成pre-commit时的状态    


***
[Flink源码解读](https://www.cnblogs.com/bethunebtj/p/9168274.html)