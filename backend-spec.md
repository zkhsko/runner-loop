# 后端开发规范

> 维护约定：只有用户明确指定修改本文件时才允许更新。功能开发、重构或文档整理不构成主动修改本文件的授权。

## 一、架构与目录约定

### 1. 核心架构原则

- **技术栈**：使用标准库 `net/http` 与 `chi`（`go-chi/chi/v5`）构建 HTTP 服务，`go-playground/form/v4` 绑定 Query 参数，`go-playground/validator/v10` 校验入参，标准库 `log/slog` 记录结构化日志，GORM 访问数据库，采用纯手写代码组织。
- **单向分层依赖**：请求链路按 `biz/router -> biz/handler -> biz/service -> biz/model` 单向调用，下层不反向依赖上层。
- **包依赖隔离**：`middleware` 不依赖 `biz/handler`；`biz/service` 不依赖 `middleware` 或 `biz/dal`；`infra` 不依赖 `biz/*`；`logger`、`biz/errno`、`biz/req` 与 `biz/resp` 不依赖 `handler`、`service`、`model`。
- **显式依赖注入**：`main.go` 在启动期统一加载配置、初始化数据库连接池及需要预先构造的基础设施实例，通过构造函数显式注入依赖，允许直接注入具体类型。无状态函数可直接调用，所需配置通过参数显式传递。禁止使用包级可变全局变量保存业务与基础设施依赖（标准库默认 `slog` 仅允许在 `main.go` 启动期通过 `slog.SetDefault` 一次性设置）。
- **外部依赖管理**：`biz/service` 可直接依赖 `infra`。仅在存在实际的实现替换需求或外部副作用难以低成本隔离时，由调用方定义最小接口，避免为单一实现机械引入接口及包装结构体。
- **启动期快速失败**：配置校验、数据库连接池初始化及 `Ping()` 探活均在启动阶段同步完成，失败直接终止启动，不做运行期懒加载。

### 2. 标准目录结构

```text
├── main.go                         # 启动入口：加载配置、初始化日志、组装依赖、注册路由并启停 HTTP 服务
├── conf/                           # 配置加载与校验（按 GO_ENV 加载 conf/<env>/conf.yaml）
├── logger/                         # slog 初始化与 ContextHandler（自动提取 context.Context 中的日志属性）
├── middleware/                     # HTTP 中间件（凭证校验、向 context.Context 注入与读取身份及请求标识）
├── infra/                          # 外部基础设施实现（下游 HTTP/RPC 客户端、子进程封装，按需创建）
└── biz/
    ├── dal/                        # 数据库连接池初始化与探活
    ├── model/                      # 表实体与纯数据读写函数
    │   ├── base.go                 # 公共主键与时间字段 Base（id, create_at, update_at）
    │   └── order.go
    ├── router/                     # chi 路由注册与中间件挂载
    │   ├── register.go
    │   └── order/order_router.go
    ├── handler/                    # HTTP 协议入口层
    │   └── order/order_handler.go
    ├── service/                    # 业务逻辑与事务编排层
    │   └── order/place_order.go
    ├── errno/errno.go              # 统一业务错误码类型 ErrNo
    ├── req/req.go                  # 统一请求参数解析（form/json）与 validator 校验函数 BindAndValidate
    └── resp/resp.go                # 统一 JSON 响应输出函数 SendSuccess / SendErr
```

### 3. 包命名与模块边界

- 包名简短且使用单数，优先使用单个单词或公认缩写（如 `auth`、`conf`、`resp`），避免多单词全小写硬拼（如 `userauthentication`）。
- 同名包冲突时，优先将不同领域的逻辑拆分到同包的不同 `.go` 文件；确需在同一文件导入同名包时，统一使用小驼峰别名（如 `import orderSvc ".../biz/service/order"`）。
- 禁止局部变量与包名同名而遮蔽包名；包名为 `user`、`order` 时，局部变量使用 `u`、`ord`、`currUser` 等名称。
- `biz/router/<模块>` 只绑定同模块 Handler；`biz/handler/<模块>` 只调用同模块 Service，不直接访问 `biz/model`、`biz/dal` 或 `infra`。
- 跨模块数据读写与业务复用统一在 `biz/service` 层进行，模块间 Service 不得形成循环依赖。
- 跨 Service 调用不共享本地数据库事务；需在同一事务内原子完成的跨表读写，应在当前 Service 的事务内直接组合调用 `biz/model` 函数。

