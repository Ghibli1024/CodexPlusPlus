# CodexPlusPlus 开发归档

这里记录本次开发收尾时可以恢复的代码和构建环境。

| 已在 Fork 上的开发分支 | 固定提交 |
| --- | --- |
| `codex/fix-stepwise-chinese-output` | `4ae36b1ed855db8e90c1ac08b0570716c04f1e37` |
| `codex/fix-floating-panel-content-visibility` | `62a827e3481f60122c9b936869daba442e8ff0a2` |

## 构建环境

后端为 Rust，依赖以 `Cargo.lock` 为准。管理工具为 Tauri 前端，依赖固定在 `apps/codex-plus-manager/package-lock.json`。具体平台要求沿用仓库 README。先从上表选定要恢复的版本，再按以下命令安装或检查依赖。

```sh
npm --prefix apps/codex-plus-manager ci
npm --prefix apps/codex-plus-manager run check
cargo fmt --all -- --check
cargo test
```

## Stepwise 的历史草稿

三个草稿都以 `bbc8d58c27d4b3b2cdcd15218140bd44a4fba207` 为基线。每份补丁都在独立 Git 索引上验证，应用后的文件树与草稿原文件树完全一致。

| 原草稿提交 | 文件树 SHA | 补丁 |
| --- | --- | --- |
| `0096b8a0dd4f10da4edc57feccb4fe78fdc976e2` | `ec1c0c87b441fad3550f1486de3cbd3ec51f9248` | [stepwise-0096b8a0.patch](stepwise-0096b8a0.patch) |
| `289ed9bc70cb41eb4912d888225db6cb2232a9ef` | `fdc66f18ffacef2e541ba240e54d11b666205712` | [stepwise-289ed9bc.patch](stepwise-289ed9bc.patch) |
| `8883f2d4e6ad7b3b3163bee309f3cab70d9459c8` | `ab5c1dbbdb99c86896f6d92b8efede8e857bffdf` | [stepwise-8883f2d4.patch](stepwise-8883f2d4.patch) |

恢复草稿时，在干净的临时工作树检出基线，然后运行 `git apply --index <补丁路径>`。补丁需要使用上表对应的基线和补丁文件。
