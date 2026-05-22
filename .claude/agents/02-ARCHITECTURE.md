# 02 — Architecture du projet AdForge

> Architecture hexagonale stricte (Ports & Adapters) appliquée **du frontend au backend**, en passant par les workers. Inversion de dépendance partout, zéro couplage avec un framework HTTP particulier dans le domaine. **Drizzle ORM** comme couche d'accès aux données.

---

## Sommaire

1. [Vue d'ensemble](#1-vue-densemble)
2. [Monorepo Turborepo + pnpm](#2-monorepo-turborepo--pnpm)
3. [Frontend — React + Vite + RTK (hexagonal)](#3-frontend--react--vite--rtk-hexagonal)
4. [Backend — NestJS + Drizzle ORM](#4-backend--nestjs--drizzle-orm)
5. [Schema Drizzle complet](#5-schema-drizzle-complet)
6. [Workers (WhatsApp / Publisher / Higgsfield)](#6-workers-whatsapp--publisher--higgsfield)
7. [Sidebar avec menus déroulants](#7-sidebar-avec-menus-déroulants)
8. [Flux end-to-end](#8-flux-end-to-end)
9. [Diagramme d'architecture](#9-diagramme-darchitecture)

---

## 1. Vue d'ensemble

### Principes architecturaux

1. **Hexagonale partout** : le domaine ne connaît jamais HTTP, ORM, framework UI. Il définit des **ports** (interfaces TypeScript) ; les **adapters** vivent dans `infra/`.
2. **Inversion de dépendance HTTP** : le frontend a un `HttpProvider` injecté dans tous les gateways. Pas de `fetch`/`axios` direct dans les composants ou usecases.
3. **Multi-tenant strict** : chaque requête backend porte un `workspaceId` validé par middleware. Aucune query Drizzle sans scope `workspaceId`.
4. **RBAC + ABAC** : `@Roles()` decorator pour rôles, **CASL** pour règles fines basées sur attributs.
5. **Async-first** : tout ce qui dépasse 200 ms passe par BullMQ.
6. **Type-safe end-to-end** : `packages/shared-zod` partage les schémas Zod entre FE/BE/workers ; Drizzle infère les types à partir du schema.

---

## 2. Monorepo Turborepo + pnpm

```
adforge/
├── apps/
│   ├── web/                  # React + Vite (port 5173)
│   ├── api/                  # NestJS (port 3000)
│   ├── worker-whatsapp/      # Baileys Node.js (port 3001 health)
│   ├── worker-publisher/     # BullMQ consumer Meta/TikTok
│   └── worker-higgsfield/    # Polling jobs Higgsfield
│
├── packages/
│   ├── shared-types/         # DTOs, enums, types domaine
│   ├── shared-zod/           # Schémas Zod réutilisables
│   ├── shared-config/        # tsconfig, eslint, prettier
│   ├── ui-kit/               # Composants React partagés
│   └── db/                   # Drizzle schema + migrations (partagé api + workers)
│
├── infra/
│   ├── docker/
│   │   ├── web.Dockerfile
│   │   ├── api.Dockerfile
│   │   └── worker.Dockerfile
│   ├── docker-compose.yml          # Dev
│   ├── docker-compose.prod.yml     # Prod
│   ├── traefik/
│   └── nginx/
│
├── docs/
├── .github/workflows/
├── turbo.json
├── pnpm-workspace.yaml
└── package.json
```

### pnpm-workspace.yaml
```yaml
packages:
  - 'apps/*'
  - 'packages/*'
```

### turbo.json
```json
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**", "build/**"]
    },
    "dev": { "cache": false, "persistent": true },
    "lint": {},
    "test": { "dependsOn": ["^build"] },
    "typecheck": { "dependsOn": ["^build"] },
    "db:generate": { "cache": false },
    "db:migrate": { "cache": false }
  }
}
```

---

## 3. Frontend — React + Vite + RTK (hexagonal)

### 3.1 Structure d'une feature (hexagonale stricte)

> Inspirée de `Patojoel/tdHttpClient` + des conventions de tes préférences.

```
apps/web/src/features/<feature>/
├── models/                                # Types domaine (pures TS)
│   ├── <Feature>.ts                       # Ex: Product, VideoJob, Contact
│   └── index.ts
│
├── gateway/                               # PORTS (interfaces TS)
│   ├── <Feature>Gateway.ts                # Contrat
│   └── index.ts
│
├── infra/                                 # ADAPTERS
│   ├── repo/
│   │   └── Http<Feature>Gateway.ts        # extends HttpProvider — adapter HTTP
│   ├── routes/
│   │   └── <feature>Routes.tsx            # React Router définitions
│   ├── ui/
│   │   ├── pages/
│   │   │   ├── <Feature>ListPage.tsx
│   │   │   ├── <Feature>DetailPage.tsx
│   │   │   └── <Feature>EditPage.tsx
│   │   ├── components/
│   │   │   ├── <Feature>Table.tsx
│   │   │   ├── <Feature>Form.tsx
│   │   │   └── <Feature>Card.tsx
│   │   └── hooks/
│   │       └── use<Feature>.ts            # Hook (sélecteurs + dispatch)
│   └── validation/
│       └── <feature>Schema.ts             # Zod schemas
│
├── slices/                                # State Redux
│   ├── <feature>Slice.ts                  # createEntityAdapter + reducers
│   ├── <feature>Selectors.ts              # Selectors dédiés (jamais inline)
│   └── index.ts
│
├── usecases/                              # Application layer
│   ├── list<Feature>s/
│   │   ├── list<Feature>s.usecase.ts      # createAppAsyncThunk
│   │   ├── list<Feature>s.command.ts      # Type input
│   │   └── list<Feature>s.response.ts     # Type output
│   ├── get<Feature>ById/
│   ├── create<Feature>/
│   ├── update<Feature>/
│   └── delete<Feature>/
│
└── listeners/                             # Side-effects (RTK listener middleware)
    └── <feature>Listeners.ts
```

### 3.2 Inversion de dépendance HTTP — le `HttpProvider`

```ts
// apps/web/src/core/http/HttpProvider.ts
export interface HttpRequestConfig {
  method: 'GET' | 'POST' | 'PUT' | 'PATCH' | 'DELETE'
  url: string
  body?: unknown
  headers?: Record<string, string>
  params?: Record<string, string | number | boolean>
  signal?: AbortSignal
  isFormData?: boolean
  responseType?: 'json' | 'blob' | 'text'
}

export interface HttpResponse<T> {
  data: T
  status: number
  headers: Headers
}

export interface HttpProvider {
  request<T>(config: HttpRequestConfig): Promise<HttpResponse<T>>
  get<T>(url: string, config?: Omit<HttpRequestConfig, 'method' | 'url'>): Promise<T>
  post<T>(url: string, body?: unknown, config?: Omit<HttpRequestConfig, 'method' | 'url' | 'body'>): Promise<T>
  put<T>(url: string, body?: unknown, config?: Omit<HttpRequestConfig, 'method' | 'url' | 'body'>): Promise<T>
  patch<T>(url: string, body?: unknown, config?: Omit<HttpRequestConfig, 'method' | 'url' | 'body'>): Promise<T>
  delete<T>(url: string, config?: Omit<HttpRequestConfig, 'method' | 'url'>): Promise<T>
}
```

### 3.3 Implémentation Fetch (Adapter)

```ts
// apps/web/src/core/http/FetchHttpProvider.ts
import type { HttpProvider, HttpRequestConfig, HttpResponse } from './HttpProvider'

export class FetchHttpProvider implements HttpProvider {
  constructor(
    private readonly baseUrl: string,
    private readonly getAccessToken: () => string | null,
    private readonly onUnauthorized: () => void,
    private readonly getWorkspaceId: () => string | null,
  ) {}

  async request<T>(config: HttpRequestConfig): Promise<HttpResponse<T>> {
    const url = this.buildUrl(config.url, config.params)
    const headers = new Headers(config.headers)

    if (!config.isFormData && config.body !== undefined) {
      headers.set('Content-Type', 'application/json')
    }

    const token = this.getAccessToken()
    if (token) headers.set('Authorization', `Bearer ${token}`)

    const workspaceId = this.getWorkspaceId()
    if (workspaceId) headers.set('X-Workspace-Id', workspaceId)

    const res = await fetch(url, {
      method: config.method,
      headers,
      credentials: 'include',
      body: this.serializeBody(config),
      signal: config.signal,
    })

    if (res.status === 401) {
      this.onUnauthorized()
      throw new HttpError(401, 'Unauthorized')
    }

    if (!res.ok) {
      const errorBody = await this.safeJson(res)
      throw new HttpError(res.status, (errorBody as { message?: string } | null)?.message ?? res.statusText, errorBody)
    }

    const data = (config.responseType === 'blob'
      ? await res.blob()
      : config.responseType === 'text'
      ? await res.text()
      : await this.safeJson(res)) as T

    return { data, status: res.status, headers: res.headers }
  }

  get = <T>(url: string, config?: Omit<HttpRequestConfig, 'method' | 'url'>) =>
    this.request<T>({ ...config, method: 'GET', url }).then((r) => r.data)

  post = <T>(url: string, body?: unknown, config?: Omit<HttpRequestConfig, 'method' | 'url' | 'body'>) =>
    this.request<T>({ ...config, method: 'POST', url, body }).then((r) => r.data)

  put = <T>(url: string, body?: unknown, config?: Omit<HttpRequestConfig, 'method' | 'url' | 'body'>) =>
    this.request<T>({ ...config, method: 'PUT', url, body }).then((r) => r.data)

  patch = <T>(url: string, body?: unknown, config?: Omit<HttpRequestConfig, 'method' | 'url' | 'body'>) =>
    this.request<T>({ ...config, method: 'PATCH', url, body }).then((r) => r.data)

  delete = <T>(url: string, config?: Omit<HttpRequestConfig, 'method' | 'url'>) =>
    this.request<T>({ ...config, method: 'DELETE', url }).then((r) => r.data)

  private buildUrl(path: string, params?: Record<string, string | number | boolean>): string {
    const url = new URL(path.startsWith('http') ? path : `${this.baseUrl}${path}`)
    if (params) {
      for (const [k, v] of Object.entries(params)) {
        if (v !== undefined && v !== null) url.searchParams.append(k, String(v))
      }
    }
    return url.toString()
  }

  private serializeBody(config: HttpRequestConfig): BodyInit | null | undefined {
    if (config.body === undefined) return undefined
    if (config.isFormData) return config.body as FormData
    return JSON.stringify(config.body)
  }

  private async safeJson(res: Response): Promise<unknown> {
    try { return await res.json() } catch { return null }
  }
}

export class HttpError extends Error {
  constructor(public readonly status: number, message: string, public readonly body?: unknown) {
    super(message)
    this.name = 'HttpError'
  }
}
```

### 3.4 Le Gateway / Port

```ts
// apps/web/src/features/product/gateway/ProductGateway.ts
import type { Product } from '../models/Product'
import type { CreateProductCommand } from '../usecases/createProduct/createProduct.command'
import type { UpdateProductCommand } from '../usecases/updateProduct/updateProduct.command'
import type { ListProductsCommand } from '../usecases/listProducts/listProducts.command'
import type { Paginated } from '@/core/models/Paginated'

export interface ProductGateway {
  list(query: ListProductsCommand): Promise<Paginated<Product>>
  getById(id: string): Promise<Product>
  create(payload: CreateProductCommand): Promise<Product>
  update(id: string, payload: UpdateProductCommand): Promise<Product>
  delete(id: string): Promise<void>
}
```

### 3.5 L'Adapter HTTP (Repository)

```ts
// apps/web/src/features/product/infra/repo/HttpProductGateway.ts
import type { ProductGateway } from '../../gateway/ProductGateway'
import type { HttpProvider } from '@/core/http/HttpProvider'
import type { Product } from '../../models/Product'
import type { Paginated } from '@/core/models/Paginated'
import type { ListProductsCommand } from '../../usecases/listProducts/listProducts.command'
import type { CreateProductCommand } from '../../usecases/createProduct/createProduct.command'
import type { UpdateProductCommand } from '../../usecases/updateProduct/updateProduct.command'
import { toCamelCase } from '@/core/utils/caseTransform'

interface ApiProductDTO {
  id: string
  workspace_id: string
  name: string
  description: string
  price_cents: number
  currency: string
  image_urls: string[]
  created_at: string
  updated_at: string
}

export class HttpProductGateway implements ProductGateway {
  private readonly basePath = '/products'

  constructor(private readonly http: HttpProvider) {}

  async list(query: ListProductsCommand): Promise<Paginated<Product>> {
    const res = await this.http.get<{ data: ApiProductDTO[]; total: number; page: number }>(
      this.basePath,
      { params: { page: query.page, limit: query.limit, search: query.search ?? '' } },
    )
    return {
      items: res.data.map((p) => toCamelCase<Product>(p)),
      total: res.total,
      page: res.page,
    }
  }

  async getById(id: string): Promise<Product> {
    const dto = await this.http.get<ApiProductDTO>(`${this.basePath}/${id}`)
    return toCamelCase<Product>(dto)
  }

  async create(payload: CreateProductCommand): Promise<Product> {
    const dto = await this.http.post<ApiProductDTO>(this.basePath, payload)
    return toCamelCase<Product>(dto)
  }

  async update(id: string, payload: UpdateProductCommand): Promise<Product> {
    const dto = await this.http.patch<ApiProductDTO>(`${this.basePath}/${id}`, payload)
    return toCamelCase<Product>(dto)
  }

  async delete(id: string): Promise<void> {
    await this.http.delete<void>(`${this.basePath}/${id}`)
  }
}
```

### 3.6 Injection des dépendances — `extraArgument`

```ts
// apps/web/src/config/extraArgument.ts
import { FetchHttpProvider } from '@/core/http/FetchHttpProvider'
import { HttpProductGateway } from '@/features/product/infra/repo/HttpProductGateway'
import { HttpVideoGateway } from '@/features/video/infra/repo/HttpVideoGateway'
import { HttpWhatsAppGateway } from '@/features/whatsapp/infra/repo/HttpWhatsAppGateway'
import { HttpSocialAccountGateway } from '@/features/social/infra/repo/HttpSocialAccountGateway'
import { HttpSubscriptionGateway } from '@/features/subscription/infra/repo/HttpSubscriptionGateway'
import { getAccessToken, clearSession, getActiveWorkspaceId } from '@/features/auth/infra/tokenStorage'
import type { ProductGateway } from '@/features/product/gateway/ProductGateway'
import type { VideoGateway } from '@/features/video/gateway/VideoGateway'
import type { WhatsAppGateway } from '@/features/whatsapp/gateway/WhatsAppGateway'
import type { SocialAccountGateway } from '@/features/social/gateway/SocialAccountGateway'
import type { SubscriptionGateway } from '@/features/subscription/gateway/SubscriptionGateway'

const http = new FetchHttpProvider(
  import.meta.env.VITE_API_URL,
  getAccessToken,
  () => { clearSession(); window.location.href = '/login' },
  getActiveWorkspaceId,
)

export interface Dependencies {
  productGateway: ProductGateway
  videoGateway: VideoGateway
  whatsappGateway: WhatsAppGateway
  socialAccountGateway: SocialAccountGateway
  subscriptionGateway: SubscriptionGateway
}

export const extraArgument: Dependencies = {
  productGateway: new HttpProductGateway(http),
  videoGateway: new HttpVideoGateway(http),
  whatsappGateway: new HttpWhatsAppGateway(http),
  socialAccountGateway: new HttpSocialAccountGateway(http),
  subscriptionGateway: new HttpSubscriptionGateway(http),
}
```

### 3.7 createAppAsyncThunk typé

```ts
// apps/web/src/config/createAppAsyncThunk.ts
import { createAsyncThunk } from '@reduxjs/toolkit'
import type { RootState, AppDispatch } from './store'
import type { Dependencies } from './extraArgument'

export const createAppAsyncThunk = createAsyncThunk.withTypes<{
  state: RootState
  dispatch: AppDispatch
  extra: Dependencies
  rejectValue: { message: string; status?: number }
}>()
```

### 3.8 Use cases — Command / Response / Async triplet

```ts
// apps/web/src/features/product/usecases/listProducts/listProducts.command.ts
export interface ListProductsCommand {
  page: number
  limit: number
  search?: string
}

// listProducts.response.ts
import type { Product } from '../../models/Product'
export interface ListProductsResponse {
  items: Product[]
  total: number
  page: number
}

// listProducts.usecase.ts
import { createAppAsyncThunk } from '@/config/createAppAsyncThunk'
import type { ListProductsCommand } from './listProducts.command'
import type { ListProductsResponse } from './listProducts.response'

export const listProducts = createAppAsyncThunk<ListProductsResponse, ListProductsCommand>(
  'products/list',
  async (command, { extra, rejectWithValue }) => {
    try {
      const result = await extra.productGateway.list(command)
      return { items: result.items, total: result.total, page: result.page }
    } catch (err) {
      if (err instanceof Error) return rejectWithValue({ message: err.message })
      return rejectWithValue({ message: 'Unknown error' })
    }
  },
)
```

### 3.9 Slice avec Entity Adapter + `currentId`

```ts
// apps/web/src/features/product/slices/productSlice.ts
import { createEntityAdapter, createSlice, PayloadAction } from '@reduxjs/toolkit'
import type { Product } from '../models/Product'
import { listProducts } from '../usecases/listProducts/listProducts.usecase'
import { getProductById } from '../usecases/getProductById/getProductById.usecase'
import { createProduct } from '../usecases/createProduct/createProduct.usecase'
import { updateProduct } from '../usecases/updateProduct/updateProduct.usecase'
import { deleteProduct } from '../usecases/deleteProduct/deleteProduct.usecase'

export const productsAdapter = createEntityAdapter<Product>({
  sortComparer: (a, b) => b.createdAt.localeCompare(a.createdAt),
})

interface ProductState {
  currentId: string | null
  total: number
  page: number
  loading: boolean
  error: string | null
}

const initialState = productsAdapter.getInitialState<ProductState>({
  currentId: null,
  total: 0,
  page: 1,
  loading: false,
  error: null,
})

const productSlice = createSlice({
  name: 'products',
  initialState,
  reducers: {
    setCurrentProductId: (state, action: PayloadAction<string | null>) => {
      state.currentId = action.payload
    },
    clearCurrentProduct: (state) => { state.currentId = null },
    productAddedLocal: productsAdapter.addOne,
    productUpdatedLocal: productsAdapter.updateOne,
    productRemovedLocal: productsAdapter.removeOne,
  },
  extraReducers: (builder) => {
    builder
      .addCase(listProducts.pending, (state) => {
        state.loading = true; state.error = null
      })
      .addCase(listProducts.fulfilled, (state, action) => {
        state.loading = false
        productsAdapter.setAll(state, action.payload.items)
        state.total = action.payload.total
        state.page = action.payload.page
      })
      .addCase(listProducts.rejected, (state, action) => {
        state.loading = false
        state.error = action.payload?.message ?? 'Failed to load'
      })
      .addCase(getProductById.fulfilled, (state, action) => {
        productsAdapter.upsertOne(state, action.payload)
        state.currentId = action.payload.id
      })
      .addCase(createProduct.fulfilled, (state, action) => {
        productsAdapter.addOne(state, action.payload)
        state.currentId = action.payload.id
      })
      .addCase(updateProduct.fulfilled, (state, action) => {
        productsAdapter.upsertOne(state, action.payload)
      })
      .addCase(deleteProduct.fulfilled, (state, action) => {
        productsAdapter.removeOne(state, action.payload)
        if (state.currentId === action.payload) state.currentId = null
      })
  },
})

export const {
  setCurrentProductId,
  clearCurrentProduct,
  productAddedLocal,
  productUpdatedLocal,
  productRemovedLocal,
} = productSlice.actions

export const productReducer = productSlice.reducer
```

### 3.10 Selectors dédiés

```ts
// apps/web/src/features/product/slices/productSelectors.ts
import type { RootState } from '@/config/store'
import { productsAdapter } from './productSlice'

const adapterSelectors = productsAdapter.getSelectors<RootState>(
  (state) => state.products,
)

export const selectAllProducts = adapterSelectors.selectAll
export const selectProductById = adapterSelectors.selectById
export const selectProductIds = adapterSelectors.selectIds
export const selectProductsTotal = (state: RootState) => state.products.total
export const selectProductsLoading = (state: RootState) => state.products.loading
export const selectProductsError = (state: RootState) => state.products.error
export const selectCurrentProductId = (state: RootState) => state.products.currentId

export const selectCurrentProduct = (state: RootState) => {
  const id = state.products.currentId
  return id ? adapterSelectors.selectById(state, id) : undefined
}
```

### 3.11 Store global

```ts
// apps/web/src/config/store.ts
import { configureStore } from '@reduxjs/toolkit'
import { extraArgument } from './extraArgument'
import { productReducer } from '@/features/product/slices/productSlice'
import { videoReducer } from '@/features/video/slices/videoSlice'
import { whatsappReducer } from '@/features/whatsapp/slices/whatsappSlice'
import { authReducer } from '@/features/auth/slices/authSlice'
import { socialReducer } from '@/features/social/slices/socialSlice'
import { subscriptionReducer } from '@/features/subscription/slices/subscriptionSlice'
import { uiReducer } from '@/features/ui/slices/uiSlice'
import { listenerMiddleware } from './listenerMiddleware'

export const store = configureStore({
  reducer: {
    auth: authReducer,
    products: productReducer,
    videos: videoReducer,
    whatsapp: whatsappReducer,
    social: socialReducer,
    subscription: subscriptionReducer,
    ui: uiReducer,
  },
  middleware: (getDefault) =>
    getDefault({ thunk: { extraArgument } }).prepend(listenerMiddleware.middleware),
})

export type RootState = ReturnType<typeof store.getState>
export type AppDispatch = typeof store.dispatch
```

### 3.12 Typed hooks

```ts
// apps/web/src/config/hooks.ts
import { useDispatch, useSelector, type TypedUseSelectorHook } from 'react-redux'
import type { RootState, AppDispatch } from './store'

export const useAppDispatch: () => AppDispatch = useDispatch
export const useAppSelector: TypedUseSelectorHook<RootState> = useSelector
```

### 3.13 Composant utilisant le pattern complet

```tsx
// apps/web/src/features/product/infra/ui/pages/ProductListPage.tsx
import { useEffect } from 'react'
import { useAppDispatch, useAppSelector } from '@/config/hooks'
import { listProducts } from '../../../usecases/listProducts/listProducts.usecase'
import { deleteProduct } from '../../../usecases/deleteProduct/deleteProduct.usecase'
import {
  selectAllProducts,
  selectProductsLoading,
  selectProductsTotal,
} from '../../../slices/productSelectors'
import { setCurrentProductId } from '../../../slices/productSlice'
import { useNavigate } from 'react-router-dom'
import { useTranslation } from 'react-i18next'

export const ProductListPage = () => {
  const dispatch = useAppDispatch()
  const navigate = useNavigate()
  const { t } = useTranslation()
  const products = useAppSelector(selectAllProducts)
  const loading = useAppSelector(selectProductsLoading)
  const total = useAppSelector(selectProductsTotal)

  useEffect(() => {
    dispatch(listProducts({ page: 1, limit: 20 }))
  }, [dispatch])

  const handleEdit = (id: string) => {
    dispatch(setCurrentProductId(id))
    navigate(`/products/${id}/edit`)
  }

  const handleDelete = async (id: string) => {
    if (confirm(t('product.confirmDelete'))) {
      await dispatch(deleteProduct(id))
    }
  }

  if (loading) return <Spinner />

  return (
    <ProductTable
      products={products}
      total={total}
      onEdit={handleEdit}
      onDelete={handleDelete}
    />
  )
}
```

---

## 4. Backend — NestJS + Drizzle ORM

### 4.1 Architecture hexagonale appliquée à NestJS

```
apps/api/src/
├── main.ts
├── app.module.ts
│
├── core/                              # Couche partagée
│   ├── auth/                          # JWT, Guards, Strategies Passport
│   ├── abac/                          # CASL ability factory
│   ├── http/                          # Interceptors, filters globaux
│   ├── db/                            # DrizzleService (instance partagée)
│   ├── cache/                         # Redis service
│   ├── queue/                         # BullMQ setup
│   ├── storage/                       # R2 adapter
│   └── multitenant/                   # WorkspaceMiddleware/Guard
│
└── modules/<feature>/
    ├── domain/                        # Entités + ports (interfaces)
    │   ├── entities/
    │   │   └── product.entity.ts
    │   ├── ports/
    │   │   └── product.repository.port.ts
    │   └── value-objects/
    │
    ├── application/                   # Use cases (services)
    │   ├── commands/
    │   │   ├── create-product.command.ts
    │   │   └── create-product.handler.ts
    │   ├── queries/
    │   │   ├── list-products.query.ts
    │   │   └── list-products.handler.ts
    │   └── dtos/
    │       ├── create-product.dto.ts
    │       └── product.response.dto.ts
    │
    ├── infrastructure/                # Adapters
    │   ├── persistence/
    │   │   ├── drizzle-product.repository.ts    # impl. Drizzle du port
    │   │   └── product.mapper.ts                 # Row → Entity
    │   ├── http/
    │   │   └── product.controller.ts
    │   ├── events/
    │   │   └── product-created.listener.ts
    │   └── external/                  # Adapters tiers (Higgsfield, Meta…)
    │
    └── product.module.ts
```

### 4.2 Drizzle service global

```ts
// apps/api/src/core/db/drizzle.service.ts
import { Injectable, OnModuleInit, Logger, Inject } from '@nestjs/common'
import { drizzle, NodePgDatabase } from 'drizzle-orm/node-postgres'
import { Pool } from 'pg'
import * as schema from '@adforge/db/schema'

export type DrizzleDb = NodePgDatabase<typeof schema>

@Injectable()
export class DrizzleService implements OnModuleInit {
  private readonly logger = new Logger(DrizzleService.name)
  private pool!: Pool
  public db!: DrizzleDb

  async onModuleInit() {
    this.pool = new Pool({
      connectionString: process.env.DATABASE_URL,
      max: 20,
      idleTimeoutMillis: 30_000,
      connectionTimeoutMillis: 10_000,
    })

    // Test de connexion
    const client = await this.pool.connect()
    client.release()
    this.logger.log('PostgreSQL pool ready')

    this.db = drizzle(this.pool, { schema, logger: process.env.NODE_ENV === 'development' })
  }

  async onModuleDestroy() {
    await this.pool.end()
  }
}
```

```ts
// apps/api/src/core/db/db.module.ts
import { Global, Module } from '@nestjs/common'
import { DrizzleService } from './drizzle.service'

@Global()
@Module({
  providers: [DrizzleService],
  exports: [DrizzleService],
})
export class DbModule {}
```

### 4.3 Port + Adapter Drizzle (exemple Product)

```ts
// apps/api/src/modules/product/domain/ports/product.repository.port.ts
import { Product } from '../entities/product.entity'

export interface FindProductsOptions {
  workspaceId: string
  page: number
  limit: number
  search?: string
}

export interface ProductRepositoryPort {
  findById(id: string, workspaceId: string): Promise<Product | null>
  findMany(opts: FindProductsOptions): Promise<{ items: Product[]; total: number }>
  create(product: Omit<Product, 'id' | 'createdAt' | 'updatedAt'>): Promise<Product>
  update(id: string, workspaceId: string, patch: Partial<Product>): Promise<Product>
  delete(id: string, workspaceId: string): Promise<void>
}

export const PRODUCT_REPOSITORY = Symbol('PRODUCT_REPOSITORY')
```

```ts
// apps/api/src/modules/product/infrastructure/persistence/drizzle-product.repository.ts
import { Injectable } from '@nestjs/common'
import { DrizzleService } from '@/core/db/drizzle.service'
import { ProductRepositoryPort, FindProductsOptions } from '../../domain/ports/product.repository.port'
import { Product } from '../../domain/entities/product.entity'
import { ProductMapper } from './product.mapper'
import { products } from '@adforge/db/schema'
import { and, eq, ilike, or, desc, sql } from 'drizzle-orm'

@Injectable()
export class DrizzleProductRepository implements ProductRepositoryPort {
  constructor(private readonly drizzleService: DrizzleService) {}

  private get db() { return this.drizzleService.db }

  async findById(id: string, workspaceId: string): Promise<Product | null> {
    const [row] = await this.db
      .select()
      .from(products)
      .where(and(eq(products.id, id), eq(products.workspaceId, workspaceId)))
      .limit(1)
    return row ? ProductMapper.toDomain(row) : null
  }

  async findMany(opts: FindProductsOptions): Promise<{ items: Product[]; total: number }> {
    const whereClause = and(
      eq(products.workspaceId, opts.workspaceId),
      opts.search
        ? or(
            ilike(products.name, `%${opts.search}%`),
            ilike(products.description, `%${opts.search}%`),
          )
        : undefined,
    )

    const [rows, countResult] = await Promise.all([
      this.db
        .select()
        .from(products)
        .where(whereClause)
        .orderBy(desc(products.createdAt))
        .limit(opts.limit)
        .offset((opts.page - 1) * opts.limit),
      this.db
        .select({ count: sql<number>`count(*)::int` })
        .from(products)
        .where(whereClause),
    ])

    return {
      items: rows.map(ProductMapper.toDomain),
      total: countResult[0]?.count ?? 0,
    }
  }

  async create(product: Omit<Product, 'id' | 'createdAt' | 'updatedAt'>): Promise<Product> {
    const [row] = await this.db
      .insert(products)
      .values(ProductMapper.toRow(product))
      .returning()
    return ProductMapper.toDomain(row)
  }

  async update(id: string, workspaceId: string, patch: Partial<Product>): Promise<Product> {
    const [row] = await this.db
      .update(products)
      .set({ ...ProductMapper.toRowPatch(patch), updatedAt: new Date() })
      .where(and(eq(products.id, id), eq(products.workspaceId, workspaceId)))
      .returning()
    return ProductMapper.toDomain(row)
  }

  async delete(id: string, workspaceId: string): Promise<void> {
    await this.db
      .delete(products)
      .where(and(eq(products.id, id), eq(products.workspaceId, workspaceId)))
  }
}
```

```ts
// apps/api/src/modules/product/infrastructure/persistence/product.mapper.ts
import { Product } from '../../domain/entities/product.entity'
import { products } from '@adforge/db/schema'
import { InferSelectModel, InferInsertModel } from 'drizzle-orm'

type ProductRow = InferSelectModel<typeof products>
type ProductInsert = InferInsertModel<typeof products>

export class ProductMapper {
  static toDomain(row: ProductRow): Product {
    return {
      id: row.id,
      workspaceId: row.workspaceId,
      name: row.name,
      description: row.description ?? '',
      priceCents: row.priceCents,
      currency: row.currency,
      imageUrls: row.imageUrls ?? [],
      videoUrls: row.videoUrls ?? [],
      tags: row.tags ?? [],
      sku: row.sku ?? null,
      externalUrl: row.externalUrl ?? null,
      botContext: row.botContext ?? null,
      isActiveInBot: row.isActiveInBot ?? false,
      createdAt: row.createdAt.toISOString(),
      updatedAt: row.updatedAt.toISOString(),
    }
  }

  static toRow(product: Omit<Product, 'id' | 'createdAt' | 'updatedAt'>): ProductInsert {
    return {
      workspaceId: product.workspaceId,
      name: product.name,
      description: product.description,
      priceCents: product.priceCents,
      currency: product.currency,
      imageUrls: product.imageUrls,
      videoUrls: product.videoUrls,
      tags: product.tags,
      sku: product.sku ?? undefined,
      externalUrl: product.externalUrl ?? undefined,
      botContext: product.botContext ?? undefined,
      isActiveInBot: product.isActiveInBot,
    }
  }

  static toRowPatch(patch: Partial<Product>): Partial<ProductInsert> {
    return {
      ...(patch.name !== undefined && { name: patch.name }),
      ...(patch.description !== undefined && { description: patch.description }),
      ...(patch.priceCents !== undefined && { priceCents: patch.priceCents }),
      ...(patch.currency !== undefined && { currency: patch.currency }),
      ...(patch.imageUrls !== undefined && { imageUrls: patch.imageUrls }),
      ...(patch.tags !== undefined && { tags: patch.tags }),
      ...(patch.botContext !== undefined && { botContext: patch.botContext }),
      ...(patch.isActiveInBot !== undefined && { isActiveInBot: patch.isActiveInBot }),
    }
  }
}
```

### 4.4 Module — wiring du port

```ts
// apps/api/src/modules/product/product.module.ts
import { Module } from '@nestjs/common'
import { ProductController } from './infrastructure/http/product.controller'
import { CreateProductHandler } from './application/commands/create-product.handler'
import { UpdateProductHandler } from './application/commands/update-product.handler'
import { DeleteProductHandler } from './application/commands/delete-product.handler'
import { ListProductsHandler } from './application/queries/list-products.handler'
import { GetProductHandler } from './application/queries/get-product.handler'
import { DrizzleProductRepository } from './infrastructure/persistence/drizzle-product.repository'
import { PRODUCT_REPOSITORY } from './domain/ports/product.repository.port'

@Module({
  controllers: [ProductController],
  providers: [
    CreateProductHandler,
    UpdateProductHandler,
    DeleteProductHandler,
    ListProductsHandler,
    GetProductHandler,
    { provide: PRODUCT_REPOSITORY, useClass: DrizzleProductRepository },
  ],
  exports: [PRODUCT_REPOSITORY],
})
export class ProductModule {}
```

### 4.5 Handler (use case)

```ts
// apps/api/src/modules/product/application/commands/create-product.handler.ts
import { Injectable, Inject, ForbiddenException } from '@nestjs/common'
import { PRODUCT_REPOSITORY, type ProductRepositoryPort } from '../../domain/ports/product.repository.port'
import { CreateProductCommand } from './create-product.command'
import { Product } from '../../domain/entities/product.entity'

@Injectable()
export class CreateProductHandler {
  constructor(
    @Inject(PRODUCT_REPOSITORY)
    private readonly repo: ProductRepositoryPort,
  ) {}

  async execute(command: CreateProductCommand): Promise<Product> {
    return this.repo.create({
      workspaceId: command.workspaceId,
      name: command.name,
      description: command.description,
      priceCents: command.priceCents,
      currency: command.currency,
      imageUrls: command.imageUrls,
      videoUrls: command.videoUrls ?? [],
      tags: command.tags ?? [],
      sku: command.sku ?? null,
      externalUrl: command.externalUrl ?? null,
      botContext: command.botContext ?? null,
      isActiveInBot: command.isActiveInBot ?? false,
    })
  }
}
```

### 4.6 Controller (adapter HTTP entrant)

```ts
// apps/api/src/modules/product/infrastructure/http/product.controller.ts
import {
  Body, Controller, Delete, Get, Param, ParseUUIDPipe,
  Patch, Post, Query, Req, UseGuards,
} from '@nestjs/common'
import { Request } from 'express'
import { JwtAuthGuard } from '@/core/auth/jwt-auth.guard'
import { WorkspaceGuard } from '@/core/multitenant/workspace.guard'
import { PoliciesGuard } from '@/core/abac/policies.guard'
import { CheckPolicies } from '@/core/abac/check-policies.decorator'
import { ZodValidationPipe } from '@/core/http/zod-validation.pipe'
import { createProductSchema, updateProductSchema } from '@adforge/shared-zod/product'
import { CreateProductHandler } from '../../application/commands/create-product.handler'
import { UpdateProductHandler } from '../../application/commands/update-product.handler'
import { DeleteProductHandler } from '../../application/commands/delete-product.handler'
import { ListProductsHandler } from '../../application/queries/list-products.handler'
import { GetProductHandler } from '../../application/queries/get-product.handler'

@Controller('products')
@UseGuards(JwtAuthGuard, WorkspaceGuard, PoliciesGuard)
export class ProductController {
  constructor(
    private readonly createHandler: CreateProductHandler,
    private readonly updateHandler: UpdateProductHandler,
    private readonly deleteHandler: DeleteProductHandler,
    private readonly listHandler: ListProductsHandler,
    private readonly getHandler: GetProductHandler,
  ) {}

  @Get()
  @CheckPolicies((ability) => ability.can('read', 'Product'))
  list(
    @Req() req: Request,
    @Query('page') page = '1',
    @Query('limit') limit = '20',
    @Query('search') search?: string,
  ) {
    return this.listHandler.execute({
      workspaceId: req.workspaceId!,
      page: Number(page),
      limit: Number(limit),
      search,
    })
  }

  @Get(':id')
  @CheckPolicies((ability) => ability.can('read', 'Product'))
  get(@Req() req: Request, @Param('id', ParseUUIDPipe) id: string) {
    return this.getHandler.execute({ id, workspaceId: req.workspaceId! })
  }

  @Post()
  @CheckPolicies((ability) => ability.can('create', 'Product'))
  create(
    @Req() req: Request,
    @Body(new ZodValidationPipe(createProductSchema)) body: unknown,
  ) {
    return this.createHandler.execute({ ...(body as object), workspaceId: req.workspaceId! } as never)
  }

  @Patch(':id')
  @CheckPolicies((ability) => ability.can('update', 'Product'))
  update(
    @Req() req: Request,
    @Param('id', ParseUUIDPipe) id: string,
    @Body(new ZodValidationPipe(updateProductSchema)) body: unknown,
  ) {
    return this.updateHandler.execute({ id, workspaceId: req.workspaceId!, patch: body as object } as never)
  }

  @Delete(':id')
  @CheckPolicies((ability) => ability.can('delete', 'Product'))
  delete(@Req() req: Request, @Param('id', ParseUUIDPipe) id: string) {
    return this.deleteHandler.execute({ id, workspaceId: req.workspaceId! })
  }
}
```

### 4.7 Guards RBAC + ABAC

```ts
// apps/api/src/core/abac/ability.factory.ts
import { Injectable } from '@nestjs/common'
import { AbilityBuilder, createMongoAbility, MongoAbility } from '@casl/ability'
import { User } from '@/modules/user/domain/entities/user.entity'

export type Action = 'manage' | 'create' | 'read' | 'update' | 'delete' | 'publish'
export type Subject =
  | 'Product' | 'Video' | 'WhatsApp' | 'SocialAccount'
  | 'Subscription' | 'User' | 'Workspace' | 'all'

export type AppAbility = MongoAbility<[Action, Subject]>

@Injectable()
export class AbilityFactory {
  createForUser(user: User, workspaceId: string): AppAbility {
    const { can, cannot, build } = new AbilityBuilder<AppAbility>(createMongoAbility)

    if (user.globalRole === 'super_admin') {
      can('manage', 'all')
      return build()
    }

    const wRole = user.workspaceRoles.find((wr) => wr.workspaceId === workspaceId)?.role
    if (!wRole) {
      cannot('manage', 'all')
      return build()
    }

    if (wRole === 'owner' || wRole === 'admin') {
      can('manage', 'all', { workspaceId })
    }
    if (wRole === 'editor') {
      can('read', 'all', { workspaceId })
      can('create', ['Product', 'Video'], { workspaceId })
      can('update', ['Product', 'Video'], { workspaceId, ownerId: user.id })
      can('publish', 'SocialAccount', { workspaceId, connectedById: user.id })
    }
    if (wRole === 'viewer') {
      can('read', 'all', { workspaceId })
    }

    return build()
  }
}
```

```ts
// apps/api/src/core/abac/policies.guard.ts
import { CanActivate, ExecutionContext, ForbiddenException, Injectable } from '@nestjs/common'
import { Reflector } from '@nestjs/core'
import { AbilityFactory, AppAbility } from './ability.factory'

export const CHECK_POLICIES_KEY = 'check_policies'
type PolicyHandler = (ability: AppAbility) => boolean

@Injectable()
export class PoliciesGuard implements CanActivate {
  constructor(
    private readonly reflector: Reflector,
    private readonly abilityFactory: AbilityFactory,
  ) {}

  canActivate(ctx: ExecutionContext): boolean {
    const policyHandlers = this.reflector.get<PolicyHandler[]>(CHECK_POLICIES_KEY, ctx.getHandler()) ?? []
    if (policyHandlers.length === 0) return true

    const req = ctx.switchToHttp().getRequest()
    const ability = this.abilityFactory.createForUser(req.user, req.workspaceId)

    const allowed = policyHandlers.every((h) => h(ability))
    if (!allowed) throw new ForbiddenException()
    return true
  }
}
```

### 4.8 Multi-tenant Guard

```ts
// apps/api/src/core/multitenant/workspace.guard.ts
import { BadRequestException, CanActivate, ExecutionContext, ForbiddenException, Injectable } from '@nestjs/common'

@Injectable()
export class WorkspaceGuard implements CanActivate {
  canActivate(ctx: ExecutionContext): boolean {
    const req = ctx.switchToHttp().getRequest()
    const workspaceId = req.headers['x-workspace-id'] as string | undefined
    if (!workspaceId) throw new BadRequestException('Missing X-Workspace-Id header')
    const userBelongs = req.user.workspaceRoles.some((wr: { workspaceId: string }) => wr.workspaceId === workspaceId)
    if (!userBelongs && req.user.globalRole !== 'super_admin') throw new ForbiddenException()
    req.workspaceId = workspaceId
    return true
  }
}
```

---

## 5. Schema Drizzle complet

### 5.1 `packages/db/src/schema.ts`

```ts
import {
  pgTable, text, timestamp, boolean, integer, bigint,
  jsonb, uuid, pgEnum, index, primaryKey, varchar,
  uniqueIndex,
} from 'drizzle-orm/pg-core'
import { relations, sql } from 'drizzle-orm'

// ─── Enums ────────────────────────────────────────────────────────────────

export const globalRoleEnum = pgEnum('global_role', ['super_admin', 'support', 'customer'])
export const workspaceRoleEnum = pgEnum('workspace_role', ['owner', 'admin', 'editor', 'viewer'])
export const subscriptionStatusEnum = pgEnum('subscription_status', [
  'trialing', 'active', 'past_due', 'canceled', 'incomplete', 'incomplete_expired',
])
export const billingProviderEnum = pgEnum('billing_provider', ['stripe', 'cinetpay'])
export const postStatusEnum = pgEnum('post_status', [
  'draft', 'scheduled', 'publishing', 'published', 'failed',
])
export const videoJobStatusEnum = pgEnum('video_job_status', [
  'pending', 'processing', 'completed', 'failed',
])
export const socialPlatformEnum = pgEnum('social_platform', ['facebook', 'instagram', 'tiktok'])
export const contentFormatEnum = pgEnum('content_format', ['feed_post', 'reel', 'story', 'carousel'])
export const whatsappSessionStatusEnum = pgEnum('whatsapp_session_status', [
  'pending_qr', 'connecting', 'connected', 'disconnected',
])
export const broadcastStatusEnum = pgEnum('broadcast_status', [
  'draft', 'scheduled', 'running', 'completed', 'failed',
])

// ─── Tables ───────────────────────────────────────────────────────────────

export const users = pgTable('users', {
  id: uuid('id').primaryKey().defaultRandom(),
  email: varchar('email', { length: 255 }).notNull().unique(),
  passwordHash: text('password_hash').notNull(),
  firstName: text('first_name'),
  lastName: text('last_name'),
  avatarUrl: text('avatar_url'),
  phone: varchar('phone', { length: 32 }),
  language: varchar('language', { length: 8 }).default('fr').notNull(),
  timezone: varchar('timezone', { length: 64 }).default('Africa/Douala').notNull(),
  globalRole: globalRoleEnum('global_role').default('customer').notNull(),
  emailVerifiedAt: timestamp('email_verified_at'),
  twofaSecret: text('twofa_secret'),
  twofaEnabled: boolean('twofa_enabled').default(false).notNull(),
  lastLoginAt: timestamp('last_login_at'),
  createdAt: timestamp('created_at').defaultNow().notNull(),
  updatedAt: timestamp('updated_at').defaultNow().notNull(),
}, (t) => ({
  emailIdx: index('users_email_idx').on(t.email),
}))

export const workspaces = pgTable('workspaces', {
  id: uuid('id').primaryKey().defaultRandom(),
  name: text('name').notNull(),
  slug: varchar('slug', { length: 64 }).notNull().unique(),
  ownerId: uuid('owner_id').notNull().references(() => users.id, { onDelete: 'restrict' }),
  industry: text('industry'),
  language: varchar('language', { length: 8 }).default('fr').notNull(),
  logoUrl: text('logo_url'),
  brandKit: jsonb('brand_kit').$type<BrandKit>(),
  isSuspended: boolean('is_suspended').default(false).notNull(),
  createdAt: timestamp('created_at').defaultNow().notNull(),
  updatedAt: timestamp('updated_at').defaultNow().notNull(),
})

export const workspaceMembers = pgTable('workspace_members', {
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
  userId: uuid('user_id').notNull().references(() => users.id, { onDelete: 'cascade' }),
  role: workspaceRoleEnum('role').notNull(),
  joinedAt: timestamp('joined_at').defaultNow().notNull(),
}, (t) => ({
  pk: primaryKey({ columns: [t.workspaceId, t.userId] }),
  userIdx: index('workspace_members_user_idx').on(t.userId),
}))

export const plans = pgTable('plans', {
  id: uuid('id').primaryKey().defaultRandom(),
  code: varchar('code', { length: 32 }).notNull().unique(),     // 'free', 'starter', 'pro', 'business'
  name: text('name').notNull(),
  description: text('description'),
  // Limits
  maxWorkspaces: integer('max_workspaces').default(1).notNull(),
  maxVideosPerMonth: integer('max_videos_per_month').default(0).notNull(),
  maxSocialAccounts: integer('max_social_accounts').default(0).notNull(),
  maxWhatsappNumbers: integer('max_whatsapp_numbers').default(0).notNull(),
  maxBotMessagesPerMonth: integer('max_bot_messages_per_month').default(0).notNull(),
  // Pricing
  priceMonthlyCents: integer('price_monthly_cents').default(0).notNull(),
  priceYearlyCents: integer('price_yearly_cents').default(0).notNull(),
  currency: varchar('currency', { length: 3 }).default('EUR').notNull(),
  // External IDs
  stripeProductId: text('stripe_product_id'),
  stripePriceMonthlyId: text('stripe_price_monthly_id'),
  stripePriceYearlyId: text('stripe_price_yearly_id'),
  isActive: boolean('is_active').default(true).notNull(),
  createdAt: timestamp('created_at').defaultNow().notNull(),
  updatedAt: timestamp('updated_at').defaultNow().notNull(),
})

export const subscriptions = pgTable('subscriptions', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
  planId: uuid('plan_id').notNull().references(() => plans.id, { onDelete: 'restrict' }),
  status: subscriptionStatusEnum('status').notNull(),
  provider: billingProviderEnum('provider').notNull(),
  providerCustomerId: text('provider_customer_id'),
  providerSubscriptionId: text('provider_subscription_id'),
  cycle: varchar('cycle', { length: 16 }).notNull(),           // 'monthly' | 'yearly'
  currentPeriodStart: timestamp('current_period_start').notNull(),
  currentPeriodEnd: timestamp('current_period_end').notNull(),
  cancelAtPeriodEnd: boolean('cancel_at_period_end').default(false).notNull(),
  canceledAt: timestamp('canceled_at'),
  createdAt: timestamp('created_at').defaultNow().notNull(),
  updatedAt: timestamp('updated_at').defaultNow().notNull(),
}, (t) => ({
  workspaceUnique: uniqueIndex('subscriptions_workspace_unique').on(t.workspaceId),
}))

export const credits = pgTable('credits', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
  balance: integer('balance').default(0).notNull(),
  updatedAt: timestamp('updated_at').defaultNow().notNull(),
}, (t) => ({
  workspaceUnique: uniqueIndex('credits_workspace_unique').on(t.workspaceId),
}))

export const creditTransactions = pgTable('credit_transactions', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
  delta: integer('delta').notNull(),     // positif = recharge, négatif = consommation
  reason: text('reason').notNull(),      // 'video_generation' | 'topup_purchase' | 'admin_grant' …
  reference: text('reference'),          // jobId, invoiceId, etc.
  metadata: jsonb('metadata'),
  createdAt: timestamp('created_at').defaultNow().notNull(),
}, (t) => ({
  workspaceIdx: index('credit_transactions_workspace_idx').on(t.workspaceId),
  createdIdx: index('credit_transactions_created_idx').on(t.createdAt),
}))

export const higgsfieldPricing = pgTable('higgsfield_pricing', {
  id: uuid('id').primaryKey().defaultRandom(),
  model: varchar('model', { length: 64 }).notNull().unique(),   // 'seedance_2_0', 'kling3_0', …
  baseCreditsHiggsfield: integer('base_credits_higgsfield').notNull(),
  markupMultiplier: integer('markup_bps').default(14000).notNull(),    // 14000 = ×1.4 (basis points / 10000)
  updatedAt: timestamp('updated_at').defaultNow().notNull(),
})

export const products = pgTable('products', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
  name: text('name').notNull(),
  description: text('description'),
  sku: varchar('sku', { length: 64 }),
  priceCents: integer('price_cents').default(0).notNull(),
  currency: varchar('currency', { length: 3 }).default('XAF').notNull(),
  imageUrls: text('image_urls').array().default(sql`'{}'::text[]`).notNull(),
  videoUrls: text('video_urls').array().default(sql`'{}'::text[]`).notNull(),
  tags: text('tags').array().default(sql`'{}'::text[]`).notNull(),
  externalUrl: text('external_url'),
  botContext: text('bot_context'),
  isActiveInBot: boolean('is_active_in_bot').default(false).notNull(),
  createdAt: timestamp('created_at').defaultNow().notNull(),
  updatedAt: timestamp('updated_at').defaultNow().notNull(),
}, (t) => ({
  workspaceIdx: index('products_workspace_idx').on(t.workspaceId),
  nameSearch: index('products_name_search').on(t.name),
}))

export const soulCharacters = pgTable('soul_characters', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
  name: text('name').notNull(),
  higgsReferenceId: text('higgs_reference_id').notNull(),
  photoUrls: text('photo_urls').array().notNull(),
  isDefault: boolean('is_default').default(false).notNull(),
  createdAt: timestamp('created_at').defaultNow().notNull(),
})

export const videoJobs = pgTable('video_jobs', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
  productId: uuid('product_id').references(() => products.id, { onDelete: 'set null' }),
  postId: uuid('post_id'),
  higgsJobId: text('higgs_job_id'),
  higgsModel: varchar('higgs_model', { length: 64 }).notNull(),
  prompt: text('prompt').notNull(),
  inputImageUrl: text('input_image_url'),
  soulId: uuid('soul_id').references(() => soulCharacters.id, { onDelete: 'set null' }),
  status: videoJobStatusEnum('status').default('pending').notNull(),
  outputUrl: text('output_url'),
  thumbnailUrl: text('thumbnail_url'),
  durationSeconds: integer('duration_seconds'),
  costCredits: integer('cost_credits').default(0).notNull(),
  viralityScore: integer('virality_score'),
  metadata: jsonb('metadata'),
  failureReason: text('failure_reason'),
  createdAt: timestamp('created_at').defaultNow().notNull(),
  updatedAt: timestamp('updated_at').defaultNow().notNull(),
}, (t) => ({
  workspaceIdx: index('video_jobs_workspace_idx').on(t.workspaceId),
  statusIdx: index('video_jobs_status_idx').on(t.status),
}))

export const socialAccounts = pgTable('social_accounts', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
  platform: socialPlatformEnum('platform').notNull(),
  accountId: text('account_id').notNull(),
  accountName: text('account_name').notNull(),
  accessToken: text('access_token').notNull(),   // ⚠️ chiffré AES-256-GCM
  tokenIv: text('token_iv').notNull(),
  tokenAuthTag: text('token_auth_tag').notNull(),
  tokenExpiresAt: timestamp('token_expires_at'),
  connectedById: uuid('connected_by_id').notNull().references(() => users.id),
  isActive: boolean('is_active').default(true).notNull(),
  createdAt: timestamp('created_at').defaultNow().notNull(),
}, (t) => ({
  workspaceIdx: index('social_accounts_workspace_idx').on(t.workspaceId),
  uniqueAccount: uniqueIndex('social_accounts_unique').on(t.workspaceId, t.platform, t.accountId),
}))

export const posts = pgTable('posts', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
  campaignId: uuid('campaign_id'),
  title: text('title'),
  caption: text('caption'),
  hook: text('hook'),
  hashtags: text('hashtags').array().default(sql`'{}'::text[]`).notNull(),
  mediaUrls: text('media_urls').array().default(sql`'{}'::text[]`).notNull(),
  videoJobId: uuid('video_job_id').references(() => videoJobs.id, { onDelete: 'set null' }),
  format: contentFormatEnum('format').default('feed_post').notNull(),
  status: postStatusEnum('status').default('draft').notNull(),
  scheduledAt: timestamp('scheduled_at'),
  publishedAt: timestamp('published_at'),
  targetAccountIds: uuid('target_account_ids').array().default(sql`'{}'::uuid[]`).notNull(),
  externalPostIds: jsonb('external_post_ids').$type<Record<string, string>>(),    // { facebook: '...', instagram: '...' }
  failureReason: text('failure_reason'),
  createdAt: timestamp('created_at').defaultNow().notNull(),
  updatedAt: timestamp('updated_at').defaultNow().notNull(),
}, (t) => ({
  workspaceIdx: index('posts_workspace_idx').on(t.workspaceId),
  statusIdx: index('posts_status_idx').on(t.status),
  scheduledIdx: index('posts_scheduled_idx').on(t.scheduledAt),
}))

export const campaigns = pgTable('campaigns', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
  name: text('name').notNull(),
  objective: varchar('objective', { length: 32 }),
  startDate: timestamp('start_date'),
  endDate: timestamp('end_date'),
  isActive: boolean('is_active').default(true).notNull(),
  createdAt: timestamp('created_at').defaultNow().notNull(),
})

export const whatsappSessions = pgTable('whatsapp_sessions', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
  phoneNumber: varchar('phone_number', { length: 32 }),
  displayName: text('display_name'),
  status: whatsappSessionStatusEnum('status').default('pending_qr').notNull(),
  authStatePath: text('auth_state_path').notNull(),  // chemin du volume contenant les credentials Baileys
  lastSeenAt: timestamp('last_seen_at'),
  createdAt: timestamp('created_at').defaultNow().notNull(),
}, (t) => ({
  workspaceIdx: index('whatsapp_sessions_workspace_idx').on(t.workspaceId),
}))

export const whatsappContacts = pgTable('whatsapp_contacts', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
  sessionId: uuid('session_id').notNull().references(() => whatsappSessions.id, { onDelete: 'cascade' }),
  jid: varchar('jid', { length: 64 }).notNull(),       // e.g. '237691234567@s.whatsapp.net'
  pushName: text('push_name'),
  notes: text('notes'),
  tags: text('tags').array().default(sql`'{}'::text[]`).notNull(),
  optIn: boolean('opt_in').default(true).notNull(),
  engagementScore: integer('engagement_score').default(0).notNull(),
  lastInteractionAt: timestamp('last_interaction_at'),
  createdAt: timestamp('created_at').defaultNow().notNull(),
}, (t) => ({
  workspaceJidUnique: uniqueIndex('whatsapp_contacts_unique').on(t.workspaceId, t.jid),
}))

export const whatsappMessages = pgTable('whatsapp_messages', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
  sessionId: uuid('session_id').notNull().references(() => whatsappSessions.id, { onDelete: 'cascade' }),
  contactId: uuid('contact_id').notNull().references(() => whatsappContacts.id, { onDelete: 'cascade' }),
  direction: varchar('direction', { length: 8 }).notNull(),  // 'in' | 'out'
  messageType: varchar('message_type', { length: 16 }).notNull(),  // text | image | video | audio | document
  text: text('text'),
  mediaUrl: text('media_url'),
  audioTranscript: text('audio_transcript'),
  isFromBot: boolean('is_from_bot').default(false).notNull(),
  whatsappMessageId: text('whatsapp_message_id'),
  createdAt: timestamp('created_at').defaultNow().notNull(),
}, (t) => ({
  workspaceIdx: index('whatsapp_messages_workspace_idx').on(t.workspaceId),
  contactIdx: index('whatsapp_messages_contact_idx').on(t.contactId),
  createdIdx: index('whatsapp_messages_created_idx').on(t.createdAt),
}))

export const broadcasts = pgTable('broadcasts', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
  sessionId: uuid('session_id').notNull().references(() => whatsappSessions.id, { onDelete: 'cascade' }),
  name: text('name').notNull(),
  text: text('text'),
  mediaUrl: text('media_url'),
  contactFilters: jsonb('contact_filters'),     // { tags: ['vip'], optInOnly: true … }
  schedule: jsonb('schedule').notNull(),          // { type: 'cron', cron: '0 18 * * 5', tz: 'Africa/Douala', endsAt: '...' }
  status: broadcastStatusEnum('status').default('draft').notNull(),
  totalRecipients: integer('total_recipients').default(0).notNull(),
  sentCount: integer('sent_count').default(0).notNull(),
  deliveredCount: integer('delivered_count').default(0).notNull(),
  readCount: integer('read_count').default(0).notNull(),
  bullJobId: text('bull_job_id'),
  createdAt: timestamp('created_at').defaultNow().notNull(),
})

export const auditLogs = pgTable('audit_logs', {
  id: uuid('id').primaryKey().defaultRandom(),
  userId: uuid('user_id').references(() => users.id),
  workspaceId: uuid('workspace_id').references(() => workspaces.id),
  action: text('action').notNull(),    // 'user.login', 'subscription.update', 'product.delete' …
  resource: text('resource'),          // 'product:abc123'
  metadata: jsonb('metadata'),
  ip: varchar('ip', { length: 45 }),
  userAgent: text('user_agent'),
  createdAt: timestamp('created_at').defaultNow().notNull(),
}, (t) => ({
  userIdx: index('audit_logs_user_idx').on(t.userId),
  workspaceIdx: index('audit_logs_workspace_idx').on(t.workspaceId),
  createdIdx: index('audit_logs_created_idx').on(t.createdAt),
}))

// ─── Relations ────────────────────────────────────────────────────────────

export const usersRelations = relations(users, ({ many }) => ({
  workspaceMemberships: many(workspaceMembers),
}))

export const workspacesRelations = relations(workspaces, ({ one, many }) => ({
  owner: one(users, { fields: [workspaces.ownerId], references: [users.id] }),
  members: many(workspaceMembers),
  products: many(products),
  videoJobs: many(videoJobs),
  socialAccounts: many(socialAccounts),
  posts: many(posts),
  subscriptions: many(subscriptions),
}))

export const workspaceMembersRelations = relations(workspaceMembers, ({ one }) => ({
  workspace: one(workspaces, { fields: [workspaceMembers.workspaceId], references: [workspaces.id] }),
  user: one(users, { fields: [workspaceMembers.userId], references: [users.id] }),
}))

// ─── Types ────────────────────────────────────────────────────────────────

export interface BrandKit {
  colors: { primary: string; secondary: string; accent: string }
  fonts: { heading: string; body: string }
  tone: string
  hashtags?: string[]
  logoUrl?: string
}
```

### 5.2 Config Drizzle Kit

```ts
// packages/db/drizzle.config.ts
import type { Config } from 'drizzle-kit'
import 'dotenv/config'

export default {
  schema: './src/schema.ts',
  out: './drizzle',
  dialect: 'postgresql',
  dbCredentials: {
    url: process.env.DATABASE_URL!,
  },
  verbose: true,
  strict: true,
} satisfies Config
```

### 5.3 Scripts package.json (packages/db)

```json
{
  "name": "@adforge/db",
  "version": "0.0.1",
  "main": "./src/index.ts",
  "scripts": {
    "generate": "drizzle-kit generate",
    "migrate": "tsx ./src/migrate.ts",
    "push": "drizzle-kit push",
    "studio": "drizzle-kit studio"
  },
  "exports": {
    ".": "./src/index.ts",
    "./schema": "./src/schema.ts"
  },
  "dependencies": {
    "drizzle-orm": "^0.36.0",
    "pg": "^8.13.0"
  },
  "devDependencies": {
    "drizzle-kit": "^0.30.0",
    "tsx": "^4.19.0",
    "@types/pg": "^8.11.0"
  }
}
```

### 5.4 Script de migration

```ts
// packages/db/src/migrate.ts
import { drizzle } from 'drizzle-orm/node-postgres'
import { migrate } from 'drizzle-orm/node-postgres/migrator'
import { Pool } from 'pg'
import 'dotenv/config'

async function main() {
  const pool = new Pool({ connectionString: process.env.DATABASE_URL })
  const db = drizzle(pool)
  console.log('▶ Running migrations…')
  await migrate(db, { migrationsFolder: './drizzle' })
  console.log('✔ Migrations applied')
  await pool.end()
}

main().catch((e) => { console.error(e); process.exit(1) })
```

### 5.5 Commandes

```bash
# Générer une nouvelle migration depuis le schema
pnpm --filter @adforge/db generate

# Appliquer les migrations
pnpm --filter @adforge/db migrate

# Drizzle Studio (UI web pour inspecter la DB)
pnpm --filter @adforge/db studio
```

---

## 6. Workers (WhatsApp / Publisher / Higgsfield)

### 6.1 Pourquoi des process séparés

| Worker | Raison |
|---|---|
| `worker-whatsapp` | Baileys maintient une connexion WebSocket persistante par numéro. Redémarrage indépendant de l'API. |
| `worker-publisher` | Consomme BullMQ pour publier sur Meta/TikTok. Scale horizontalement (concurrency BullMQ). |
| `worker-higgsfield` | Polling jobs Higgsfield, écriture résultats en DB. CPU-light, I/O-bound. |

### 6.2 Architecture du worker-whatsapp

```
apps/worker-whatsapp/src/
├── main.ts                            # Bootstrap (NestJS standalone)
├── core/
│   ├── baileys/
│   │   └── BaileysClient.ts          # Adapter Baileys
│   ├── ai/
│   │   ├── OpenRouterClient.ts       # Réponses LLM
│   │   ├── WhisperClient.ts          # Transcription audio
│   │   └── TtsClient.ts              # Génération vocale
│   └── db/                            # même DrizzleService que l'API
└── modules/
    ├── session/                       # Gestion des sessions par numéro
    ├── inbox/                         # Persistance messages
    ├── bot/                           # Logique conversationnelle
    │   ├── ports/
    │   │   └── BotResponseStrategy.ts
    │   └── strategies/
    │       └── ProductContextStrategy.ts
    ├── broadcasts/                    # Consume BullMQ
    └── status/                        # Statuts WhatsApp planifiés
```

### 6.3 Port WhatsApp

```ts
// apps/worker-whatsapp/src/modules/session/domain/ports/whatsapp.gateway.port.ts
export interface IncomingMessage {
  sessionId: string
  fromJid: string
  messageId: string
  type: 'text' | 'image' | 'video' | 'audio' | 'document'
  text?: string
  mediaBuffer?: Buffer
  mediaMimetype?: string
  timestamp: number
}

export interface OutgoingMessage {
  to: string
  type: 'text' | 'image' | 'video' | 'audio' | 'document'
  text?: string
  mediaUrl?: string
  caption?: string
}

export interface WhatsAppGateway {
  startSession(sessionId: string): Promise<{ qr?: string }>
  endSession(sessionId: string): Promise<void>
  sendMessage(sessionId: string, msg: OutgoingMessage): Promise<{ messageId: string }>
  sendStatus(sessionId: string, content: OutgoingMessage): Promise<void>
  fetchContacts(sessionId: string): Promise<Array<{ jid: string; name: string }>>
  onMessage(handler: (msg: IncomingMessage) => Promise<void>): void
  onSessionStatusChange(handler: (sessionId: string, status: 'connected' | 'disconnected') => void): void
}

export const WHATSAPP_GATEWAY = Symbol('WHATSAPP_GATEWAY')
```

Adapter Baileys aujourd'hui, Cloud API plus tard, sans toucher au domaine.

---

## 7. Sidebar avec menus déroulants

```tsx
// apps/web/src/features/layout/components/Sidebar.tsx
import { NavLink } from 'react-router-dom'
import {
  ChevronDown, LayoutDashboard, Package, Video, MessageCircle, Share2,
  Target, BarChart3, CreditCard, Users, Settings, ShieldCheck,
  List, Upload, Brain, Wand2, User, Clock, Coins, Inbox, Bot,
  Megaphone, Circle, FileText, Link2, Calendar, FileImage, Edit,
  LayoutGrid, TrendingUp, Download, Star, Wallet, UserPlus, Shield,
  Building, Plug, Code, Tag, DollarSign, FileSearch, Cog,
} from 'lucide-react'
import { useState } from 'react'
import { useTranslation } from 'react-i18next'
import { cn } from '@/core/utils/cn'
import { useAppSelector } from '@/config/hooks'
import { selectCurrentUser } from '@/features/auth/slices/authSelectors'
import { Logo } from './Logo'
import { WorkspaceSwitcher } from './WorkspaceSwitcher'

interface SidebarItem {
  label: string
  icon: React.ComponentType<{ className?: string }>
  path?: string
  children?: SidebarItem[]
  requireGlobalRole?: 'super_admin'
}

const SIDEBAR_ITEMS: SidebarItem[] = [
  { label: 'sidebar.dashboard', icon: LayoutDashboard, path: '/' },
  {
    label: 'sidebar.products', icon: Package,
    children: [
      { label: 'sidebar.products.catalog', icon: List, path: '/products' },
      { label: 'sidebar.products.import', icon: Upload, path: '/products/import' },
      { label: 'sidebar.products.context', icon: Brain, path: '/products/bot-context' },
    ],
  },
  {
    label: 'sidebar.videos', icon: Video,
    children: [
      { label: 'sidebar.videos.studio', icon: Wand2, path: '/videos/studio' },
      { label: 'sidebar.videos.souls', icon: User, path: '/videos/souls' },
      { label: 'sidebar.videos.jobs', icon: Clock, path: '/videos/jobs' },
      { label: 'sidebar.videos.credits', icon: Coins, path: '/videos/credits' },
    ],
  },
  {
    label: 'sidebar.whatsapp', icon: MessageCircle,
    children: [
      { label: 'sidebar.whatsapp.inbox', icon: Inbox, path: '/whatsapp/inbox' },
      { label: 'sidebar.whatsapp.bot', icon: Bot, path: '/whatsapp/bot' },
      { label: 'sidebar.whatsapp.contacts', icon: Users, path: '/whatsapp/contacts' },
      { label: 'sidebar.whatsapp.broadcasts', icon: Megaphone, path: '/whatsapp/broadcasts' },
      { label: 'sidebar.whatsapp.status', icon: Circle, path: '/whatsapp/status' },
      { label: 'sidebar.whatsapp.templates', icon: FileText, path: '/whatsapp/templates' },
    ],
  },
  {
    label: 'sidebar.social', icon: Share2,
    children: [
      { label: 'sidebar.social.accounts', icon: Link2, path: '/social/accounts' },
      { label: 'sidebar.social.calendar', icon: Calendar, path: '/social/calendar' },
      { label: 'sidebar.social.posts', icon: FileImage, path: '/social/posts' },
      { label: 'sidebar.social.drafts', icon: Edit, path: '/social/drafts' },
    ],
  },
  {
    label: 'sidebar.campaigns', icon: Target,
    children: [
      { label: 'sidebar.campaigns.list', icon: List, path: '/campaigns' },
      { label: 'sidebar.campaigns.kanban', icon: LayoutGrid, path: '/campaigns/kanban' },
    ],
  },
  {
    label: 'sidebar.analytics', icon: BarChart3,
    children: [
      { label: 'sidebar.analytics.overview', icon: TrendingUp, path: '/analytics' },
      { label: 'sidebar.analytics.social', icon: Share2, path: '/analytics/social' },
      { label: 'sidebar.analytics.whatsapp', icon: MessageCircle, path: '/analytics/whatsapp' },
      { label: 'sidebar.analytics.exports', icon: Download, path: '/analytics/exports' },
    ],
  },
  {
    label: 'sidebar.billing', icon: CreditCard,
    children: [
      { label: 'sidebar.billing.subscription', icon: Star, path: '/billing/subscription' },
      { label: 'sidebar.billing.credits', icon: Coins, path: '/billing/credits' },
      { label: 'sidebar.billing.invoices', icon: FileText, path: '/billing/invoices' },
      { label: 'sidebar.billing.payment', icon: Wallet, path: '/billing/payment-methods' },
    ],
  },
  {
    label: 'sidebar.team', icon: Users,
    children: [
      { label: 'sidebar.team.members', icon: Users, path: '/team/members' },
      { label: 'sidebar.team.invitations', icon: UserPlus, path: '/team/invitations' },
      { label: 'sidebar.team.roles', icon: Shield, path: '/team/roles' },
    ],
  },
  {
    label: 'sidebar.settings', icon: Settings,
    children: [
      { label: 'sidebar.settings.workspace', icon: Building, path: '/settings/workspace' },
      { label: 'sidebar.settings.profile', icon: User, path: '/settings/profile' },
      { label: 'sidebar.settings.integrations', icon: Plug, path: '/settings/integrations' },
      { label: 'sidebar.settings.api', icon: Code, path: '/settings/api' },
    ],
  },
  {
    label: 'sidebar.admin', icon: ShieldCheck, requireGlobalRole: 'super_admin',
    children: [
      { label: 'sidebar.admin.dashboard', icon: LayoutDashboard, path: '/admin' },
      { label: 'sidebar.admin.users', icon: Users, path: '/admin/users' },
      { label: 'sidebar.admin.workspaces', icon: Building, path: '/admin/workspaces' },
      { label: 'sidebar.admin.plans', icon: Tag, path: '/admin/plans' },
      { label: 'sidebar.admin.pricing', icon: DollarSign, path: '/admin/pricing' },
      { label: 'sidebar.admin.audit', icon: FileSearch, path: '/admin/audit' },
      { label: 'sidebar.admin.config', icon: Cog, path: '/admin/config' },
    ],
  },
]

const STORAGE_KEY = 'sidebar:open-groups'

export const Sidebar = () => {
  const user = useAppSelector(selectCurrentUser)
  const [openGroups, setOpenGroups] = useState<Set<string>>(() => {
    try {
      const stored = localStorage.getItem(STORAGE_KEY)
      return stored ? new Set(JSON.parse(stored) as string[]) : new Set()
    } catch { return new Set() }
  })

  const toggleGroup = (label: string) => {
    setOpenGroups((prev) => {
      const next = new Set(prev)
      next.has(label) ? next.delete(label) : next.add(label)
      try { localStorage.setItem(STORAGE_KEY, JSON.stringify([...next])) } catch {}
      return next
    })
  }

  const visibleItems = SIDEBAR_ITEMS.filter(
    (item) => !item.requireGlobalRole || user?.globalRole === item.requireGlobalRole,
  )

  return (
    <aside className="w-64 border-r bg-background flex flex-col h-screen">
      <div className="p-4 border-b"><Logo /></div>
      <nav className="flex-1 overflow-y-auto p-2 space-y-1">
        {visibleItems.map((item) => (
          <SidebarItemComponent
            key={item.label}
            item={item}
            isOpen={openGroups.has(item.label)}
            onToggle={() => toggleGroup(item.label)}
          />
        ))}
      </nav>
      <div className="border-t p-3"><WorkspaceSwitcher /></div>
    </aside>
  )
}

const SidebarItemComponent = ({
  item, isOpen, onToggle,
}: { item: SidebarItem; isOpen: boolean; onToggle: () => void }) => {
  const { t } = useTranslation()
  const Icon = item.icon

  if (!item.children) {
    return (
      <NavLink
        to={item.path!}
        end
        className={({ isActive }) => cn(
          'flex items-center gap-3 px-3 py-2 rounded-md text-sm transition-colors',
          isActive ? 'bg-primary/10 text-primary font-medium' : 'hover:bg-muted',
        )}
      >
        <Icon className="h-4 w-4" />
        <span>{t(item.label)}</span>
      </NavLink>
    )
  }

  return (
    <div>
      <button
        type="button"
        onClick={onToggle}
        className="w-full flex items-center justify-between px-3 py-2 rounded-md text-sm hover:bg-muted transition-colors"
        aria-expanded={isOpen}
      >
        <div className="flex items-center gap-3">
          <Icon className="h-4 w-4" />
          <span>{t(item.label)}</span>
        </div>
        <ChevronDown className={cn('h-4 w-4 transition-transform', isOpen && 'rotate-180')} />
      </button>
      {isOpen && (
        <div className="ml-4 mt-1 space-y-1 border-l pl-2">
          {item.children.map((child) => {
            const ChildIcon = child.icon
            return (
              <NavLink
                key={child.path}
                to={child.path!}
                end
                className={({ isActive }) => cn(
                  'flex items-center gap-3 px-3 py-1.5 rounded-md text-sm transition-colors',
                  isActive
                    ? 'bg-primary/10 text-primary font-medium'
                    : 'text-muted-foreground hover:bg-muted hover:text-foreground',
                )}
              >
                <ChildIcon className="h-3.5 w-3.5" />
                <span>{t(child.label)}</span>
              </NavLink>
            )
          })}
        </div>
      )}
    </div>
  )
}
```

### Persistance & mobile

- L'état d'ouverture est persisté dans `localStorage` (clé `sidebar:open-groups`)
- Sur mobile, la sidebar est dans un `Sheet` (shadcn) ouvert par un bouton hamburger dans la topbar

---

## 8. Flux end-to-end

### Exemple : créer un produit

```
1. User remplit le formulaire (RHF + zodResolver(createProductSchema))
   ↓
2. handleSubmit → dispatch(createProduct(command))
   ↓
3. createAppAsyncThunk invoque extra.productGateway.create()
   ↓
4. HttpProductGateway → http.post('/products', payload)
   ↓
5. FetchHttpProvider → fetch(API_URL + '/products')
   Headers: Authorization Bearer, X-Workspace-Id
   ↓
6. NestJS → JwtAuthGuard → WorkspaceGuard → PoliciesGuard
   ↓
7. ProductController.create → CreateProductHandler.execute()
   ↓
8. DrizzleProductRepository.create() → INSERT INTO products RETURNING *
   ↓
9. EventBus emit ProductCreatedEvent
   → ProductCreatedListener envoie email Nodemailer
   → AnalyticsListener increment counter
   ↓
10. Response DTO (snake_case) → toCamelCase() côté FE → entity adapter upsert
   ↓
11. UI redirect /products/:id (currentId set)
```

---

## 9. Diagramme d'architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                              UTILISATEUR                                 │
│              (Browser, Mobile WhatsApp, Stripe/CinetPay)                 │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                     TRAEFIK (Reverse Proxy + TLS)                        │
│  adforge.com → web  |  api.adforge.com → api  |  /webhooks → api        │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
        ┌───────────────────────────┼───────────────────────────────┐
        ▼                           ▼                                ▼
┌──────────────┐         ┌─────────────────────┐         ┌──────────────────┐
│  Frontend    │         │   NestJS API        │         │   Workers        │
│  (Nginx)     │◄────────┤   • REST + WS        ├────────►│  • WhatsApp      │
│  React Vite  │         │   • JWT + ABAC       │         │  • Publisher     │
│              │         │   • Multi-tenant     │         │  • Higgsfield    │
│              │         │   • Drizzle ORM      │         │  • Drizzle ORM   │
└──────────────┘         └─────────────────────┘         └──────────────────┘
                                    │                              │
                ┌───────────────────┴───────────────┐              │
                ▼                                   ▼              │
        ┌──────────────┐                   ┌──────────────┐        │
        │ PostgreSQL   │                   │    Redis     │◄───────┘
        │ + pgvector   │                   │ BullMQ+Cache │
        │ (dockerisé)  │                   │ (dockerisé)  │
        └──────────────┘                   └──────────────┘

   Tiers externes :
   • Higgsfield (vidéo IA)               • Stripe / CinetPay (paiements)
   • OpenRouter (LLM)                    • Cloudflare R2 (médias)
   • Whisper / Deepgram (STT)            • Brevo / Resend (SMTP)
   • OpenAI TTS / ElevenLabs (TTS)       • Sentry (erreurs)
   • Meta Graph API (FB + IG)            • UptimeRobot (monitoring)
   • TikTok Content Posting API
```

Voir **04-SERVICES-EXTERNES.md** pour la configuration détaillée de chaque service tiers.
