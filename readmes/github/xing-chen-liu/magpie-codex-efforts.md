# Codex Efforts · Codex 思考档位

在 Magpie 里手动切换 Codex 桌面版的思考档位菜单。支持预览和还原，无需定时任务或后台轮询。

## 安装

需要 Python 3.11+ 和可从 PATH 调用的 Magpie CLI。先在 Magpie 中接入 Codex 桌面版并选择模型。已在 Windows、Magpie 0.1.8194 和 Codex 0.180 系列后端验证，其他平台尚未实测。

```sh
magpie plugin add github:xing-chen-liu/magpie-codex-efforts
```

打开 Magpie → Agent 页面底部的 **Codex 思考档位**，也可从设置的插件面板打开。首次安装后若看不到面板，请重新打开 Magpie。

| 操作 | 结果 |
| --- | --- |
| 预览变化 | 预览“立即同步”将新增、移除或改变多少个条目，不写入 Codex。过滤数按模型逐个累计。 |
| 立即同步 | 读取 Magpie 提供给 Codex 的模型和档位，按供应商分别显示。添加或删除模型后请再点一次。 |
| 启用 Codex 全档位 | 为所有可见模型提供 low、medium、high、xhigh、max、ultra、persistent 七档，目录默认 high。再次选择“立即同步”即可切回。 |
| 高级设置 → 恢复原目录 | 10 秒内点两次，切回首次启用前的目录。若此前使用旧版过滤目录，则恢复该目录。卸载前请先恢复。 |

切换后请完全退出并重新打开 Codex。插件保留已有的全局默认值和会话选择。显示七档不会改变供应商支持的推理预算，网关可能将多个选项映射到同一档。Ultra 和 Persistent 的实际行为还取决于 Codex 版本和模型能力。

## 文件与权限

- 点击按钮时，Magpie 的插件宿主调用本机 Python，读取本机网关的模型列表和 `magpie models codex` 输出。插件没有模型推理请求，不收集对话或上传配置。请仅在可信的本机 Magpie 环境使用。
- 默认使用 `~/.codex` 或宿主的 `CODEX_HOME`。首次写入会备份原目录内容至 `magpie-efforts-backup/original.json`，生成 `magpie-efforts.json`，仅切换 `config.toml` 中的 `model_catalog_json`。插件目录需可写，用于保存最近操作状态。
- 支持相对文件名 `magpie-desktop-models.json` 和旧版 `magpie-filtered-models.json`。不接管其他自定义目录。网关与 CLI 不一致时会停止同步。使用自定义网关鉴权、非标准路径或不同 CLI 输出格式时可能不兼容。
- 若插件无法加载，先关闭 Codex，核对上述备份中的 name 及原目录文件，再将 `model_catalog_json` 恢复为对应文件名。保留备份直到验证成功。
- 运行 `python -B -m unittest` 可在临时目录执行离线测试。运行 `python -I -S -B efforts.py preview` 可检查本机环境。

## English

A manual reasoning-level picker for Codex Desktop in Magpie. Install with the command above. Requires Python 3.11+, the Magpie CLI on PATH and a local gateway. Tested on Windows. Use **Preview** to inspect changes, **Sync now** to follow Magpie, or **Enable all Codex levels** to list seven choices for every visible model. This changes the menu, not upstream capabilities. Restart Codex after applying changes. Use **Advanced → Restore** twice before uninstalling. The first switch backs up the previous catalog and redirects only the catalog path. Existing global effort preferences are preserved.
