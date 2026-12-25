# 前端开发规范

> 维护约定：只有用户明确指定修改本文件时才允许更新。功能开发、重构或文档整理不构成主动修改本文件的授权。

## 一、架构与目录约定

### 1. 核心架构原则

- **基础技术栈**：使用 React + TypeScript（Strict）+ Vite 构建纯静态单页应用（SPA），包管理器使用 `pnpm`，不引入 SSR 或额外服务端运行时。
- **状态与样式选型**：服务端状态使用 TanStack Query，路由使用 React Router，样式使用 Tailwind CSS，跨组件纯客户端 UI 状态按需引入 Zustand。
- **单向分层依赖**：依赖方向固定为 `app -> features -> shared（components / hooks / lib / types / utils / config）`，下层不反向引用上层。
- **服务端唯一数据源**：后端持久化存储是业务实体的唯一权威来源；前端仅维护服务端缓存与视图投影，不将服务端业务数据复制到本地全局 Store。
- **启动期快速失败**：前端环境变量统一在 `src/config/env.ts` 集中读取与校验，缺失或格式错误在应用挂载前直接抛错终止启动，业务代码中不直接读取 `import.meta.env`。

### 2. 标准目录结构

前端工程置于仓库根目录下的 `web/` 目录，与后端代码物理隔离：

```text
web/
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts                  # 配置 @/* 路径别名与 /api 本地开发代理
└── src/
    ├── main.tsx                    # 启动入口：执行环境变量校验并挂载根组件
    ├── app/                        # 应用组装层（全局 Provider、路由表、页面级组件拼装）
    │   ├── provider.tsx
    │   ├── router.tsx
    │   └── pages/order-page.tsx
    ├── features/                   # 业务特性层（按领域划分，内部子目录按需创建）
    │   └── order/
    │       ├── api/                # Query Key、Input/Output 类型、请求与 Query/Mutation Hooks
    │       ├── components/         # 本特性业务组件
    │       └── hooks/              # 本特性专用交互 Hooks（按需创建）
    ├── components/                 # 无业务语义的通用基础 UI 组件
    ├── lib/                        # 基础实例封装（http-client.ts、query-client.ts 等）
    ├── hooks/                      # 跨模块通用纯技术 Hooks（按需创建）
    ├── types/                      # 跨特性共享的协议契约与基础领域类型
    ├── config/env.ts               # 环境变量唯一读取与校验出口
    └── utils/                      # 无副作用纯工具函数
```

### 3. 模块调用边界

- **特性间解耦**：`features/<模块>` 兄弟目录之间不直接互相导入；跨特性协同统一在 `app/pages/` 页面层组合完成，共用领域类型下沉至 `src/types/`。
- **直接路径导入**：不创建仅做汇总重导出的 `index.ts`，统一按 `@/...` 具体文件路径导入。
- **统一网络出口**：组件与业务 Hook 不直接调用 `fetch` / `EventSource` 或手写拼接 `/api/v1/...` 路径；接口请求统一封装在 `features/<模块>/api/` 下并委托给 `src/lib/`。

---

## 二、接口与响应规范

### 1. 路由与出入参契约

- 接口仅使用 `GET`（查询）与 `POST`（新增、修改、删除及动作触发）。
- API 路径统一为 `/api/v1/<模块>/<动作>` 静态路径，不在 API URL 中拼接 `:id` 路径参数；前端页面路由可使用路径参数，请求时映射为 Query 或 Body 字段。
- 接口出入参类型统一以 `Input` 和 `Output` 结尾，不混用 `Req`、`Request`、`Resp`、`Params`、`Dto`。
- DTO 属性名保持与后端 JSON 一致的 `snake_case`，不在网络层配置深层自动转驼峰拦截器；其余前端标识符遵循 `AGENTS.md` 的驼峰与缩写规范（如 `orderId`、`ApiError`）。
- 业务实体标识与后端契约对齐，统一使用业务唯一标识 `xxx_id`（如 `user_id`、`order_id`、`session_id`），不依赖或传输数据库单表自增主键 `id`。
- 整数字段按业务取值范围固定类型：取值处于 `[Number.MIN_SAFE_INTEGER, Number.MAX_SAFE_INTEGER]`（$[-(2^{53}-1), 2^{53}-1]$）内的数值（如数量、分页、以分为单位的金额等）使用 `number`，可能超出该区间的 64 位整数（如雪花 ID）前后端统一使用 `string`；不对任何 ID 执行按位运算。

