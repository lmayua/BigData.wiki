一.架构  
  ![Hive工作原理图](http://hadoop2.dajiangtai.com/content/301/1-1.png)  
  查询流程：
  UI(CLI,Client,WUI) -> HIVE Driver -> Get Metadata From RDBMS -> Parser & Compiler -> MapReduce -> Return Data
  
  SQL转化为MapReduce任务的，整个编译过程分为六个阶段：  
    Antlr定义SQL的语法规则，完成SQL词法，语法解析，将SQL转化为抽象语法树AST Tree  
    遍历AST Tree，抽象出查询的基本组成单元QueryBlock  
    遍历QueryBlock，翻译为执行操作树OperatorTree  
    逻辑层优化器进行OperatorTree变换，合并不必要的ReduceSinkOperator，减少shuffle数据量  
    遍历OperatorTree，翻译为hive job任务  
    物理层优化器进行hive job任务的变换，生成最终的执行计划

***

二.Hive & RDBMS  
  ![比较图](http://hadoop2.dajiangtai.com/content/301/1-5.png)  
  
  hive事务：  
    hive面向大数据，批处理，一般处理固定的批量数据，理论上对事务要求不高，无论事务机制多么高效，锁机制在高并发的情况下势必会影响性能；  
    后期hive引入事务机制，但是默认是不开启的，在用户需要时，通过hive.support.concurrency参数等设置（参考 [官网HiveTransactions-LockManager](https://cwiki.apache.org/confluence/display/Hive/Hive+Transactions#HiveTransactions-LockManager)）；

***
三.常用操作  
DDL && DCL  
1.Database  
    
    create database ${databaseName};                                                                      -- 创建database
    show databases;                                                                                       -- 查询database
    alter (database|schema) ${databaseName} set dbproperties (${propertyName}=${propertyValue}, ...);     -- 修改database
    alter (database|schema) ${databaseName} set owner [user|role] ${user_or_role};                        -- 修改database用户或角色
    drop (database|schema) [if exists] ${databaseName} [restrict|cascade];                                -- 删除database，cascade:先级联库下所有表，再删除库（慎用），未设置该参数，在未清理表的情况下，删除会报（database非空错误）

2.Table  
    
    use ${databaseName};
    
    show tables;
    
    desc formatted ${tableName};                            -- 获取表详细描述
    
    create [external] table ${tableName} (                  -- 创建内部[外部]表，external:表示外部表，不指定则内部表
      field1 int,                                           
      field2 string comment 'field2描述',                   
      field3 decimal(5,1),                                  
      ...                                                   
    ) comment '表描述信息'                                  
                                                            
    partitioned by (${partitionKey} string)                 -- 定义分区字段
                                                            
    row format delimited                                    
                                                            
    fields terminated by ','                                -- 定义字段分割符，默认值为ascii码/001
                                                            
    lines terminated by '\n'                                -- 定义行分隔符，默认为'\n'
                                                            
    collection items terminated by ','                      -- 定义集合中元素之间的分隔符
                                                            
    map keys terminated by ':'                              -- 指定数据中map类型的key与value之间的分隔符
                                                            
    stored as textfile	                                    -- 定义存储文件格式(textfile, sequencefile, parquet, rcfile, orcfile)
                                                            
    location 'hdfs://${tablePath}';                         -- 定义表文件路径
                                                            
                                                            
    ROW FORMAT SERDE                                        -- Serializer/Deserializer 序列化/反序列化，默认'org.apache.hadoop.hive.serde2.lazy.LazySimpleSerDe'
                                                            -- 参考：https://blog.csdn.net/mike_h/article/details/50161555
    'org.apache.hadoop.hive.serde2.RegexSerDe'              -- RegEx
    'org.apache.hive.hcatalog.data.JsonSerDe'               -- Json
    'org.apache.hadoop.hive.serde2.OpenCSVSerde'            -- CSV/TSV
                                                            
    STORED AS INPUTFORMAT                                   -- 非常规结构化的存储格式，读操作，将结构化的数据转化成Row，textfile默认处理类'org.apache.hadoop.mapred.TextInputFormat'
    'org.apache.hadoop.mapred.TextInputFormat'              
    OUTPUTFORMAT                                            -- 非常规结构化的存储格式，写操作，将数据转换成结构化的数据，textfile默认处理类'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
    'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
    
    load data [local] inpath ${filePath} [overwrite] into table ${tableName} [partition (${partitionKey1}=${partitionValue2}, ...)]  -- load方式
    insert into|overwrite table ${tableName} [partition (${partitionKey1}=${partitionValue2}, ...)] select ... from ...              -- insert方式
    create table ${tableName} as ${select_segment}                                                                                   -- copy方式
    
    truncate table ${tableName};                            -- 删除数据
    drop table [if exists] ${tableName};                    -- 删除表
    
    alter table ${tableName} rename to ${newTableName};
    alter table ${tableName} set tblpeoperties (${propertyName}=${propertyValue}, ...);       -- 添加、修改表的属性
    
    alter table ${tableName} add columns (${fieldName} ${fieldType},...);
    alter table ${tableName} replace columns (${fieldName} ${fieldType} [${comment}], ...);
    alter table ${tableName} change ${oldFieldName} ${newFieldName} ${fieldType}              -- 修改字段名
                             [comment ${comment}]                                             -- 可选，修改comment
                             [first|after ${otherFieldName}];                                 -- 可选，修改在某个其他字段之前|之后
    						 
    alter table ${tableName} set serde ${serdeClassName}                                      -- 修改SerDe处理类
                             [whit serdeproperties (${propertyName}=${propertyValue}, ...)]   -- 可选，初始化属性
    
    alter table ${tableName} set fileformat ${fileFormat};                                    -- 修改存储文件格式
    
    alter table ${tableName} clustered by (${fieldName}, ...)                                 -- 修改表组织
                             [sorted by (${fieldName}, ...)] into ${bucketsNums} buckets;
    						 
    show partitions ${tableName}                                                              -- 查看分区
    
    alter table ${tableName} 
    add [if not exists] partition(${partitionField}=${partitionFieldValue}, ...)              -- 添加分区
    [location '${location1}'] ...                                                              
    
    alter table ${tableName} drop partition(${partitionField}=${partitionFieldValue})         -- 删除分区
    
    
3.view  
    
    create view [if not exists] ${viewName}                                                   -- 创建视图
    [(${fieldName} [comment ${comment}], ...)]                                                -- 可选，指定视图字段名和描述，如果不指定这以语句查询的字段作为视图字段
    [comment ${viewComment}]  
    [tblproperties (${propertyName}=${propertyValue}, ...)]                                   -- 定义属性
    as select ...
    
    drop view [if exists] ${viewName}                                                         -- 删除视图
    
    alter view ${viewName} set tblproperties (${propertyName}=${propertyValue}, ...)          -- 修改视图
    
    
4.index  
    
    show(index|indexes) on table ${tableName} [(from|in) ${db_name}];                         -- 查看索引
    
    create index ${indexName} on table ${tableName} (${fieldName},...)                        -- 创建索引
    as ${indexTypeClass} [with deferred rebuild]
    [idxproperties(${propertyName}=${propertyValue},...)]
    [intable ${indexTableName}]
    [
        [row format ...] stored as ...
        |stored by ...
    ]
    [location ${hdfsPath}]
    [tblproperties(...)]
    [comment ${comment}]
    
    drop index [if exists] ${indexName} on ${tableName}                                       -- 删除索引
    
    alter index ${indexName} on ${tableName} [partition ${partSpec}] rebuild                  -- 修改索引