
mk.bundle 负责 Bundle 资源的加载/重载，以及对 Scene 的管理

<!-- more -->

## Bundle

### Set

set 接口是为了暂存远程 bundle 配置，用于在使用 load 的时候可以只传递 bundle 名即可加载远程 Bundle

set 可以调用多次

```ts
mk.bundle.set({
	bundle_s: "bundle名",
	origin_s: "http://xxx",
	version_s: "bundle版本号"
});

// 后面调用 load 就不必传递远程 bundle 的 origin_s 和 version_s
mk.bundle.load("bundle名");
```

### 加载

```ts
mk.bundle.load("xxx")
```

### 重载（热更）

```ts
mk.bundle.reload({ ... })
```

reload 时会自动更新 bundle 的脚本及资源，用于替代 manifest 的热更方式, **支持原生/Web**

## Scene（场景）

### 加载

```ts
mk.bundle.load_scene("xxx", { bundle_s: "bundle名" })
```

***

### 预加载

```ts
mk.bundle.load_scene("xxx", { bundle_s: "bundle名", preload_b: true })
```