---

## 二、接口与响应规范

### 1. 路由与出入参契约

- HTTP 接口仅使用 `GET`（查询）和 `POST`（新增、修改、删除及动作触发），不使用 `PUT`、`PATCH`、`DELETE` 等方法。
- URL 统一为 `/api/v1/<模块>/<动作>` 静态路径（如 `/api/v1/order/list`、`/api/v1/order/place`），不使用 `:id` 路径参数，目标标识通过 Query 或 JSON Body 传递。
- 出入参结构体统一以 `Input` 和 `Output` 结尾，不混用 `Req`、`Request`、`Resp`、`Param`、`Result`。
- `GET` 参数声明 `query:"..."`，`POST` 参数声明 `json:"..."`，字段名统一使用 `snake_case`，校验规则通过 `validate:"..."` 声明；由 `biz/req.BindAndValidate` 统一通过 `form.Decoder`（配置 `query` 标签）或 `json.Decoder` 解析并调用 `validator` 校验。
- 数据库自增主键 `id` 仅作为单表性能优化字段使用，严禁对外暴露或用于跨表关联；业务实体与接口交互统一使用业务唯一标识 `xxx_id`（如 `user_id`、`order_id`、`session_id`）。
- 整数字段按业务取值范围固定传输类型：取值处于 IEEE 754 安全整数区间 $[-(2^{53}-1), 2^{53}-1]$ 内的数值（如数量、分页、以分为单位的金额等）按 JSON 数值传输；雪花 ID 等可能超出该区间的 64 位整数统一序列化为 JSON 字符串（`json:",string"` 或 `string` 类型）。
- 常规响应字段不加 `omitempty`，防止 `0`、`false`、`""` 等有效零值被省略（仅明确可省略的可选字段例外）；空列表初始化为非 `nil` 空切片，确保序列化为 `[]`。

### 2. 业务错误码与响应边界

- **常规 JSON 接口**：进入 Handler 的请求（含业务成功与业务错误）统一通过 `biz/resp` 返回 HTTP `200` + `{ "code": 0, "message": "ok", "data": ... }`（`code == 0` 为成功，`code != 0` 为 `biz/errno` 错误码）。
- **`data` 字段契约**：`code == 0` 时 `data` 必须为非 `nil` 值（无返回字段的接口返回空结构体 `{}`，不传 `nil`）；`code != 0` 时不返回业务 `data`。
- **网关与路由层状态码**：路由不存在、网关拒绝等未进入 Handler 的请求，保留对应的非 `200` HTTP 状态码。
- **流式接口（如 SSE）**：建流前校验失败仍通过 `biz/resp` 返回 HTTP `200` + JSON 错误；写入流式响应头后由 Handler 按流事件写出并通过 `http.NewResponseController(w).Flush()` 刷新（包装 `http.ResponseWriter` 的中间件须实现 `Unwrap() http.ResponseWriter`），Service 仅产出协议无关事件，中途异常通过流内错误事件下发并结束流。Handler 监听 `r.Context().Done()` 在客户端断连时及时释放本次请求资源；独立异步任务的生命周期不与 HTTP 请求绑定。
- **错误脱敏**：`resp.SendErr` 遇到非 `errno.ErrNo` 的未知底层错误时，统一记录错误日志并返回脱敏后的内部错误码。

---

## 三、分层职责与标准写法

### 1. 启动与路由层（`main.go` & `biz/router/`）

- `main.go` 初始化配置、默认 `slog.Logger` 与基础设施依赖，创建 `chi.NewRouter()` 挂载全局中间件并调用 `router.Register` 装配路由后，通过配置了显式超时（如 `ReadHeaderTimeout`；含 SSE 长连接时不设全局短 `WriteTimeout`）的 `*http.Server` 启动监听，不直接编写业务路由。
- `biz/router/register.go` 注册探活接口（如 `GET /ping`）并分发各模块路由；`biz/router/<模块>/` 通过 `r.Route` 创建模块路由分组、使用 `r.Use` 或 `r.With` 挂载模块/接口级中间件并绑定 Handler。

### 2. 中间件与 Handler 层（`middleware/` & `biz/handler/`）

