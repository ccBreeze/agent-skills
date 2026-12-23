# Monorepo：先找工作区，再找模块

用实际声明的包名或应用目录标明归属，再补能定位的模块名。没有既有约定时，模块名用小写，省略 `src` 和扩展名。

| 改动对象 | 推荐 scope（示例） |
| --- | --- |
| 共享包 `@packages/components` 的 `src/Modal` | `@packages/components/modal` |
| 子应用自有的 Modal 组件 | `apps/vue3-history/components/modal` |
| 同一应用的 Modal 页面 | `apps/vue3-history/views/modal` |

上表的包名和路径只是示例。无包名的服务用真实服务名或目录；其他包只是跟进调用时，scope 跟核心模块走。整个包的共同行为才用包名，改工作区配置才用 `workspace`。
