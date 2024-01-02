## 健康探测

````
curl -X GET "localhost:9200/_cat/health?v&pretty"
````


## 查询索引

````
curl -X GET "localhost:9200/_cat/indices?v&pretty"

````

## 创建索引
````
curl -X PUT "localhost:9200/customer?pretty&pretty"
curl -X PUT "localhost:9200/sit3_fund_db_analysis?pretty"
````

## 插入一条数据
````
curl -X POST "localhost:9200/customer/_doc/1?pretty" -H 'Content-Type: application/json' -d'
{
  "firstname": "Jennifer",
  "lastname": "Walters"
}
'
````


````
curl -X PUT "localhost:9200/twitter/_doc/1?pretty" -H 'Content-Type: application/json' -d'{    "user" : "kimchy",    "post_date" : "2009-11-15T14:12:12",    "message" : "trying out Elasticsearch"}'
````


插入带timestamp的记录

````
curl -X PUT "localhost:9200/fund_db_analysis/_doc/3?pretty" -H 'Content-Type: application/json' -d'{    "user" : "cooperren",    "post_date" : "2023-04-13T14:12:12",    "message" : "trying out Elasticsearch and kibana", "@timestamp":"2023-04-14T21:00:00"}'
````


## 删除索引
````
curl -X DELETE "localhost:9200/sit3_fund_db_analysis?pretty"
````



## 设置索引mapping


````
curl -X PUT "localhost:9200/sit3_fund_db_analysis/_mapping?pretty" -H 'Content-Type: application/json' -d '{"properties": {      "@timestamp": {        "type": "date"    },      "@version": {        "type": "long"      }     }    }'

````



````
curl -X PUT "localhost:9200/asset_price/_mapping?pretty" -H 'Content-Type: application/json' -d '{"properties": {      "asset_id": {        "type": "keyword"    },      "as_of_date": {        "type": "date"      },      "price": {        "type": "float"      },     "one_day_perf": {        "type": "double"      },      "created_by": {        "type": "keyword"      },      "created_date": {        "type": "date"      },      "lastupdated_by": {        "type": "keyword"      },      "lastupdated_date": {        "type": "date"      }     }    }'

````



## 查询索引mapping
````
curl -X GET "localhost:9200/sit3_fund_db_analysis/_mapping?pretty"
````

## 其他
1. 文件数和线程数不够
vim /etc/security/limits.conf
* soft nofile 65536
* hard nofile 131072
* soft nproc 2048
* hard nproc 4096

2. vm map count不够
vi /etc/sysctl.conf
vm.max_map_count=655360