# 文档索引

本目录收集项目使用、环境配置和协作相关文档。首次使用建议先读根目录 [README](../README.md)，再按需要进入具体主题。

## 快速入口

| 文档 | 用途 |
| --- | --- |
| [项目 README](../README.md) | 项目介绍、安装、快速开始、功能概览和测试命令 |
| [GORM 包文档](../gorm/README.md) | 数据库连接、分页、排序、条件、事务、锁、hint 和批量插入 |
| [Migration 包文档](../migration/README.md) | 数据库迁移记录、迁移执行和回滚入口 |
| [Go 私有模块配置](README_GO_PRIVATE.md) | 私有 Go module、`GOPRIVATE`、Git 凭据和 Docker 构建相关说明 |
| [Git Submodule](README_SUBMODULE.md) | 子模块添加、删除、更新和 `go mod tidy` 说明 |
| [编码规范](../README_CODING_STANDARDS.md) | Go 编码规范参考 |
| [Git 协作流程](../README_GITFLOW.md) | 分支、发布环境和 commit message 约定 |
| [许可证](../LICENSE) | Apache License 2.0 许可证文本 |

## 阅读建议

- 只想使用工具包：阅读 [项目 README](../README.md)、[GORM 包文档](../gorm/README.md) 和 [Migration 包文档](../migration/README.md)。
- 需要维护仓库：补充阅读 [编码规范](../README_CODING_STANDARDS.md) 和 [Git 协作流程](../README_GITFLOW.md)。
- 需要处理私有仓库依赖或子模块：阅读 [Go 私有模块配置](README_GO_PRIVATE.md) 和 [Git Submodule](README_SUBMODULE.md)。

## 发布前检查

如果要发布到公开 GitHub 仓库，请先检查所有文档中的私有域名、账号、Token、密码、内网地址和公司专属流程是否需要脱敏或移除。
