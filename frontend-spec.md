# 前端开发规范

> 维护约定：只有用户明确指定修改本文件时才允许更新。功能开发、重构或文档整理不构成主动修改本文件的授权。

## 一、架构与目录约定

### 1. 核心架构原则

- **技术栈**：基于 **React + TypeScript（Strict）+ Vite** 构建纯静态单页应用（SPA），包管理器固定使用 `pnpm`；服务端状态采用 **TanStack Query**，路由采用 **React Router**，样式采用 **Tailwind CSS**，跨组件纯 UI 状态按需采用 **Zustand**。不引入 SSR 或额外服务端运行时。
- **单向分层依赖**：严格执行 `app -> features -> shared（components / hooks / lib / types / utils / config）` 单向调用，下层严禁反向引用上层。
- **服务端唯一数据源**：后端持久化存储是业务实体的唯一权威源；前端仅负责服务端缓存与视图映射，严禁将服务端业务实体复制至本地全局 Store 维护状态副本。
- **启动期 Fast-Fail**：所有前端环境变量统一在 `src/config/env.ts` 集中读取与校验，缺失或格式非法在挂载前直接抛错终止启动，禁止在业务代码中散落读取 `import.meta.env`。

### 2. 标准目录结构

前端工程独立置于仓库根目录下的 `web/` 目录，与后端工程物理隔离：

```text
web/
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts                  # 配置 @/* 路径别名与 /api 本地开发代理
└── src/
    ├── main.tsx                    # 启动入口：加载 env 校验并挂载根组件
    ├── app/                        # 应用组装层（全局 Provider、路由配置、页面级模块拼装）
    │   ├── provider.tsx            # QueryClientProvider、ErrorBoundary 等全局包装
    │   ├── router.tsx              # 路由表定义
    │   └── pages/
    │       └── order-page.tsx      # 解析路由参数并组合各 features 组件
    ├── features/                   # 业务特性层（按领域划分，内部子目录按需创建）
    │   └── order/
    │       ├── api/
    │       │   ├── order-keys.ts   # 同模块 Query Key 工厂
    │       │   ├── list-order.ts   # ListOrderInput / ListOrderOutput / useOrderList
    │       │   └── place-order.ts  # PlaceOrderInput / PlaceOrderOutput / usePlaceOrder
    │       ├── components/
    │       │   └── place-order-form.tsx
    │       ├── hooks/              # 作用域限定在本特性的交互逻辑 Hooks
    │       └── types.ts            # 同特性内部共用的子类型
    ├── components/                 # 全局无业务语义的通用基础 UI 组件
    ├── lib/                        # 单实例基建（http-client.ts、sse-client.ts、query-client.ts）
    ├── hooks/                      # 跨模块通用的纯技术 Hooks
    ├── types/                      # 跨特性共享的协议契约与核心领域类型
    ├── config/
    │   └── env.ts                  # 环境变量唯一读取与校验出口
    └── utils/                      # 无副作用纯工具函数
```

### 3. 模块调用边界

- **禁止跨 Feature 直接互引**：`features/<模块>` 兄弟特性间严禁互相直接导入；跨特性协同统一在 `app/pages/` 页面层通过组件组合或回调完成，多模块共用的类型下沉至 `src/types/`。
- **禁止 `index.ts` 桶文件**：严禁创建仅作汇总重导出的 `index.ts`，所有模块统一按 `@/...` 具体文件路径显式导入，避免破坏 Vite Tree-shaking 及引入隐式循环依赖。
- **网络出口唯一**：组件与业务 Hook 严禁裸调浏览器 `fetch` / `EventSource` 或手写拼接 `/api/v1/...` 路径；所有接口调用必须封装在 `features/<模块>/api/` 下，底层统一委托给 `src/lib/`。

---

## 二、接口与响应规范

### 1. 路由、方法与字段契约（咬合 `backend-spec.md`）

- **HTTP 方法与路径**：仅使用 `GET`（查询）与 `POST`（新增、修改、删除及动作触发）；后端接口路径统一为 `/api/v1/<模块>/<动作>` 纯静态路径（如 `/api/v1/order/list`、`/api/v1/order/place`），**严禁在 API URL 中拼接 `:id` 路径参数**（前端页面路由可使用路径参数，调接口时映射为 Query 或 Body 参数）。
- **DTO 命名与 `snake_case` 边界**：接口出入参类型固定以 `Input` 和 `Output` 结尾（禁止混用 `Req`、`Request`、`Resp`、`Params`、`Dto`）；DTO 属性名保持与后端一致的 `snake_case`，**严禁在网络层配置递归自动转驼峰拦截器**（防止篡改动态字典或原始 JSON 载荷）。其余前端标识符遵循 `AGENTS.md` 驼峰与缩写规范（如 `orderNo`、`ApiError`）。
- **主键精度约束**：数据库 `BIGINT` 标识在 `Number.MAX_SAFE_INTEGER` 范围内使用 `number`；超出或可能超出安全整数范围的标识统一使用 `string`，严禁对任何 ID 执行按位运算。

