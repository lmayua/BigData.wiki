    curl -XGET 'http://localhost:9200/_count?pretty' -d '
    {
    	"query": {
    		"match_all": {}
    	}
    }
    
    status 200 OK
    {
        "count": 8761859,
        "_shards": {
            "total": 213,
            "successful": 213,
            "failed": 0
        }
    }
    
    
    GET /${index}/${type}/${document}                                           --搜索文档
    GET /${index}/${type}/${document}?_source=${field1},${field2},...           --指定字段检索
    GET /${index}/${type}/${document}?_source                                   --只要字段不要元数据
    GET /${index}/${type}/_search                                               --简单搜索
    GET /${index}/${type}/_search?q=${key}:${value}                             --条件搜索
                                                                                
    GET /${index}/${type}/_search                                               --DSL搜索
    {
    	"query":{
    		"match":{
    			"${conditionKey}":"${conditionValue}"
    		}
    	}
    }
    
    GET /${index}/${type}/_search                                       		--DSL搜索
    {
    	"query":{
    		"filtered":{
    			"filter":{                                                      --filter:range,执行顺序1
    				"range":{
    					"${conditionKey}":{"gt|lt|eq":"${conditionValue}"} 
    				}
    			},
    			"query":{                                                       --query:match,执行顺序2
    				"match":{
    					"${conditionKey}":"${conditionValue}"
    				}
    			}
    		}
    		
    	}
    }
    
    GET /${index}/${type}/_search                                              --全文搜索
    {
    	"query":{
    		"match":{
    			"about":"${search comments}"
    		}
    	}
    }
    
    GET /${index}/${type}/_search                                             --短语搜索
    {
    	"query":{
    		"match_phrase":{
    			"about":"${search comments}"
    		}
    	}
    }
    
    GET /${index}/${type}/_search                                             --聚合搜索
    {
    	"aggs":{
    		"all_${aggregation_field}":{                                      --all_
    			"terms":{"field":"${aggregation_field}"}
    		}
    	}
    }
    
    GET /${index}/${type}/_search
    {
    	"aggs":{
    		"all_interests":{
    			"terms":{"field" : "interests" },
    			"aggs" : {
    				"avg_age" : {
    					"avg" : { "field" : "age" }
    				}
    			}
    		}
    	}
    }
    
    curl -i -XHEAD http://${ip_port}/${index}/${type}/${id}                  --检查文档是否存在，只会返回HTTP头（200:存在;404:不存在）
    
    GET /_mget                                                               --检索多个文档
    {
    	"docs":[
    		{
    			"_index":"${index1}",
    			"_type":"${type1}",
    			"_id":${id1}
    		},
    		{
    			"_index":"${index2}",
    			"_type":"${type2}",
    			"_id":${id2}
    			"_source":"${field}"                                         --指定字段
    		}
    		...
    	]
    }
    
    GET /${index}/${type}/_mget                                              --检索有相同的index和type的多个文档
    {
    	"ids":["${id1}", "${id2}",...]
    }
    
    _all?q=+${field1}:(${value1} ${value2}) +${field2}:>${value1} ...        --多条件检索（q=后需要url编码否则会报错）;"()":包含;
    
    
    GET /_search                                                             --字段排序，sort
    {
    	"query":{
    		"filtered":{
    			"filter":{"term":{"${field}":"${value}"}}
    		}
    	},
    	"sort":[
    		{"${sortField}":{"order":"desc"}},
    		{ "_score": { "order": "desc" }}                                 --_score内置排序字段，默认倒序排序
    	]
    }
    
    GET /index/type/id/_explain                                              --判断文档是否匹配
    {
    	...
    }
    
    ===============================================================================================
    PUT /${index}                                                            --创建索引
    {}
    
    PUT /${index}/${type}/${id}                                              --插入&更新（如果更新时_version会自动+1）
    {
    	"${field}": "${value}",
    	...
    }
    
    POST /${index}/${type}/                                                  --POST方式ID缺省，自增ID
    {
    	"${field}": "${value}",
    	...
    }
    PUT /${index}/${type}/${id}/_create                                      --如果已存在，返回409 Conflict响应状态码
    
    PUT /${index}/${type}/${id}?version=1                                    --只有在version为1的时候更新才有效
    
    POST /${index}/${type}/${id}/_update                                     --局部更新，存在的字段会覆盖，不存在的字段会更新，_version自动+1
    {
    	"doc":{
    		"${field1}":"${value}",
    		"${field2}":"${value}"
    	}
    }
    POST /${index}/${type}/${id}/_update                                     --脚本方式更新
    {
    	"script":"${script_comments}",                                       
    	"params":{
    		"${selfField}":"${value}"
    	}
    }
    		例如:
    		POST /website/blog/1/_update
    		{
    			"script":"ctx._source.tags+=new_tag",
    			"params":{
    				"new_tag" : "search"
    			}
    		}
    ===============================================================================================
    POST /_bulk
    { action: { metadata }}\n
    { request body }\n
    { action: { metadata }}\n
    { request body }\n
    ...
    例如：
    POST /_bulk                                                              --批处理
    {"create":{"_index":"${index}","_type":"${type}","_id":"${id}"}}         --不存在时创建，否则失败
    {"${field1}":"${value}"}
    {"${field2}":"${value}"}
    ...
    {"index":{"_index":"${index}","_type":"${type}"}}                        --创建或者更新
    {"${field1}":"${value}"}
    {"${field2}":"${value}"}
    ...
    {"update":{"_index":"${index}","_type":"${type}","_id":"${id}","_retry_on_conflict":3}}  --更新
    {"doc":{"${field1}":"${value}","${field2}":"${value}",...}}
    
    {"delete":{"_index":"${index}","_type":"${type}","_id":"${id}"}}         --删除
    
    分页：默认size=10
    GET /_search?size=5                                                      --第一页
    GET /_search?size=5&from=5                                               --第二页
    GET /_search?size=5&from=10                                              --第三页
    GET /_search
    {
    	"from": 10,
    	"size": 5
    }
    
    DELETE /${index}                                                         --删除索引
    DELETE /${index1},${index2}...                                           --删除多个索引
    DELETE /${prefix_index}*                                                 --删除索引（通配符）
    DELETE /_all                                                             --删除多有索引
    ===============================================================================================
    系统：
    GET /_cluster/health                                                     --查看系统健康状态