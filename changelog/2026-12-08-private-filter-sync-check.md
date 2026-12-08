# 2026-12-08：私有过滤与同步链校验

- `scripts/translate.py` 在读取星标快照后先剔除 `private=true` 仓库，再进入翻译与缓存逻辑；同时丢弃已不在公开快照中的缓存 key，避免转私有项目的名称或描述进入翻译服务与公开缓存。
- `sync.yml` 在提交前直接运行 `python3 scripts/gen_index.py --check`，不再依赖自动 push 级联触发独立检查 workflow。
- 验证：`python3 -m py_compile scripts/translate.py scripts/gen_index.py`；`python3 scripts/gen_index.py --check`。
