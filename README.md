# SpringBoot Standardizer

[![License: MIT-0](https://img.shields.io/badge/License-MIT--0-blue.svg)](https://opensource.org/licenses/MIT-0)
[![Version](https://img.shields.io/badge/version-1.0.0-green.svg)](https://clawhub.ai/skills/springboot-standardizer)

Java SpringBoot + MyBatis 项目标准化重构工具。用于分析非标准项目结构，生成标准化目录结构，提供重构迁移方案。

## 功能概述

将非标准的 SpringBoot + MyBatis 项目重构为业界标准结构，支持：
- 标准三层架构（Controller → Service → DAO）
- 自动识别 Entity/DTO/VO 分层
- 生成 MyBatis/Redis/Kafka 等标准配置模板

## 标准项目结构

```
src/main/java/com/{company}/{project}/
├── controller/          # REST API 控制器
│   └── UserController.java
├── service/             # 业务层接口
│   ├── UserService.java
│   └── impl/            # 业务层实现
│       └── UserServiceImpl.java
├── dao/                 # 数据访问层（Mapper 接口）
│   └── UserMapper.java
├── entity/              # 数据库实体类
│   └── User.java
├── dto/                 # 数据传输对象（API 入参）
│   ├── UserCreateDTO.java
│   └── UserUpdateDTO.java
├── vo/                  # 视图对象（API 出参）
│   └── UserVO.java
├── config/              # 配置类
│   ├── MybatisConfig.java
│   ├── RedisConfig.java
│   └── KafkaConfig.java
└── util/                # 工具类
    └── JsonUtil.java

src/main/resources/
├── mapper/              # MyBatis XML 映射文件
│   └── UserMapper.xml
├── application.yml      # 主配置文件
├── application-dev.yml  # 开发环境配置
└── application-prod.yml # 生产环境配置
```

## 安装

### 作为 OpenClaw/Clawdbot Skill 使用

```bash
clawdhub install springboot-standardizer
```

### 独立使用

1. 克隆仓库
```bash
git clone https://github.com/davieyang/springboot-standardizer.git
cd springboot-standardizer
```

2. 确保已安装 Python 3

## 使用方法

### 1. 项目扫描分析

分析现有项目，识别结构问题：

```bash
python scripts/analyze_project.py <项目路径>
```

输出报告包括：
- 当前目录结构
- 识别出的问题（如类放错位置、命名不规范）
- 建议的迁移方案

### 2. 生成标准结构

生成标准目录结构和配置文件：

```bash
python scripts/generate_structure.py <输出路径> --package com.company.project
```

### 3. 参考配置模板

查看 `references/` 目录下的标准配置模板：
- `mybatis-config.md` — MyBatis 配置指南
- `redis-config.md` — Redis 配置模板
- `kafka-config.md` — Kafka 配置模板
- `naming-conventions.md` — 命名规范

## 命名规范

### 包命名
- 根包：`com.{公司}.{项目}`
- 子包按层划分：controller, service, dao, entity, dto, vo, config, util

### 类命名
| 类型 | 命名规则 |
|------|----------|
| Controller | `XxxController` |
| Service 接口 | `XxxService` |
| Service 实现 | `XxxServiceImpl` |
| Mapper | `XxxMapper` |
| Entity | `Xxx`（对应表名，驼峰命名） |
| DTO | `XxxDTO` / `XxxCreateDTO` / `XxxUpdateDTO` |
| VO | `XxxVO` |
| Config | `XxxConfig` |

### 方法命名
- **Controller**: HTTP 方法对应（getXxx, createXxx, updateXxx, deleteXxx）
- **Service**: 业务语义（findXxx, saveXxx, updateXxx, deleteXxx）
- **Mapper**: 数据库操作（selectXxx, insertXxx, updateXxx, deleteXxx）

## 使用场景

1. **分析现有项目**: 运行分析脚本扫描项目，查看分析报告，根据建议手动或自动重构
2. **创建新项目**: 复制标准项目骨架作为起点，修改包名和配置，开始开发
3. **生成配置模板**: 根据需要读取配置模板，应用到项目中

## 注意事项

- 该工具包含 Python 脚本，运行前请确保已安装 Python 3 环境
- 建议先在测试环境或项目副本上运行，避免对原始项目造成影响
- 生成的配置文件包含占位符变量，使用前需要仔细审查和配置

## 许可证

[MIT-0](LICENSE) - 可自由使用、修改和分发，无需署名。

## 作者

**davieyang** - [GitHub](https://github.com/davieyang)

## 相关链接

- [ClawHub 上的 Skill 页面](https://clawhub.ai/skills/springboot-standardizer)