### 2. 统一响应解包与类型边界

- 后端业务接口统一返回 HTTP `200` + `{ code, message, data }`：`code === 0` 为成功且 `data` 必为非空值（无业务字段时为 `{}`），`code !== 0` 为业务错误且不携带 `data`。
- `src/lib/http-client.ts` 在运行时校验 HTTP `2xx` 状态与顶层信封结构：当 HTTP 非 `2xx`、信封结构非法、`code !== 0`，或 `code === 0` 但 `data` 为 `undefined` / `null` 时，统一抛出 `ApiError`。
- 校验通过后，`http-client` 作为同仓受控后端接口的唯一协议类型转换边界，将非空 `data` 按声明的 `TOutput` 返回给调用方：

```ts
// src/lib/http-client.ts（对外调用契约）
export interface ApiResponse<TData> {
  code: number;
  message: string;
  data?: TData;
}

export declare class ApiError extends Error {
  readonly code: number;
  readonly httpStatus: number;
  constructor(code: number, message: string, httpStatus: number);
}

export declare function httpGet<TOutput>(
  path: string,
  query?: Record<string, string | number | boolean | undefined>,
  signal?: AbortSignal,
): Promise<TOutput>;

export declare function httpPost<TOutput>(
  path: string,
  body?: unknown,
  signal?: AbortSignal,
): Promise<TOutput>;
```

---

## 三、分层职责与标准写法

### 1. 状态分类（`app/` & `features/`）

- **服务端缓存状态（TanStack Query）**：管理所有后端业务数据，每个模块通过 `xxxKeys` 工厂集中维护层级化 `queryKey`。
- **URL 导航状态（React Router）**：承载当前选中资源标识、分页与筛选参数，保证刷新与前进后退可恢复上下文。
- **局部交互与输入状态（`useState` / `useReducer`）**：管理未提交输入与局部开关；异步提交进行中需禁用重复触发，提交失败时保留用户已输入内容并提示错误，不在请求成功前清空输入。
- **全局纯 UI 状态（Zustand，按需引入）**：仅存放侧边栏折叠、主题等无服务端数据源的纯客户端状态。

### 2. API 与服务端状态层（`features/<模块>/api/`）

接口较少时可按模块聚合，接口较多时推荐按动作拆分为独立文件，就近声明 `XxxInput`、`XxxOutput` 与对应的 Query/Mutation Hook：

```ts
// src/features/order/api/order-keys.ts
import type { ListOrderInput } from '@/features/order/api/list-order';

export const orderKeys = {
  all: ['order'] as const,
  lists: () => [...orderKeys.all, 'list'] as const,
  list: (input: ListOrderInput) => [...orderKeys.lists(), input] as const,
};

// src/features/order/api/list-order.ts
export interface ListOrderInput {
  page: number;
}

export interface ListOrderOutput {
  items: { order_id: string; amount_cent: number; status: string }[];
}

export function useOrderList(input: ListOrderInput) {
  function fetchOrderList({ signal }: { signal: AbortSignal }) {
    return httpGet<ListOrderOutput>('/api/v1/order/list', { page: input.page }, signal);
  }

  return useQuery({ queryKey: orderKeys.list(input), queryFn: fetchOrderList });
}

// src/features/order/api/place-order.ts
export interface PlaceOrderInput {
  amount_cent: number;
  remark?: string;
}

export interface PlaceOrderOutput {
  order_id: string;
}

function postPlaceOrder(input: PlaceOrderInput) {
  return httpPost<PlaceOrderOutput>('/api/v1/order/place', input);
}

export function usePlaceOrder() {
  const queryClient = useQueryClient();

  function handleSuccess() {
    void queryClient.invalidateQueries({ queryKey: orderKeys.lists() });
  }

  return useMutation({ mutationFn: postPlaceOrder, onSuccess: handleSuccess });
}
```

