# go-gorm-kit

`go-gorm-kit` 是一个面向 Go 项目的 GORM 辅助工具包，封装数据库连接、分页、条件、排序、事务、锁、索引 hint、批量插入和数据库迁移记录等常用能力。

项目基于 `gorm.io/gorm`，适合在业务项目的数据访问层复用，减少重复样板代码，同时保留 GORM 原生 API 的可组合性。

## 功能特性

- 数据库连接初始化：统一 GORM 配置、日志配置和连接池参数。
- 分页查询：将页码和页大小转换为 `Limit` / `Offset`。
- 条件与排序：提供 where/order helper，并对字段名做基础安全校验。
- 事务辅助：支持 GORM 原生事务回调和显式事务控制。
- 批量插入：按数据库占位符上限分批插入，支持忽略重复和冲突处理。
- 锁与索引 hint：封装 `FOR UPDATE`、`NOWAIT`、`USE INDEX`、`FORCE INDEX` 等常见用法。
- 模型辅助：提供通用模型字段、软删除、时间字段更新等 helper。
- 迁移记录：提供迁移记录表、迁移执行、跳过已执行迁移和回滚入口。
- 错误判断：封装 `record not found`、`duplicated key` 等常见 GORM 错误判断。

## 安装

```bash
go get github.com/ikaiguang/go-gorm-kit
```

当前模块声明：

```text
module github.com/ikaiguang/go-gorm-kit
go 1.25.9
```

## 快速开始

### 创建 GORM 连接

业务项目需要自行引入具体数据库驱动，例如 `gorm.io/driver/mysql`、`gorm.io/driver/postgres` 或 `gorm.io/driver/sqlite`。

```go
package main

import (
	"time"

	gormpkg "github.com/ikaiguang/go-gorm-kit/gorm"
	"gorm.io/driver/mysql"
	"gorm.io/gorm"
	"gorm.io/gorm/logger"
)

func openDB(dsn string) (*gorm.DB, error) {
	return gormpkg.NewDB(mysql.Open(dsn), &gormpkg.ConnOption{
		LoggerEnable:              true,
		LoggerLevel:               logger.Warn,
		SlowThreshold:             200 * time.Millisecond,
		IgnoreRecordNotFoundError: true,
		ConnMaxActive:             50,
		ConnMaxIdle:               10,
		ConnMaxLifetime:           time.Hour,
		ConnMaxIdleTime:           10 * time.Minute,
	})
}
```

### 分页查询

```go
args := gormpkg.InitPaginatorArgs(1, 20)
args.PageWheres = []*gormpkg.Where{
	gormpkg.NewWhere("status", "=", "enabled"),
}
args.PageOrders = []*gormpkg.Order{
	gormpkg.NewOrder("id", gormpkg.DefaultOrderDesc),
}

query := db.Model(&User{})
query = gormpkg.AssembleWheres(query, args.PageWheres)
query = gormpkg.AssembleOrders(query, args.PageOrders)
query = gormpkg.Paginator(query, args.PageOption)

var users []*User
if err := query.Find(&users).Error; err != nil {
	return err
}
```

### 执行迁移

```go
ctx := context.Background()
migrateRepo := migrationpkg.NewMigrateRepo(db)

if err := migrateRepo.InitializeSchema(ctx); err != nil {
	return err
}

migrator := migrationpkg.NewAnyMigrator(
	"v1.0.0",
	"v1.0.0:create:users",
	func() error {
		return db.WithContext(ctx).AutoMigrate(&User{})
	},
	func() error {
		return db.WithContext(ctx).Migrator().DropTable(&User{})
	},
)

if err := migrateRepo.RunMigratorUp(ctx, migrator); err != nil {
	return err
}
```

完整说明见 [gorm/README.md](gorm/README.md) 和 [migration/README.md](migration/README.md)。

## 目录结构

```text
.
├── gorm/       # GORM 连接、分页、条件、排序、事务、批量插入等 helper
├── migration/  # 基于 GORM 的迁移记录和迁移执行 helper
├── docs/       # 环境、协作和项目文档索引
├── go.mod      # Go module 定义
└── Makefile    # 常用开发命令
```

## 包说明

| 包 | 导入路径 | 说明 |
| --- | --- | --- |
| `gorm` | `github.com/ikaiguang/go-gorm-kit/gorm` | GORM 常用工具，建议导入别名为 `gormpkg` |
| `migration` | `github.com/ikaiguang/go-gorm-kit/migration` | 数据库迁移记录工具，建议导入别名为 `migrationpkg` |

## 常用命令

```bash
# 查看 Makefile 帮助
make help

# 安装开发工具
make init

# 运行全部测试
go test ./...

# 运行静态检查
go vet ./...
```

当前 `make generate` 目标仅保留占位注释，不会生成代码。

## 文档

- [docs/README.md](docs/README.md)：文档索引。
- [gorm/README.md](gorm/README.md)：GORM 工具包使用说明。
- [migration/README.md](migration/README.md)：迁移工具包使用说明。
- [README_CODING_STANDARDS.md](README_CODING_STANDARDS.md)：Go 编码规范参考。
- [README_GITFLOW.md](README_GITFLOW.md)：Git 协作流程。
- [LICENSE](LICENSE)：Apache License 2.0 许可证文本。

## 安全注意事项

- 不要把用户输入直接拼接为 SQL 字段名、操作符、表名或冲突处理语句。
- `AssembleWheres` 和 `AssembleOrders` 会校验字段名，但操作符仍应来自服务端可信枚举。
- `BatchInsert` 的表名、列名和冲突 SQL 由调用方实现，必须保持可信来源。
- 发布到公开仓库前，请检查文档、测试和示例配置中是否包含私有域名、账号、Token、密码或内网地址。

## 贡献

提交改动前建议执行：

```bash
go test ./...
go vet ./...
```

代码风格参考 [README_CODING_STANDARDS.md](README_CODING_STANDARDS.md)。协作流程和 commit message 约定参考 [README_GITFLOW.md](README_GITFLOW.md)。

## Give a star! ⭐

如果您觉得这个项目有趣，或者对您有帮助，请给个 star 吧！

If you think this project is interesting, or helpful to you, please give a star!

## License

本项目基于 [Apache License 2.0](LICENSE) 开源。
