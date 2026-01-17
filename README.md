# Cornerstone 基础设施 (DevOps) 仓库

## 项目简介

本项目是 **Cornerstone 社交平台** 的配套基础设施仓库。采用 **IaC (基础设施即代码)** 的理念，通过 Docker Compose 实现了全套中间件的一键化部署与配置管理。



## 目录结构

```
├─canal                    # MySQL 增量数据同步
│      docker-compose.yml
│      instance.properties
├─elk                      # 日志采集与全文检索堆栈
│  │  docker-compose.yml
│  │  synonyms.txt         # 搜索同义词配置
│  ├─elasticsearch
│  │      Dockerfile       # 集成 IK 分词器的自定义镜像
│  └─logstash
│      └─pipeline
│              logstash.conf # 日志清洗与路由规则
├─kafka                    # 分布式消息总线
│      docker-compose.yml
│      kafka_server_jaas.conf # SASL 安全认证配置
├─minio                    # 分布式对象存储
│      docker-compose.yml
├─mongo                    # IM 聊天记录存储
│      docker-compose.yml
├─mysql                    # 核心业务关系型数据库
│      docker-compose.yml
└─redis                    # 高性能缓存与 WS 消息总线
        docker-compose.yml
```



## 核心数据链路

1. **增量同步链**：`MySQL` (Binlog) -> `Canal` -> `Kafka` -> `Logstash` -> `Elasticsearch`。
   - 通过此链路，业务数据库的变更能实时同步到搜索引擎，实现帖子的全文检索。
2. **IM 消息流**：`Go Backend` -> `Redis` (Pub/Sub) -> `WebSocket` -> `Client`。
   - 同时，消息异步持久化至 `MongoDB` 保证聊天记录的查询效率。
3. **媒体处理链**：`Client` -> `MinIO`。
   - 支持图片、视频等多媒体内容的分布式存储。



## 技术亮点

- **搜索优化**：Elasticsearch 集成了 `IK` 中文分词插件，并自定义了 `synonyms.txt` 同义词词库，大幅提升了社交内容的搜索相关性。
- **安全加固**：
  - Kafka 启用了 `SASL_PLAINTEXT` 认证，确保消息总线访问受控。
  - Logstash 实现了 `log_token` 准入过滤，防止索引被非法灌入数据。
- **资源管控**：针对单机部署环境，通过 `wiredTigerCacheSizeGB` 和 `ES_JAVA_OPTS` 对数据库内存进行了精细化限制。
- **完全脱敏**：所有配置文件均通过环境变量 `${VAR}` 引用密码，符合生产环境的安全提交标准。



## 快速开始

1. 根据各目录下的 `docker-compose.yml` 准备 `.env` 文件。

2. 在对应的组件目录下执行：

   Bash

   ```
   docker-compose up -d
   ```

