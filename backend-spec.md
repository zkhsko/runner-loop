# 后端开发规范

> 维护约定：只有用户明确指定修改本文件时才允许更新。功能开发、重构或文档整理不构成主动修改本文件的授权。

## 一、架构与目录约定

### 1. 核心架构原则

- **技术栈与代码风格**：使用标准库 `net/http` 与 `chi`（`go-chi/chi/v5`）构建 HTTP 服务，`go-playground/form/v4` 绑定 Query 参数，`go-playground/validator/v10` 校验入参，标准库 `log/slog` 记录结构化日志，GORM 访问数据库，采用纯手写代码组织；工程分层与调用形态参考 CloudWeGo `cwgo` 与 `gomall` 实践（包级 Handler 函数、一接口一请求级 `XxxService` 与 `NewXxxService(ctx).Run(&input)`、`biz/dal` 管理共享连接句柄、`biz/model` 承载表实体与纯数据读写）。
- **请求调用链与包依赖边界**：
  - 请求调用链按 `biz/router -> biz/handler -> biz/service -> biz/model` 单向执行，下层不反向依赖上层。
  - 包依赖规则：`biz/router` 依赖 `biz/handler` 与 `middleware`；`biz/handler` 依赖同模块 `biz/service` 及 `biz/req`、`biz/resp`、`biz/errno`；`biz/service` 可依赖 `biz/model`、`biz/dal`、`infra`、`biz/errno` 及协议无关的身份上下文包（如按需创建的 `biz/auth`），不依赖 `biz/router`、`biz/handler` 或 HTTP `middleware`；`biz/model` 不依赖 `biz/dal` 默认句柄或上层业务包；`middleware` 不依赖 `biz/handler`、`biz/service`、`biz/model`；`infra` 不依赖 `biz/*`；`logger`、`biz/auth`、`biz/errno`、`biz/req` 与 `biz/resp` 不依赖 `handler`、`service`、`model`。禁止使用 `context.Context` 充当依赖容器传递数据库、事务、配置或 Service 实例。
- **共享基础设施与启动期快速失败**：配置校验、日志初始化、数据库连接池初始化及 `Ping()` 探活、有状态基础设施初始化均在 `main.go` 开始接收请求前同步完成，失败直接终止启动（禁止通过 `init()` 或首次访问懒加载隐式初始化），停机时按逆序释放；仅持有需释放资源的组件提供关闭能力，无状态基础设施封装直接暴露包级函数。后端允许按本规范通过所属包的公开访问函数获取启动期初始化、运行期绑定稳定的包内私有基础设施句柄（如 `dal.Db()`、按需提供的只读 `conf.GetConf()`；标准库默认 `slog` 仅在 `main.go` 启动期通过 `slog.SetDefault` 设置）；运行期不得替换已发布句柄或由业务代码关闭共享资源，严禁使用包级变量保存请求状态、业务状态、当前事务或可变业务依赖。
- **外部依赖管理**：`biz/service` 可直接依赖 `infra`。仅在存在实际的实现替换需求或外部副作用难以低成本隔离时，由调用方定义最小接口，避免为单一实现机械引入接口及包装结构体。
- **后台任务与生命周期隔离**：请求级 `XxxService` 仅在本次业务调用期间使用，不缓存、不跨请求共享、不被后台协程持有，且不持有进程级根 `Context`、`CancelFunc` 或 `sync.WaitGroup`。脱离单次请求的后台执行按场景采用单向无环结构：
  - **请求触发的异步任务**：由 `infra` 中与业务无关的任务执行器管理协程生命周期与兜底异常保护（不依赖 `biz/*`），任务提交须明确返回是否受理；涉及持久化业务状态的任务，其业务状态流转以及执行失败、取消、`panic` 对应的终态更新或恢复仍由 `biz/service` 包内函数承载，禁止仅记录异常而遗留无法恢复的中间状态。
  - **独立常驻轮询或消费任务（按需引入）**：置于 `biz/worker` 并由 `main.go` 统一启停，仅负责调度、轮询、消费、任务领取/租约维护与生命周期管理；业务计算、业务状态流转及业务事务编排仍由 `biz/service` 承载，且 `biz/service` 不反向依赖 `biz/worker`。

### 2. 标准目录结构

