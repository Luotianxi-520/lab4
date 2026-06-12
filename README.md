# CampusTask — 版本管理与团队协作（Git）

模拟 2 人团队（Alice & Bob）使用 Git 分支协作开发四个新功能，经历完整的"分支开发 → 合并冲突 → 解决冲突"流程。

## 项目结构

```
实验四/
├── main.py           # 入口
├── cli.py            # 命令行接口（支持 deadline/priority/edit/filter）
├── task_manager.py   # 业务逻辑（合并所有功能）
├── storage.py        # JSON 持久化
├── tests/            # 35 个测试用例
└── .venv/
```

## Git 分支记录

```
*   820350c merge: feat/edit-title
|\
| * 5a55c55 test: add tests for edit feature
| * 2a4fdec feat: add edit command to CLI
| * b3fb6d1 feat: add edit_task function          ← Bob 的 edit-title 分支
* |   463e330 merge: feat/filter-status
|\ \
| * | e40c4c4 test: add tests for status filter
| * | 5fc2e29 feat: add --status option to CLI
| * | 958b202 feat: add status filter              ← Alice 的 filter-status 分支
| |/
* |   909f048 merge: resolve conflict              ← 冲突解决提交
|\ \
| * | 2458a53 test: add tests for priority
| * | 2cd069c feat: add --priority option
| * | 9ea66df feat: add priority field             ← Bob 的 priority 分支
| |/
* | 5664c5c test: add tests for deadline
* | 90e7cd6 feat: add --deadline option
* | 97cae49 feat: add deadline field               ← Alice 的 deadline 分支
|/
* 3af6843 chore: initial commit                    ← 实验三代码基线
```

## 四人功能清单

| 开发者 | 分支 | 功能 | 新增命令 |
|--------|------|------|----------|
| Alice | `feat/deadline` | 截止日期字段 | `add --deadline YYYY-MM-DD` |
| Bob | `feat/priority` | 优先级字段 | `add --priority high\|medium\|low` |
| Alice | `feat/filter-status` | 按状态过滤 | `list --status done\|todo` |
| Bob | `feat/edit-title` | 修改任务标题 | `edit <id> <新标题>` |

## 合并冲突记录

### 冲突产生

合并策略：先将 Alice 的 `feat/deadline` 并入 master（成功），再将 Bob 的 `feat/priority` 并入 master（**冲突**），因为两个分支修改了相同的代码区域：

| 文件 | 冲突点 | 原因 |
|------|--------|------|
| `task_manager.py` | `add_task()` 函数签名和函数体 | 双方都添加了可选参数和条件字段 |
| `cli.py` | `handle_add()` 和 `handle_list()` | 双方都修改了参数解析和显示格式 |
| `tests/test_task_manager.py` | 文件末尾 | 双方都在末尾追加了测试函数 |

### 冲突解决（commit `909f048`）

```python
# task_manager.py: 合并两个参数
def add_task(title, deadline=None, priority=None):  # 同时接受两个可选参数
    ...
    if deadline:
        task["deadline"] = deadline
    if priority:
        task["priority"] = priority

# cli.py: 解析 --deadline 和 --priority，合并显示
for i, arg in enumerate(args):
    if arg == "--deadline" and i + 1 < len(args):
        deadline = args[i + 1]
    elif arg == "--priority" and i + 1 < len(args):
        priority = args[i + 1]

# tests: 保留两组测试，用分节注释分隔
```

### 后续合并

`feat/filter-status` 和 `feat/edit-title` 均自动合并，无冲突——因为它们修改的代码区域与已合并分支不重叠。

## 使用方法

```bash
# 添加任务（支持 deadline 和 priority）
python main.py add "提交实验报告" --deadline 2026-06-30 --priority high

# 添加普通任务
python main.py add "复习高数"

# 查看全部任务
python main.py list

# 按状态过滤
python main.py list --status todo

# 修改任务标题
python main.py edit 1 "修改后的标题"

# 其他命令
python main.py done 1
python main.py delete 2
python main.py search "实验"
python main.py stats
```

## 运行测试

```bash
.venv/Scripts/python -m pytest tests/ -v
# 35 passed in 0.55s
```

## 实验反思

**问题：为什么要保留"历史记录"和"版本边界"？**

这次实验中切分支 → 提交 → 合并的流程体现了版本控制的几个核心价值：

1. **可追溯**：`git log --oneline --graph` 一眼看清谁在什么时候做了什么，commit message 的 `feat:` / `test:` / `fix:` 前缀让变更类型一目了然。

2. **可回滚**：如果 deadline 功能上线后有 bug，可以 revert 它的合并 commit (`5664c5c`)，不影响其他三个功能。

3. **冲突可记录**：当 Alice 和 Bob 同时修改 `add_task()` 时，Git 拒绝自动合并。这是好事——Git 没有猜错合并结果，而是让人类显式决策。冲突解决 commit (`909f048`) 本身就是一份"如何组合两个功能"的设计文档。

4. **分支即隔离**：每个功能在自己的分支上开发、测试，互不干扰。`feat/deadline` 在独立分支通过了全部 25 个测试后才合并，合并后 35 个测试全部通过——分支保证了主线随时可发布。