### 2. 统一响应解包与 `ApiError`

后端业务错误固定返回 HTTP `200` + `{ code, message, data }`（`code === 0` 为成功，`code !== 0` 为业务 `ErrNo`）。`src/lib/http-client.ts` 必须同时拦截 HTTP 非 2xx 与 `code !== 0` 并抛出 `ApiError`，防止 TanStack Query 将业务错误误判为成功：

```ts
// src/lib/http-client.ts
export interface ApiResponse<TData> {
  code: number;
  message: string;
  data?: TData;
}

export class ApiError extends Error {
  readonly code: number;
  readonly httpStatus: number;

  constructor(code: number, message: string, httpStatus: number) {
    super(message);
    this.name = 'ApiError';
    this.code = code;
    this.httpStatus = httpStatus;
  }
}

function isApiResponse(val: unknown): val is ApiResponse<unknown> {
  return typeof val === 'object' && val !== null && 'code' in val && typeof val.code === 'number';
}

export async function unwrapApiResponse<TOutput>(resp: Response): Promise<TOutput> {
  const raw: unknown = await resp.json().catch(() => null);
  if (!isApiResponse(raw)) {
    throw new ApiError(resp.status, resp.statusText || '响应格式异常', resp.status);
  }
  if (!resp.ok || raw.code !== 0) {
    throw new ApiError(raw.code || resp.status, raw.message || '请求失败', resp.status);
  }
  return raw.data as TOutput;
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

## 三、核心链路各层规范

### 1. 状态归属与页面组装层（`app/`）

按数据性质严格归入四类状态容器，禁止混放：
- **服务端缓存状态（TanStack Query）**：承接所有后端业务数据，同模块通过 `xxxKeys` 工厂集中维护层级化 `queryKey`。
- **URL 导航状态（React Router）**：承载当前选中资源标识、分页与筛选参数，确保刷新与前进后退可完整恢复上下文。
- **局部交互与表单状态（`useState` / `useReducer`）**：收敛未提交输入与局部开关；异步提交失败时不得清空用户已输入内容，提交进行中必须禁用重复触发。
- **全局纯 UI 状态（Zustand，按需引入）**：仅存放侧边栏折叠、主题、全局通知队列等无服务端权威源的纯客户端状态。

```tsx
// src/app/pages/order-page.tsx
import { useSearchParams } from 'react-router';
import { OrderList } from '@/features/order/components/order-list';
import { PlaceOrderForm } from '@/features/order/components/place-order-form';

export function OrderPage() {
  const [searchParams] = useSearchParams();
  const page = Number(searchParams.get('page') ?? '1') || 1;

  return (
    <main>
      <PlaceOrderForm />
      <OrderList page={page} />
    </main>
  );
}
```

### 2. API 声明与服务端状态层（`features/<模块>/api/`）

按「一接口一文件」就近定义 `XxxInput`、`XxxOutput`、请求函数与 Hook；遵循 `AGENTS.md` 约束，先提取具名函数，不在 `useQuery` / `useMutation` 调用参数中嵌套多行匿名函数：

```ts
// src/features/order/api/order-keys.ts
export const orderKeys = {
  all: ['order'] as const,
  lists: () => [...orderKeys.all, 'list'] as const,
  list: (page: number) => [...orderKeys.lists(), { page }] as const,
};

// src/features/order/api/list-order.ts
export interface ListOrderInput {
  page: number;
}

export interface ListOrderOutput {
  items: { order_no: string; order_state: string }[];
}

export function orderListQueryOptions(page: number) {
  function fetchList({ signal }: { signal: AbortSignal }) {
    return httpGet<ListOrderOutput>('/api/v1/order/list', { page }, signal);
  }
  return queryOptions({ queryKey: orderKeys.list(page), queryFn: fetchList });
}

export function useOrderList(page: number) {
  return useQuery(orderListQueryOptions(page));
}

// src/features/order/api/place-order.ts
export interface PlaceOrderInput {
  product_id: number;
  quantity: number;
}

export interface PlaceOrderOutput {
  order_no: string;
}

