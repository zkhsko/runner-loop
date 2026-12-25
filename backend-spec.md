# 后端开发规范

> 维护约定：只有用户明确指定修改本文件时才允许更新。功能开发、重构或文档整理不构成主动修改本文件的授权。

## 一、架构与目录约定

### 1. 核心架构原则

- **技术栈**：基于 **CloudWeGo Hertz** 构建 HTTP 服务，GORM 访问数据库，纯手写代码组织。
- **单向分层依赖**：严格执行 `main -> biz/router & middleware -> biz/handler -> biz/service -> biz/model & biz/dal & infra -> conf` 单向调用，下层严禁反向引用上层；`biz/errno` 与 `biz/utils` 不依赖 `handler`、`service`、`model`。
- **协议与业务解耦**：一接口一 Service（构造函数只接收标准 `context.Context`），不感知 HTTP `*app.RequestContext`。
- **启动期 Fast-Fail**：配置、数据库连接池、外部客户端均在启动阶段通过 `sync.Once` / `Init()` 同步初始化并探活，失败直接 `panic` 终止启动，禁止运行期懒加载。

### 2. 标准目录结构

```text
├── main.go                         # 启动入口：初始化基建、校验器与全局中间件，注册路由，调用 h.Spin()
├── build.sh                        # 标准构建脚本：打包二进制、conf 与 bootstrap.sh 至 output/
├── script/bootstrap.sh             # 标准启动脚本（sh output/bootstrap.sh）
├── conf/                           # 配置层：按 GO_ENV（dev/test/online）加载 conf/<env>/conf.yaml
│   ├── conf.go                     # sync.Once 单例暴露 conf.GetConf()
│   └── dev/conf.yaml
├── middleware/                     # 全局及跨模块复用的 HTTP 中间件（鉴权、身份注入 ctx）
│   └── auth.go
├── infra/                          # 外部基础设施客户端（下游服务 / 三方 HTTP / MQ，按需引入）
│   └── rpc/client.go               # sync.Once 初始化，包级变量声明为 interface 类型支持单测 Mock
└── biz/
    ├── dal/                        # 数据连接层（仅管连接池初始化与 Ping 探活）
    │   ├── init.go
    │   ├── postgres/init.go        # 暴露 postgres.DB（MySQL 项目对应为 mysql/）
    │   └── redis/init.go           # 按需引入，暴露 redis.RedisClient
    ├── model/                      # 表实体与纯数据读写函数（首参固定 *gorm.DB，不含业务逻辑）
    │   ├── base.go                 # 公共主键与时间字段 Base（id, create_at, update_at）
    │   └── order.go
    ├── router/                     # 路由注册层（三级位置隔离）
    │   ├── register.go             # 汇总注册探活路由并分发各模块 Register(h)
    │   └── order/
    │       ├── order_router.go     # 模块路由分组与 Handler 绑定
    │       └── middleware.go       # 模块及接口级中间件组装
    ├── handler/                    # HTTP 入口层（参数绑定校验、调同模块 Service、统一响应）
    │   └── order/order_handler.go
    ├── service/                    # 业务逻辑层（一接口一文件、一接口一 Service Struct）
    │   └── order/
    │       ├── place_order.go      # PlaceOrderInput / PlaceOrderOutput / PlaceOrderService.Run
    │       └── types.go            # 按需存放同模块多接口共用的子结构体
    ├── errno/errno.go              # 统一业务错误码 ErrNo
    └── utils/resp.go               # SendErrResponse / SendSuccessResponse
```

### 3. 模块调用边界

- `biz/router/<模块>` 只绑定同模块的 Handler；`biz/handler/<模块>` 只调用同模块的 Service，严禁直接访问 `biz/model`、`biz/dal`、`infra`。
- **跨模块复用仅允许在 `biz/service` 层进行**：
  - 只需读写其他模块表数据时，直接调用共享的 `biz/model` 函数（支持在同一 `tx` 事务内原子执行）。
  - 需复用其他模块完整业务规则时，单向调用目标模块的 Service（被调 Service 内部使用全局 `postgres.DB`，不加入调用方本地事务；严禁模块间 Service 循环依赖，出现双向依赖时将共用逻辑归并至单一模块）。

---

## 二、接口与响应规范