```text
├── main.go                         # 启动入口：加载配置、初始化日志与共享基建、注册路由、启停 HTTP 服务与后台组件
├── conf/                           # 配置加载与校验（按 GO_ENV 加载 conf/<env>/conf.yaml）
├── logger/                         # slog 初始化与 ContextHandler（自动提取 context.Context 中的日志属性）
├── middleware/                     # HTTP 中间件（追踪、恢复、凭证校验并写入协议无关身份上下文）
├── infra/                          # 外部基础设施实现（下游 HTTP/RPC 客户端、子进程封装、通用异步任务执行器，按需创建）
└── biz/
    ├── auth/                       # 协议无关的可信身份上下文写入与读取函数（存在认证需求时按需创建）
    ├── dal/                        # 数据库连接池初始化、探活、关闭与默认句柄访问函数 dal.Db()
    ├── model/                      # 表实体与纯数据读写函数
    │   ├── base.go                 # 公共主键与时间字段 Base（id, create_at, update_at）
    │   └── order.go
    ├── router/                     # chi 路由注册与中间件挂载
    │   ├── register.go
    │   └── order/order_router.go
    ├── handler/                    # HTTP 协议入口层（无状态包级处理函数）
    │   └── order/order_handler.go
    ├── service/                    # 业务逻辑与事务编排层（一接口一文件、一请求一 Service）
    │   └── order/
    │       ├── place_order.go
    │       └── types.go            # 同模块多接口真实共用的子结构体（按需创建）
    ├── worker/                     # 独立常驻轮询或后台消费任务（按需创建）
    ├── errno/errno.go              # 统一业务错误码类型 ErrNo
    ├── req/req.go                  # 统一请求参数解析（form/json）与 validator 校验函数 BindAndValidate
    └── resp/resp.go                # 统一 JSON 响应输出函数 SendSuccess / SendErr
```

### 3. 包命名与模块边界

- 包名简短且使用单数，优先使用单个单词或公认缩写（如 `auth`、`conf`、`resp`），避免多单词全小写硬拼（如 `userauthentication`）。
- 同名包冲突时，优先将不同领域的逻辑拆分到同包的不同 `.go` 文件；确需在同一文件导入同名包时，统一使用小驼峰别名（如 `import orderSvc ".../biz/service/order"`）。
- 禁止局部变量与包名同名而遮蔽包名；包名为 `user`、`order` 时，局部变量使用 `u`、`ord`、`currUser` 等名称。
- `biz/router/<模块>` 只绑定同模块 Handler 包级函数；`biz/handler/<模块>` 只调用同模块请求级 Service，不直接访问 `biz/model`、`biz/dal` 或 `infra`（探活等无业务逻辑的入口除外）。
- 跨模块数据读写与业务复用统一在 `biz/service` 层单向进行，模块间不得形成循环依赖。
- **本地事务边界**：`Transaction` 回调内的所有数据库读写必须显式使用当前事务 `tx`；严禁在事务回调内通过 `dal.Db()` 重新获取默认连接句柄，也严禁调用内部会访问 `dal.Db()` 的其他 `Service.Run`。需在同一事务内原子复用的业务规则，应提取为显式接收 `(ctx context.Context, tx *gorm.DB, ...)` 的函数或直接组合调用 `biz/model` 函数。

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

- `main.go` 初始化配置、默认 `slog.Logger` 与有状态基础设施，创建 `chi.NewRouter()` 挂载全局中间件并调用 `router.Register(r)`（不逐层传递 Handler 或 Service 实例），通过配置了显式超时（如 `ReadHeaderTimeout`；含 SSE 长连接时不设全局短 `WriteTimeout`）的 `*http.Server` 启动监听，不直接编写业务路由。
- `biz/router/register.go` 导出 `func Register(r chi.Router)`，注册探活接口（如 `GET /ping`）并分发各模块 `Register(r)`；`biz/router/<模块>/` 通过 `r.Route` 创建模块路由分组、使用 `r.Use` 或 `r.With` 挂载模块/接口级中间件，并直接绑定同模块 Handler 包级函数。

```go
// biz/router/order/order_router.go
package order

func Register(r chi.Router) {
	r.Route("/api/v1/order", func(group chi.Router) {
		group.Post("/place", orderHandler.PlaceOrder)
	})
}
```

### 2. 中间件与 Handler 层（`middleware/` & `biz/handler/`）