- **身份与上下文传递**：中间件采用标准签名 `func(http.Handler) http.Handler`；追踪与认证中间件校验凭证后，将可信身份及请求标识写入标准 `context.Context` 并通过 `next.ServeHTTP(w, r.WithContext(ctx))` 向下游传递，Handler 从 `r.Context()` 提取身份并显式传给 Service。
- **协议与生命周期隔离**：`http.ResponseWriter` 与 `*http.Request` 仅限在 HTTP 协议层使用，不得传入 `biz/service`；`r.Context()` 在本次请求返回时即被取消，独立异步任务不得直接将其作为执行 Context，需基于常驻任务根 Context 派生并按需迁移日志属性。
- **Handler 命名与职责**：请求处理方法统一使用标准 `func(w http.ResponseWriter, r *http.Request)` 签名，以业务动作命名（如 `PlaceOrder`、`GetOptions`），不追加 `Handler` 后缀；仅负责提取身份、解析校验参数、调用 Service、输出响应：

```go
// biz/handler/order/order_handler.go
package order

type Handler struct {
	svc *orderSvc.Service
}

func NewHandler(svc *orderSvc.Service) *Handler {
	return &Handler{svc: svc}
}

func (h *Handler) PlaceOrder(w http.ResponseWriter, r *http.Request) {
	ctx := r.Context()
	userId, ok := middleware.UserIdFromCtx(ctx)
	if !ok {
		resp.SendErr(ctx, w, errno.Unauthorized)
		return
	}

	var input orderSvc.PlaceOrderInput
	if err := req.BindAndValidate(r, &input); err != nil {
		resp.SendErr(ctx, w, errno.ParamErr)
		return
	}

	output, err := h.svc.PlaceOrder(ctx, userId, &input)
	if err != nil {
		resp.SendErr(ctx, w, err)
		return
	}
	resp.SendSuccess(ctx, w, output)
}
```

### 3. Service 业务逻辑层（`biz/service/`）

- **文件组织**：模块较小时可集中在单文件；动作较多时推荐按动作拆分文件，将 `XxxInput`、`XxxOutput` 与对应方法就近放置。
- **本地事务边界**：多步写操作通过 `s.db.WithContext(ctx).Transaction(...)` 开启事务并将 `tx` 传给 `biz/model`；外部网络或子进程调用置于数据库事务之外，避免拉长锁持有时间。

```go
// biz/service/order/place_order.go
package order

type Service struct {
	db *gorm.DB
}

func NewService(db *gorm.DB) *Service {
	return &Service{db: db}
}

type PlaceOrderInput struct {
	// 业务取值处于 IEEE 754 安全整数区间内
	AmountCent int64  `json:"amount_cent" validate:"required,gt=0"`
	Remark     string `json:"remark"`
}

type PlaceOrderOutput struct {
	OrderId string `json:"order_id"`
}

func (s *Service) PlaceOrder(ctx context.Context, userId string, input *PlaceOrderInput) (*PlaceOrderOutput, error) {
	ord := &model.Order{
		OrderId:    newOrderId(),
		UserId:     userId,
		AmountCent: input.AmountCent,
		Status:     model.OrderStatusPending,
		Remark:     input.Remark,
	}
	if err := model.CreateOrder(ctx, s.db, ord); err != nil {
		return nil, err
	}
	return &PlaceOrderOutput{OrderId: ord.OrderId}, nil
}
```

---

## 四、数据与配置层规范

### 1. 数据库建表基线

- 【强制】数据表均必须包含 `id`、`create_at`、`update_at` 三个字段。
- 【强制】单列 `id` 为主键，单表场景使用步长为 1 的自增整数主键：PostgreSQL 使用 `BIGINT GENERATED BY DEFAULT AS IDENTITY`，MySQL/InnoDB 使用 `BIGINT UNSIGNED AUTO_INCREMENT`，SQLite 使用 `INTEGER PRIMARY KEY`。
- 【强制】自增主键 `id` 仅作为单表性能优化字段使用，严禁对外暴露或用于跨表关联；业务实体使用独立的业务唯一标识 `xxx_id`（如 `user_id`、`order_id`、`session_id`），主表与关联表的字段名及类型保持一致。
- 【强制】表名统一使用单数名词（避开 SQL 保留字）。使用 PostgreSQL 时的字段类型、约束、索引、并发与 DDL 迁移细则遵守 [postgres-spec.md](postgres-spec.md)。

