# Parser

Parser 模块负责把 SQL 文本转换成结构化查询树

1. 词法分析器（scan.l）和语法解析器（gram.y，Bison 生成）将 SQL 语句解析为原始解析树（RawStmt）
2. 通过 parse analysis 进行名称解析、类型检查等语义分析，生成 Query 树供重写器与优化器使用