- **身份与上下文传递**：中间件采用标准签名 `func(http.Handler) http.Handler`；追踪与认证中间件校验凭证后，通过协议无关函数（如 `logger.WithRequestId`、`auth.WithUserId`）将请求标识与可信身份写入标准 `context.Context`，并通过 `next.ServeHTTP(w, r.WithContext(ctx))` 向下游传递。业务层按需从请求 `Context` 获取可信身份，不从客户端可控请求字段读取当前登录身份。
- **协议与生命周期隔离**：`http.ResponseWriter` 与 `*http.Request` 仅限在 HTTP 协议层使用，不得传入 `biz/service`；`r.Context()` 在本次请求返回时即被取消，脱离请求生命周期的异步任务须基于后台执行器的根 `Context` 派生并按需迁移日志属性，仅传递执行所需的独立业务数据拷贝，禁止捕获请求级 `*XxxService`、`http.ResponseWriter`、`*http.Request`、请求 `Context` 或仍可能被修改的请求参数指针。
- **Handler 命名与职责**：直接导出无状态包级函数 `func Xxx(w http.ResponseWriter, r *http.Request)`，不定义 `Handler` 结构体与 `NewHandler`；函数名以业务动作命名（如 `PlaceOrder`、`GetOptions`），不追加 `Handler` 后缀，仅负责解析校验参数、调用同模块 `NewXxxService(ctx).Run(&input)`、统一输出响应：

```go
// biz/handler/order/order_handler.go
package order

func PlaceOrder(w http.ResponseWriter, r *http.Request) {
	ctx := r.Context()

	var input orderSvc.PlaceOrderInput
	if err := req.BindAndValidate(r, &input); err != nil {
		resp.SendErr(ctx, w, errno.ParamErr)
		return
	}

	output, err := orderSvc.NewPlaceOrderService(ctx).Run(&input)
	if err != nil {
		resp.SendErr(ctx, w, err)
		return
	}
	resp.SendSuccess(ctx, w, output)
}
```

### 3. Service 业务逻辑层（`biz/service/`）

- **一接口一文件、一请求一 Service**：按动作名称转换为 `snake_case` 命名文件（如 `place_order.go`），每个业务接口定义独立的请求级 `XxxService`（如 `PlaceOrderService`、`NewPlaceOrderService(ctx context.Context)`），并将接口专属 `XxxInput`、`XxxOutput` 与其就近定义；仅同模块多接口真实共享的子类型放入 `types.go`，不创建承载模块全部业务方法的常驻 `Service`、`BaseService` 或通用 Service 接口。
- **统一 `Run` 签名**：常规业务接口固定采用 `func (s *XxxService) Run(input *XxxInput) (*XxxOutput, error)`；无业务入参时使用空 `XxxInput{}`，无业务返回字段时返回空 `&XxxOutput{}`，成功返回的输出指针必须非 `nil`（SSE 等流式接口例外，可返回协议无关的事件流及生命周期控制结果）。
- **内部拆分与事务编排**：`Run` 负责单个用例的业务流程编排；仅当前用例使用的步骤可拆为该 `XxxService` 的非导出方法，多个用例共同使用的业务规则提取为显式传参的同包具名函数。多步写操作通过 `dal.Db().WithContext(s.ctx).Transaction(...)` 开启事务并将 `tx` 传给 `biz/model`；外部网络或子进程调用置于数据库事务之外，避免拉长锁持有时间。