### 2. Model 数据读写层（`biz/model/`）

- `biz/model` 只负责表结构映射与纯数据读写，不承载业务逻辑，不封装额外的 `Repo` / `Dao` 结构体。
- 表实体统一内嵌 `Base` 并实现 `TableName()` 返回单数表名；线上表结构以版本化 SQL 脚本为准，运行期禁止调用 `AutoMigrate` 执行自动 DDL。
- 读写函数前两个参数固定为 `(ctx context.Context, db *gorm.DB, ...)` 并调用 `db.WithContext(ctx)`，统一兼容普通连接与事务 `tx`。
- `Where` 条件必须使用显式列名与参数占位符，不传入结构体依赖非零值隐式过滤；更新可能包含 `0`、`false`、`""` 零值的字段时，使用 `map[string]any` 或 `Select` 显式指定更新列。
- 底层 `error` 原样返回，由 Service 层判断 `gorm.ErrRecordNotFound` 并转换为业务错误。

```go
// biz/model/base.go & order.go
package model

type Base struct {
	// MySQL BIGINT UNSIGNED 对应改为 uint64
	Id       int64     `gorm:"column:id;primaryKey;autoIncrement"`
	CreateAt time.Time `gorm:"column:create_at;autoCreateTime"`
	UpdateAt time.Time `gorm:"column:update_at;autoUpdateTime"`
}

type Order struct {
	Base
	OrderId    string `gorm:"column:order_id;not null"`
	UserId     string `gorm:"column:user_id;not null"`
	AmountCent int64  `gorm:"column:amount_cent;not null"`
	Status     string `gorm:"column:status;not null"`
	Remark     string `gorm:"column:remark;not null"`
}

func (Order) TableName() string { return "trade_order" }

func CreateOrder(ctx context.Context, db *gorm.DB, ord *Order) error {
	return db.WithContext(ctx).Create(ord).Error
}

func ListOrdersByUserId(ctx context.Context, db *gorm.DB, userId string, limit int) ([]Order, error) {
	orders := make([]Order, 0)
	query := db.WithContext(ctx).Select("order_id", "amount_cent", "status", "create_at")
	err := query.Where("user_id = ?", userId).Order("create_at DESC").Limit(limit).Find(&orders).Error
	if err != nil {
		return nil, err
	}
	return orders, nil
}
```

### 3. 配置管理（`conf/`）

- 按环境变量 `GO_ENV`（`dev` / `test` / `online`，默认 `dev`）加载 `conf/<env>/conf.yaml` 并返回不可变配置结构；密钥等敏感信息通过环境变量注入，不写入代码库。

---

## 五、日志、并发与工程交付

- **结构化上下文日志**：`main.go` 启动期通过 `logger` 按 `GO_ENV` 初始化默认 `log/slog`（开发环境 `TextHandler`，生产环境 `JSONHandler`），并包装 `ContextHandler` 自动提取 `context.Context` 中的日志属性（如 `request_id`、`user_id`、`session_id`）。拥有 `ctx` 的函数统一调用 `slog.InfoContext`、`slog.WarnContext`、`slog.ErrorContext` 输出结构化键值对，不通过构造函数注入 `*slog.Logger`；业务代码不使用 `fmt.Print*`、标准库 `log` 或无 `Context` 后缀的日志方法。
- **异常与协程保护**：HTTP 路由挂载全局 Recovery 中间件捕获 panic 并记录堆栈（响应未写出时返回脱敏 JSON 错误，已写出响应头则不再写 JSON 响应并直接结束请求）；自建异步 Goroutine 或常驻任务须在入口顶层通过 `defer` 函数直接调用 `recover()`（禁止无效的 `defer recover()`），并用 `slog.ErrorContext` 记录错误与 `debug.Stack()`。
- **优雅停机**：`main.go` 监听 `SIGINT` / `SIGTERM` 停机信号；收到信号后先通过带超时的 `httpServer.Shutdown` 停止接收新请求并排空在途请求，同时取消后台常驻任务的根 `context.Context` 并等待任务安全退出，最后关闭数据库连接等底层资源。
- **构建与测试**：使用标准 `go build` 构建交付；路由与协议层测试使用标准库 `net/http/httptest`；业务逻辑测试根据实际需要使用临时数据库、接口替身、HTTP 测试服务或外部命令替身隔离依赖。