export function usePlaceOrder() {
  const queryClient = useQueryClient();
  function handleSuccess() {
    void queryClient.invalidateQueries({ queryKey: orderKeys.lists() });
  }
  return useMutation({
    mutationFn: (input: PlaceOrderInput) => httpPost<PlaceOrderOutput>('/api/v1/order/place', input),
    onSuccess: handleSuccess,
  });
}
```

### 3. 流式通信层（`src/lib/sse-client.ts`）

- **统一流式客户端封装**：禁用不支持自定义请求头与统一错误解包的裸 `EventSource`，统一在 `src/lib/sse-client.ts` 基于 `fetch` 流封装；当后端前置校验失败直接返回 HTTP `200` + `application/json` 错误包络时，必须复用 `unwrapApiResponse` 抛出 `ApiError`。
- **增量预览与终态收敛**：流式通道仅作为实时增量视图，事件处理需保持幂等；当流到达终态事件或断线恢复后，必须调用 `queryClient.invalidateQueries` 重新拉取服务端持久化数据作为最终权威状态。
- **生命周期强绑定**：流式订阅必须绑定 `AbortController`，在业务上下文切换或组件卸载时立即调用 `abort()` 释放连接，严禁跨上下文串流。

---

## 四、类型系统与组件规范

### 1. TypeScript 严格约束与非法状态消除

- **编译器基线**：`tsconfig.json` 强制开启 `strict`、`noUncheckedIndexedAccess`、`verbatimModuleSyntax`、`erasableSyntaxOnly`、`noUnusedLocals`、`noUnusedParameters`。
- **禁用逃生舱与非可擦除语法**：严禁使用 `any`、非空断言 `!` 及对未知外部数据的直接 `as T` 强转；禁止使用 `enum`、`namespace`、构造函数参数属性等会生成额外运行时代码的语法。
- **可辨识联合类型**：互斥业务状态必须通过判别字段（如 `status` / `type`）建模，使非法状态组合在编译期不可构造：

```ts
export type AsyncActionState<TData> =
  | { status: 'idle' }
  | { status: 'running' }
  | { status: 'succeeded'; data: TData }
  | { status: 'failed'; errorMessage: string };
```

### 2. 组件职责与副作用边界

- **组件解耦**：`features/*/components/` 业务容器组件负责衔接 Query/Mutation，纯展示组件通过显式 `Props` 接收数据与回调；`src/components/` 通用组件不得导入任何 `features/*` 业务类型或全局 Store。
- **严控 `useEffect`**：`useEffect` **仅允许用于与外部系统同步**（网络流订阅、浏览器 DOM API、定时器）；**严禁**用于计算派生状态（渲染期直接计算）或间接响应用户交互事件（事件处理函数内直接执行）。跨上下文需重置局部状态时，优先通过组件 `key` 重置实例，禁止在 `useEffect` 中监听属性变化同步调用 `setState`。
- **错误边界与样式约定**：根路由及高风险动态渲染区分别挂载 `ErrorBoundary`；样式统一使用 Tailwind CSS 原子类，禁止引入运行时 CSS-in-JS 库或无作用域的全局标签样式。

```tsx
// src/features/order/components/place-order-form.tsx
import { type FormEvent, useState } from 'react';
import { usePlaceOrder } from '@/features/order/api/place-order';

export function PlaceOrderForm() {
  const [quantity, setQuantity] = useState('1');
  const placeMutation = usePlaceOrder();
  const parsedQty = Number(quantity);
  const canSubmit = Number.isInteger(parsedQty) && parsedQty > 0 && !placeMutation.isPending;

  function resetForm() {
    setQuantity('1');
  }

  function handleSubmit(event: FormEvent<HTMLFormElement>) {
    event.preventDefault();
    if (!canSubmit) {
      return;
    }
    const input = { product_id: 1001, quantity: parsedQty };
    placeMutation.mutate(input, { onSuccess: resetForm });
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        value={quantity}
        onChange={(e) => setQuantity(e.target.value)}
        disabled={placeMutation.isPending}
      />
      {placeMutation.error ? <p role="alert">{placeMutation.error.message}</p> : null}
      <button type="submit" disabled={!canSubmit}>
        {placeMutation.isPending ? '提交中...' : '下单'}
      </button>
    </form>
  );
}
```

---

## 五、配置、构建与测试规范

- **环境变量与本地联调**：前端配置统一以 `VITE_` 开头且仅在 `src/config/env.ts` 读取导出；本地开发通过 `vite.config.ts` 的 `server.proxy` 将 `/api` 同源代理至后端服务，业务代码严禁硬编码后端主机地址或端口。
- **日志与静态交付**：业务代码禁止提交调试用途的 `console.log` / `debugger`；生产构建固定执行 `tsc -b && vite build`，全量类型检查通过后产出 `web/dist/` 纯静态资源交付托管。
- **单元测试（Vitest）**：遵循够用且聚焦风险原则，重点测试 `http-client` 的业务 `ErrNo` 解包、流式客户端的帧解析与错误回退、复杂状态派生纯函数；不为无逻辑分支的纯展示组件堆砌快照测试。
