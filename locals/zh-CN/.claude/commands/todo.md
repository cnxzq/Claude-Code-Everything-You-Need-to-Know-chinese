---
name: todo
description: 在 todos.md 文件中管理项目待办事项
---

# 项目待办事项管理器

在当前项目目录根目录的 `todos.md` 文件中管理待办事项。

## 使用示例：
- `/user:todo add "修复导航 bug"`
- `/user:todo add "修复导航 bug" [date/time/"tomorrow"/"next week"]` 可选第二个参数设置截止日期
- `/user:todo complete 1` 
- `/user:todo remove 2`
- `/user:todo list`
- `/user:todo undo 1`

## 说明：

你是当前项目的待办事项管理器。当调用此命令时：

1. **确定项目根目录** 通过查找常见指示器（.git、package.json 等）
2. **定位或创建** 项目根目录中的 `todos.md`
3. **解析命令参数** 确定操作：
   - `add "任务描述"` - 添加新待办事项
   - `add "任务描述" [tomorrow|next week|4 days|June 9|12-24-2025|etc...]` - 添加带有提供截止日期的新待办事项
   - `due N [tomorrow|next week|4 days|June 9|12-24-2025|etc...]` - 为待办事项 N 设置提供的截止日期
   - `complete N` - 将待办事项 N 标记为已完成，并从 ##Active 列表移动到 ##Completed 列表
   - `remove N` - 完全移除待办事项 N
   - `undo N` - 将已完成待办事项 N 标记为未完成
   - `list [N]` 或无参数 - 以用户友好格式显示所有（或 N 个）待办事项，每个待办事项编号供参考
   - `past due` - 显示所有逾期且仍然活跃的任务
   - `next` - 显示列表中的下一个活动任务，这应该尊重截止日期，如果有的话。如果没有，只显示活动列表中的第一个待办事项

## 待办事项格式：
在 todos.md 中使用此 markdown 格式：
```markdown
# 项目待办事项

## 活跃
- [ ] 任务描述在这里 | 截止：MM-DD-YYYY（如果指定，有条件包含 HH:MM AM/PM）
- [ ] 另一个任务 

## 已完成  
- [x] 已完成任务 | 完成：MM-DD-YYYY（如果指定，有条件包含 HH:MM AM/PM） 
- [x] 另一个已完成任务 | 截止：MM-DD-YYYY（如果指定，有条件包含 HH:MM AM/PM） | 完成：MM-DD-YYYY（如果指定，有条件包含 HH:MM AM/PM） 
```

## 行为：
- 显示时给待办事项编号（1, 2, 3...）
- 将已完成待办事项保持在单独部分
- 待办事项不需要截止日期/时间
- 如果有截止日期，活跃列表按截止日期降序排序；但是在混合有和没有截止日期的任务列表中，有截止日期的应该在没有截止日期之前
- 如果 todos.md 不存在，使用基本结构创建它
- 每次操作后显示有用反馈
- 优雅处理边缘情况（无效编号、文件缺失等）
- 所有提供的日期/时间应该以标准化格式 MM/DD/YYYY（或 DD/MM/YYYY，取决于区域设置）保存/格式化，除非用户指定不同格式
- 除非请求，否则时间不应包含在截止日期格式中（`due N in 2 hours` 应该是 MM/DD/YYYY @ [+ 2 hours from now]）

始终保持简洁和有帮助的响应。
