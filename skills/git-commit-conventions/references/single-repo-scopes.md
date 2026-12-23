# 单体仓库：直接用模块名

一般不加仓库名、包名或 `apps/` 前缀。优先沿用项目已有的领域名，否则用小写模块名，省略 `src` 和扩展名。

- 身份验证逻辑用 `auth`；ESLint 配置用 `eslint`，不笼统写 `src` 或 `config`。
- 只有一个 Modal 模块时用 `modal`；组件与页面同名时，才区分 `components/modal` 和 `views/modal`。
