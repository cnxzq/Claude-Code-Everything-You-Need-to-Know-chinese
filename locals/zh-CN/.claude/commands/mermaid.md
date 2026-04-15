创建一个 mermaid 图表，表示所有 SQL 及其实体关系。即实体关系图。在图表中包含每个表的属性。

有 2 个 SQL 文件位于 `lana/app/migrations/`

为每个 SQL 文件创建一个 mermaid 图表。一个在 `docs/lana.md`，另一个在 `docs/cala.md`

确保 mermaid 可以通过运行 `npx -p @mermaid-js/mermaid-cli mmdc -i docs/{lana|cala}.md -o test.md` 编译

完成后，验证 `.sql` 迁移文件中的每个实体都出现在 mermaid 文件中

另外，你可以删除 `test.md`，我们只想使用 `mmdc` 验证生成的代码可以编译
