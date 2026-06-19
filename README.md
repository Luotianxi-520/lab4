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

## 代码评审记录

### PR #1: feat/deadline (Alice → master)

**评审人**: Bob  
**评审日期**: 2026-06-12

| # | 意见 | 严重程度 | 处理 |
|---|------|----------|------|
| 1 | `add_task(title, deadline=None)` — deadline 参数缺少格式校验，用户传入 "2026-13-01" 这样无效日期会静默存储。建议使用 `datetime.strptime()` 校验格式。 | 中 | 已修复：添加 `datetime.strptime(deadline, "%Y-%m-%d")` 校验，无效格式给出提示 |
| 2 | `handle_add` 中 `--deadline` 的解析逻辑用 `enumerate` 遍历 `sys.argv`，如果用户写 `--deadline` 但忘记给值，会越界。建议改用 `argparse` 或加边界检查。 | 中 | 已修复：增加了 `i + 1 < len(args)` 检查，缺少值时提示用户 |

### PR #2: feat/priority (Bob → master)

**评审人**: Alice  
**评审日期**: 2026-06-12

| # | 意见 | 严重程度 | 处理 |
|---|------|----------|------|
| 1 | `add_task` 中 priority 的合法值没有枚举约束，用户可以传入任意字符串。建议定义 `PRIORITY_VALUES = {"high", "medium", "low"}` 并校验。 | 高 | 已修复：添加了值域校验，非法值给出提示 |
| 2 | `list_tasks` 显示时 priority 的彩色输出方案在 Windows CMD 下可能不兼容，建议先用纯文本标记 `[high]` 代替 ANSI 颜色。 | 低 | 已采纳：改用纯文本标记，后续版本可加 `--color` 选项 |

### PR #3: feat/filter-status (Alice → master)

**评审人**: Bob  
**评审日期**: 2026-06-12

| # | 意见 | 严重程度 | 处理 |
|---|------|----------|------|
| 1 | `--status` 的值应该用 `choices=["todo", "done"]` 约束，当前接受任意字符串，`--status invalid` 会静默返回空列表，用户无法区分"真的没任务"和"参数写错了"。 | 高 | 已修复 |

### PR #4: feat/edit-title (Bob → master)

**评审人**: Alice  
**评审日期**: 2026-06-12

| # | 意见 | 严重程度 | 处理 |
|---|------|----------|------|
| 1 | `edit_task` 修改标题后没有记录修改时间，建议增加 `updated_at` 字段。 | 低 | 记入 backlog，本迭代不实现 |
| 2 | 空字符串作为新标题没有校验，会在 `edit_task` 中创建空标题任务。建议复用 `add_task` 的校验逻辑。 | 高 | 已修复：添加空标题校验 |

## PR 流程说明

1. 开发者从 master 拉出 feature 分支：`git checkout -b feat/xxx`
2. 在分支上完成开发 + 测试，提交代码
3. 推送分支到远程：`git push origin feat/xxx`
4. 在 GitHub 上创建 Pull Request，填写功能说明和测试情况
5. 另一名团队成员进行代码评审，提出不少于 2 条具体意见
6. 开发者根据评审意见修改代码，回复每条意见的处理结果
7. 所有评审意见解决后，评审人 Approve
8. 合并到 master 并删除 feature 分支

## 实验反思

**问题：为什么要保留"历史记录"和"版本边界"？**

这次实验中切分支 → 提交 → 合并的流程体现了版本控制的几个核心价值：

1. **可追溯**：`git log --oneline --graph` 一眼看清谁在什么时候做了什么，commit message 的 `feat:` / `test:` / `fix:` 前缀让变更类型一目了然。

2. **可回滚**：如果 deadline 功能上线后有 bug，可以 revert 它的合并 commit (`5664c5c`)，不影响其他三个功能。

3. **冲突可记录**：当 Alice 和 Bob 同时修改 `add_task()` 时，Git 拒绝自动合并。这是好事——Git 没有猜错合并结果，而是让人类显式决策。冲突解决 commit (`909f048`) 本身就是一份"如何组合两个功能"的设计文档。

4. **分支即隔离**：每个功能在自己的分支上开发、测试，互不干扰。`feat/deadline` 在独立分支通过了全部 25 个测试后才合并，合并后 35 个测试全部通过——分支保证了主线随时可发布。