### 3. 流式通信约定（按需引入）

- **增量视图与终态刷新**：流式通道仅用于展示实时增量进度，事件处理保持幂等；收到终态事件或断线恢复后，使对应服务端查询缓存失效并重新拉取持久化数据作为最终结果。
- **传输方式选择**：需要解析建流前 HTTP `200` + JSON 业务错误、携带自定义请求头或发送 `POST` 请求体时，统一在 `src/lib/` 中基于 `fetch` 流封装；原生 `EventSource` 无法读取 JSON 错误响应体，仅用于同源、无自定义请求头且无需解析建流前 JSON 错误详情的简单 `GET` 流。
- **建流前错误解析**：基于 `fetch` 流封装的请求在建流前收到 `application/json` 响应时，按统一响应结构解析并抛出 `ApiError`。
- **建流后异常分类**：流内错误事件按业务执行失败处理；连接意外中断时触发重连或失效查询缓存回源同步状态；客户端主动取消订阅时静默释放资源。
- **生命周期绑定**：流式订阅必须与当前上下文及组件生命周期绑定，在业务上下文切换或组件卸载时立即主动关闭连接，避免旧连接的事件写入当前视图。

---

## 四、类型系统与组件规范

### 1. TypeScript 类型约束

- **编译器基线**：`tsconfig.json` 开启 `strict`、`noUncheckedIndexedAccess`、`verbatimModuleSyntax`、`erasableSyntaxOnly`、`noUnusedLocals`、`noUnusedParameters`。
- **可擦除语法**：不使用 `enum`、`namespace`、构造函数参数属性等会生成额外运行时代码的语法。
- **禁用不安全语法**：禁止使用 `any` 和非空断言 `!`。
- **外部输入校验边界**：除 `http-client` 的受控响应解包边界外，业务代码不得对未知数据直接使用 `as T` 断言；`localStorage`、URL 参数、`JSON.parse` 原始字符串、流式事件帧等非受控输入须先经运行时校验或类型守卫收窄。
- **可辨识联合类型**：互斥业务状态通过判别字段（如 `status`、`type`）建模，使非法状态组合在编译期不可构造：

```ts
export type AsyncActionState<TData> =
  | { status: 'idle' }
  | { status: 'running' }
  | { status: 'succeeded'; data: TData }
  | { status: 'failed'; errorMessage: string };
```

### 2. 组件职责与副作用边界

- **容器与展示分离**：`features/*/components/` 业务容器组件负责衔接 Query/Mutation，纯展示组件通过显式 `Props` 接收数据与回调；`src/components/` 通用基础组件不导入 `features/*` 业务类型或全局 Store。
- **`useEffect` 边界**：`useEffect` 仅用于与外部系统同步（网络流订阅、浏览器 DOM API、定时器），不用于计算派生状态（渲染期间直接计算），也不用于间接响应用户交互（事件处理函数内直接执行）。
- **局部状态重置**：切换上下文需重置组件局部状态时，优先通过 `key` 重置组件实例，不在 `useEffect` 中监听属性变化同步调用 `setState`。
- **错误边界与样式**：根路由及高风险动态内容渲染区挂载 `ErrorBoundary`；样式统一使用 Tailwind CSS，不引入运行时 CSS-in-JS 库或无作用域的全局标签样式。

---

## 五、配置、构建与测试规范

- **环境变量与开发代理**：前端配置统一以 `VITE_` 开头；本地开发通过 `vite.config.ts` 的 `server.proxy` 将 `/api` 代理至后端服务，业务代码不硬编码后端地址或端口。
- **构建交付与日志清理**：业务代码不提交调试用途的 `console.log` 或 `debugger`；生产构建须先通过全量 TypeScript 类型检查，再打包产出 `web/dist/` 静态资源。
- **单元测试（Vitest）**：重点覆盖 `http-client` 的响应信封校验与错误解包、流式数据帧解析、复杂状态派生纯函数；不为无逻辑分支的纯展示组件编写快照测试。
