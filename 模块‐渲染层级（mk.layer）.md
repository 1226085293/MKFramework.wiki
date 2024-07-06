
继承于 `cc.Component`，用于控制同级节点之间的渲染顺序

<!-- more -->

## 属性面板

![1](https://github.com/1226085293/MKFramework/assets/45589707/de7c6db3-366e-4ecd-bf48-5cdd7568d98d)

### 层类型 (layer_type_n)
默认定义如下
- 内容
- 窗口
- 提示
- 引导
- 警告
- 加载

内容层最下，加载层最上，**定义于 (global_config.view.layer_type)**

每个层类型之间默认间隔为 100，**定义于 (global_config.view.layer_spacing_n)**

### 层级 (child_layer_n)
用于相同层类型间的细粒度划分，值越小越先渲染