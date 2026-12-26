# Monorepo：先找工作区，再找模块

用实际声明的包名或应用目录标明归属，再补能定位的模块名。没有既有约定时，保留实际路径的大小写，省略 `src` 和扩展名。

| 改动对象 | 推荐 scope（示例） |
| --- | --- |
| 共享包 `@packages/components` 的 `src/Modal` | `@packages/components/Modal` |
| 子应用的 `src/components/Modal` | `apps/vue3-history/components/Modal` |
| 同一应用的 `src/views/Modal` | `apps/vue3-history/views/Modal` |

上表的包名和路径只是示例。无包名的服务用真实服务名或目录；其他包只是跟进调用时，scope 跟核心模块走。整个包的共同行为才用包名，改工作区配置才用 `workspace`。
