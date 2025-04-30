
mk.bundle 负责 Bundle 资源的加载/重载，以及对 Scene 的管理

<!-- more -->

## 使用

### set

set 接口是为了暂存 bundle 数据，用于在使用 load 的时候可以只传递 bundle 名即可加载远程 Bundle

set 可以调用多次

### Bundle

#### 加载

```ts
mk.bundle.load("xxx")
```

#### 重载（热更）

```ts
mk.bundle.reload({ ... })
```

reload 时会自动更新 bundle 的脚本及资源，用于替代 manifest 的热更方式

### Scene

#### 加载

```ts
mk.bundle.load_scene("xxx", { bundle_s: "bundle名" })
```

#### 预加载

```ts
mk.bundle.load_scene("xxx", { bundle_s: "bundle名", preload_b: true })
```