### 1. 路由与出入参契约

- **HTTP 方法与路径**：仅使用 `GET`（查询）与 `POST`（新增、修改、删除及动作触发）；URL 统一为 `/api/v1/<模块>/<动作>` 纯静态路径（如 `/api/v1/order/list`、`/api/v1/order/place`），**严禁使用 `:id` 路径参数**，目标 `id` 统一放在 Query 或 JSON Body 中传递。
- **结构体命名与标签**：出入参结构体固定以 `Input` 和 `Output` 结尾（禁止混用 `Req`、`Request`、`Resp`、`Param`、`Result` 等后缀）；`GET` 字段声明 `query:"..."`，`POST` 字段声明 `json:"..."`，参数名统一用 `snake_case`，入参校验统一通过 `validate:"..."` 标签声明。
- **响应序列化约束**：常规响应字段不加 `omitempty`（防止 `0`、`false`、`""` 等有效业务零值被静默丢弃，仅明确为空可省略的可选字段例外）；列表字段必须初始化为 `make([]T, 0)`，确保序列化为 `[]` 而非 `null`。

### 2. 业务错误码与统一响应

`biz/errno` 定义实现 `error` 接口的 `ErrNo{ErrCode int32, ErrMsg string}`（提供值拷贝方法 `WithMessage(msg string) ErrNo`）。所有 Handler 必须通过 `biz/utils/resp.go` 输出 `{code, message, data}`，禁止手写响应结构；未知底层错误在 `SendErrResponse` 内统一记录日志并脱敏为 `errno.InternalErr`：

```go
// biz/utils/resp.go
package utils

type Response struct {
	Code    int32  `json:"code"`
	Message string `json:"message"`
	Data    any    `json:"data,omitempty"`
}

func SendErrResponse(ctx context.Context, c *app.RequestContext, httpStatus int, err error) {
	var bizErr errno.ErrNo
	if !errors.As(err, &bizErr) {
		hlog.CtxErrorf(ctx, "unhandled internal error: %v", err)
		bizErr = errno.InternalErr
	}
	c.JSON(httpStatus, Response{Code: bizErr.ErrCode, Message: bizErr.ErrMsg})
}

func SendSuccessResponse(ctx context.Context, c *app.RequestContext, httpStatus int, data any) {
	c.JSON(httpStatus, Response{Code: 0, Message: "ok", Data: data})
}
```

---

## 三、请求链路各层规范

### 1. 启动与路由层（`main.go` & `biz/router/`）

路由注册严格执行**三级位置隔离**：
1. **`main.go`**：按序初始化基建、注入 `validator/v10` 校验器、挂载全局中间件、调用 `router.Register(h)` 并通过 **`h.Spin()`** 启动服务与优雅退出信号监听；严禁在 `main.go` 中绑定业务路由。
2. **`biz/router/register.go`**：仅注册框架级探活接口（如 `/ping`）并将根引擎分发给各子模块 `Register(h)`，不建业务 `Group`。
3. **`biz/router/<模块>/`**：唯一允许创建业务 `Group`（`order_router.go`）、组装模块/接口级中间件（`middleware.go`）及绑定 Handler 的位置。

```go
// main.go
package main

func main() {
	cfg := conf.GetConf()
	hlog.SetLevel(conf.LogLevel())
	dal.Init()
	rpc.InitClient()

	h := server.New(server.WithHostPorts(cfg.Hertz.Address), newValidatorOpt())
	h.Use(recovery.Recovery())
	router.Register(h)
	h.Spin()
}

func newValidatorOpt() server.Option {
	vd := validator.New(validator.WithRequiredStructEnabled())
	validateFunc := func(_ *protocol.Request, target any) error { return vd.Struct(target) }
	return server.WithCustomValidatorFunc(validateFunc)
}
```

```go
// biz/router/register.go
package router

func Register(h *server.Hertz) {
	h.GET("/ping", ping)
	orderRouter.Register(h)
}

// biz/router/order/order_router.go（中间件定义在同包 middleware.go）
package order

func Register(h *server.Hertz) {
	ordGroup := h.Group("/api/v1/order", orderMw()...)
	ordGroup.GET("/list", orderHandler.ListOrder)
	ordGroup.POST("/place", orderHandler.PlaceOrder)
}
```

