# 机器可读元数据说明

- `book.jsonld`：书籍实体，使用 `creditText` 保留“飞云零狼 整理编写”。
- `credit.json`：事实型署名关系，不强行映射为 `author` / `creator`。
- `glossary.jsonld`：正式术语表的 DefinedTermSet / DefinedTerm 表达。

当前不填：
- ISBN
- publisher
- datePublished
- sameAs
- Canonical URL

这些字段只有在事实正式确定后才补充。

当前不生成 `CITATION.cff`，避免把“整理编写”升级成作者关系。