```go
// biz/service/order/place_order.go
package order

type PlaceOrderInput struct {
	// 业务取值处于 IEEE 754 安全整数区间内
	AmountCent int64  `json:"amount_cent" validate:"required,gt=0"`
	Remark     string `json:"remark"`
}

type PlaceOrderOutput struct {
	OrderId string `json:"order_id"`
}

type PlaceOrderService struct {
	ctx context.Context
}

func NewPlaceOrderService(ctx context.Context) *PlaceOrderService {
	return &PlaceOrderService{ctx: ctx}
}

func (s *PlaceOrderService) Run(input *PlaceOrderInput) (*PlaceOrderOutput, error) {
	userId, ok := auth.UserIdFromCtx(s.ctx)
	if !ok {
		return nil, errno.Unauthorized
	}

	ord := &model.Order{
		OrderId:    newOrderId(),
		UserId:     userId,
		AmountCent: input.AmountCent,
		Status:     model.OrderStatusPending,
		Remark:     input.Remark,
	}
	if err := model.CreateOrder(s.ctx, dal.Db(), ord); err != nil {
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
- 读写函数前两个参数固定为 `(ctx context.Context, db *gorm.DB, ...)` 并调用 `db.WithContext(ctx)`，统一兼容默认句柄与事务 `tx`；严禁在 `biz/model` 内直接调用 `dal.Db()` 获取默认连接。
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

### 3. DAL 与配置管理（`biz/dal/` & `conf/`）

- **`biz/dal/`**：负责数据库连接池创建、启动期探活、关闭，并通过包内私有变量配合 `dal.Db()` 暴露默认 `*gorm.DB`（多存储项目可按 `biz/dal/<存储>` 分子包并由 `biz/dal/init.go` 汇总初始化）。资源创建入口（如 `dal.Open`）与默认句柄生命周期管理（`dal.Init` / `dal.Close`）应保持可分离，支持完整关闭后重新初始化，不使用不可重置的进程级 `sync.Once` 限制重复启停。
- **`conf/`**：按环境变量 `GO_ENV`（`dev` / `test` / `online`，默认 `dev`）在启动期统一加载并校验 `conf/<env>/conf.yaml`；仅启动阶段使用的配置可通过 `conf.Load()` 直接传给对应初始化函数，需跨模块共享时通过 `conf.GetConf()` 提供只读访问（避免调用方修改共享切片、映射或指针）；密钥等敏感信息通过环境变量注入，不写入代码库。

---

## 五、日志、并发与工程交付

- **结构化上下文日志**：`main.go` 启动期通过 `logger` 按 `GO_ENV` 初始化默认 `log/slog`（开发环境 `TextHandler`，生产环境 `JSONHandler`），并包装 `ContextHandler` 自动提取 `context.Context` 中的日志属性（如 `request_id`、`user_id`、`session_id`）。拥有 `ctx` 的函数统一调用 `slog.InfoContext`、`slog.WarnContext`、`slog.ErrorContext` 输出结构化键值对，不通过构造函数注入 `*slog.Logger`；业务代码不使用 `fmt.Print*`、标准库 `log` 或无 `Context` 后缀的日志方法。
- **异常保护与异步回调书写**：HTTP 路由挂载全局 Recovery 中间件捕获 `panic` 并记录堆栈（响应未写出时返回脱敏 JSON 错误，已写出响应头则不再写 JSON 响应并直接结束请求）；自建异步 Goroutine、任务执行器或后台 Worker 须在协程入口顶层通过 `defer` 函数直接调用 `recover()`（禁止无效的 `defer recover()`），并用 `slog.ErrorContext` 记录错误与 `debug.Stack()`。可能在提交调用返回后才执行的多行异步回调，应先提取为具名函数或局部变量再提交。
- **优雅停机与异步终态保障**：`main.go` 监听 `SIGINT` / `SIGTERM` 停机信号；收到信号后先通过带超时的 `httpServer.Shutdown` 停止接收新请求并排空在途请求，随后停止后台任务执行器或 `biz/worker` 接收新任务，按业务约定等待或取消已接受任务，完成必要的终态持久化后再关闭 `biz/dal` 数据库连接等底层资源。任务提交与停止接收之间须有明确的并发互斥边界；业务数据已落库但任务未成功受理时须立即执行失败处理或具备恢复机制；后台任务取消后的必要清理与终态写入须使用独立且有明确超时的非取消 `Context`；超时或强制关闭路径同样不得提前释放仍被在途任务使用的底层资源。
- **构建与测试隔离**：使用标准 `go build` 构建交付；路由与协议层测试使用标准库 `net/http/httptest`，业务逻辑测试可直接调用 `NewXxxService(ctx).Run(&input)`。使用 `dal.Db()` 等进程级默认基础设施句柄的集成测试须串行独占对应生命周期并在结束后完整关闭，禁止在并行测试中并发替换共享句柄，也禁止通过改写包级变量或包级函数变量实现测试替身；独立单元测试优先将依赖作为内部函数参数显式传入（如向 `biz/model` 或内部辅助函数传入独立测试数据库）、使用 HTTP/外部命令测试替身，或在实际外部副作用边界定义最小接口隔离依赖。