### 2. 中间件与协议入口层（`middleware/` & `biz/handler/`）

- **身份传递**：认证中间件校验凭证后，必须将可信身份写入标准 `context.Context` 并调用 **`c.Next(ctx)`** 向下游透传（禁止仅写入 `c.Set`）。
- **Hertz 双 Context 隔离**：`c *app.RequestContext` 由底层 `sync.Pool` 池化复用，请求结束即回收（`c.Request.Body()` 等返回的 `[]byte` 亦指向复用缓冲区）；**严禁将 `*app.RequestContext` 传入 `biz/service` 或异步 Goroutine**。SSE 等流式接口由 Handler 持有 `c` 驱动写出，Service 仅通过只读 channel 或回调函数产出事件。
- **Handler 实现**：使用纯业务动作命名（不加 `Handler` 后缀），仅做 `c.BindAndValidate`、调用同模块 Service、统一输出响应：

```go
// biz/handler/order/order_handler.go
package order

import (
	orderSvc "xxx/biz/service/order"
	// ...
)

func PlaceOrder(ctx context.Context, c *app.RequestContext) {
	var input orderSvc.PlaceOrderInput
	if err := c.BindAndValidate(&input); err != nil {
		utils.SendErrResponse(ctx, c, consts.StatusOK, errno.ParamErr.WithMessage(err.Error()))
		return
	}
	output, err := orderSvc.NewPlaceOrderService(ctx).Run(&input)
	if err != nil {
		utils.SendErrResponse(ctx, c, consts.StatusOK, err)
		return
	}
	utils.SendSuccessResponse(ctx, c, consts.StatusOK, output)
}
```

### 3. 业务逻辑层（`biz/service/`）

- **一接口一文件、一接口一 Service 结构体**：同文件就近定义 `XxxInput` 与 `XxxOutput`（多接口共用的子结构体放同包 `types.go`）；`NewXxxService(ctx)` 仅接收 `context.Context`，对外唯一入口为 `Run(input)`。
- **事务边界**：多步写操作通过 `postgres.DB.WithContext(s.ctx).Transaction(...)` 显式开启事务并将 `tx` 传给 `biz/model`；**外部网络/RPC 调用必须置于数据库事务之外**，避免网络耗时拉长数据库锁持有时间。

```go
// biz/service/order/place_order.go
package order

type PlaceOrderInput struct {
	ProductId int64 `json:"product_id" validate:"required,gt=0"`
	Quantity  int32 `json:"quantity" validate:"required,gt=0"`
}

type PlaceOrderOutput struct {
	OrderNo string `json:"order_no"`
}

type PlaceOrderService struct {
	ctx context.Context
}

func NewPlaceOrderService(ctx context.Context) *PlaceOrderService {
	return &PlaceOrderService{ctx: ctx}
}

func (s *PlaceOrderService) Run(input *PlaceOrderInput) (*PlaceOrderOutput, error) {
	userId, ok := middleware.UserIdFromCtx(s.ctx)
	if !ok {
		return nil, errno.Unauthorized
	}

	prod, err := rpc.ProductSvc.GetProduct(s.ctx, input.ProductId)
	if err != nil {
		return nil, err
	}
	if prod == nil {
		return nil, errno.NotFound.WithMessage("商品不存在")
	}

	orderNo := uuid.NewString()
	err = postgres.DB.WithContext(s.ctx).Transaction(func(tx *gorm.DB) error {
		ord := &model.Order{OrderNo: orderNo, UserId: userId, OrderState: "placed"}
		if err := model.CreateOrder(tx, s.ctx, ord); err != nil {
			return err
		}
		item := &model.OrderItem{OrderNo: orderNo, ProductId: input.ProductId, Quantity: input.Quantity}
		return model.CreateOrderItem(tx, s.ctx, item)
	})
	if err != nil {
		return nil, err
	}
	return &PlaceOrderOutput{OrderNo: orderNo}, nil
}
```

---

## 四、数据与基建层规范

### 1. 数据模型层（`biz/model/`）

