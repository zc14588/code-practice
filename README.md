# 代码练习

平时练习的 Python / Java / C 代码，顺便把 Git 与 GitHub 的完整工作流走熟。

## 文件说明

| 文件 | 作用 |
| --- | --- |
| `hello.py` | 环境自检程序，验证 Python 与 VS Code 是否配好 |
| `.gitignore` | 忽略规则（编译产物、IDE 目录、虚拟环境等） |
| `.gitattributes` | 统一换行符，避免 Windows / Linux 互相污染 |
| `.editorconfig` | 统一缩进、编码、末尾空行 |
| `LICENSE` | MIT 开源许可证 |

## 环境

- Python 3.10 及以上
- VS Code + Python、Code Runner 扩展
- Git 2.56 及以上

## 运行

```bash
python hello.py
```

在 VS Code 里也可以直接按 `Ctrl+Alt+N` 运行。

## 提交信息规范

统一写成 `类型: 描述`，一眼能看出这次改了什么：

- `feat` 新增功能或文件
- `fix` 修复问题
- `docs` 文档改动
- `refactor` 重构，不改功能
- `chore` 配置、依赖等杂项
- `test` 测试相关

例子：`feat: 添加 IP 子网计算练习`

## 学习进度

- [x] 仓库初始化并推送到 GitHub
- [x] 全局忽略规则、换行符与编码规范
- [ ] 分支创建、切换、合并、删除
- [ ] 标签（tag）与版本管理
- [ ] Pull Request 流程
- [ ] GitHub Actions 自动化

## 许可证

本项目基于 [MIT](LICENSE) 许可证开源。