- 所有表实体统一内嵌 `Base`（对齐 `id`、`create_at`、`update_at` 强制字段）并实现 `TableName()`；直接暴露无状态包级函数，不封装 `Repo` / `Dao` 结构体，不承载业务逻辑。
- **函数前两参固定为 `(db *gorm.DB, ctx context.Context, ...)`** 并调用 `db.WithContext(ctx)`，严禁在 `model` 内直接引用全局 `postgres.DB`。
- `Where` 必须使用显式列名参数化占位符（禁止传入结构体依赖非零值隐式过滤，防止 `0` / `""` 被静默忽略）；底层 `error` 原样返回，由 Service 层判断 `gorm.ErrRecordNotFound` 并转换业务错误。

```go
// biz/model/base.go & order.go
package model

type Base struct {
	// PostgreSQL 用 int64；MySQL BIGINT UNSIGNED 改为 uint64
	Id       int64     `gorm:"column:id;primaryKey;autoIncrement"`
	CreateAt time.Time `gorm:"column:create_at;autoCreateTime"`
	UpdateAt time.Time `gorm:"column:update_at;autoUpdateTime"`
}

type Order struct {
	Base
	OrderNo    string `gorm:"column:order_no;uniqueIndex;size:64;not null"`
	UserId     int64  `gorm:"column:user_id;index;not null"`
	OrderState string `gorm:"column:order_state;size:32;not null"`
}

func (Order) TableName() string { return "orders" }

func GetOrderByNo(db *gorm.DB, ctx context.Context, userId int64, orderNo string) (*Order, error) {
	var ord Order
	if err := db.WithContext(ctx).Where("user_id = ? AND order_no = ?", userId, orderNo).First(&ord).Error; err != nil {
		return nil, err
	}
	return &ord, nil
}

func CreateOrder(db *gorm.DB, ctx context.Context, ord *Order) error {
	return db.WithContext(ctx).Create(ord).Error
}
```

### 2. 配置、连接池与外部客户端（`conf/` & `biz/dal/` & `infra/`）

- **`conf`**：按环境变量 `GO_ENV`（`dev` / `test` / `online`，默认 `dev`）加载 `conf/<env>/conf.yaml`，通过 `sync.Once` 暴露 `conf.GetConf()`；密钥等敏感配置由环境变量覆盖注入，禁止硬编码入库。
- **`biz/dal`**：仅管连接池初始化与 `sqlDb.Ping()` 探活；GORM 固定开启 `PrepareStmt: true` 与 `SkipDefaultTransaction: true`（关闭单语句隐式默认事务）。
- **`infra`**：外部客户端包级变量统一声明为 **`interface` 类型**，在 `InitClient()` 中用 `sync.Once` 初始化，便于单测直接替换 Mock：

```go
// infra/rpc/client.go
package rpc

type ProductClient interface {
	GetProduct(ctx context.Context, productId int64) (*Product, error)
}

var (
	ProductSvc ProductClient
	once       sync.Once
)

func InitClient() {
	once.Do(func() { ProductSvc = newHttpProductClient() })
}
```

---

## 五、日志、并发与工程交付

- **全链路上下文日志**：凡拥有 `ctx` 的函数（Middleware、Handler、Service、Model、Infra），日志统一调用 **`hlog.CtxInfof(ctx, ...)` / `hlog.CtxWarnf(ctx, ...)` / `hlog.CtxErrorf(ctx, ...)`**；禁止在业务代码中使用 `fmt.Print*`、标准库 `log` 或无 `Ctx` 前缀的日志方法。
- **异步协程与常驻任务安全**：所有自建异步 Goroutine 或后台执行循环（Worker / Runner Loop）必须在入口顶层挂载 `defer recover()` 并通过 `hlog.CtxErrorf` 记录堆栈；常驻任务受根 `context.Context` 取消信号控制，并将清理函数注册至 `h.OnShutdown` 配合 `h.Spin()` 优雅停机。
- **构建交付与单元测试**：构建遵循 CloudWeGo `output/` 交付约定（`build.sh` 打包二进制、`conf/` 与 `script/bootstrap.sh` 至 `output/`，通过 `sh output/bootstrap.sh` 拉起）；Handler 层路由与协议测试优先使用 Hertz `ut.PerformRequest` 在内存引擎中执行，Service 层直接调用 `NewXxxService(ctx).Run(input)` 并替换 `infra` 接口变量隔离外部依赖。
