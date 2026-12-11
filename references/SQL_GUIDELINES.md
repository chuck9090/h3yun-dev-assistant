# SQL 规则

- SQL 仅用于查询、报表和高级数据源；禁止用 SQL 直接增删改业务数据或执行 DDL。
- 所有用户输入条件使用参数化查询。参数使用三参构造：`new H3.Data.Database.Parameter("@参数名", System.Data.DbType.实际类型, value)`；`DbType` 必须与值类型匹配，例如字符串用 `String`、整数用 `Int32`/`Int64`、小数用 `Decimal`、日期用 `DateTime`、布尔值用 `Boolean`。
- 后端使用 `engine.Query.QueryTable(sql, parameters.ToArray())`；参数集合为空时可传 `null`。
- 后端执行 SQL 查询时，SQL 语句必须压缩为单行字符串，不使用包含换行的多行字符串，避免因换行导致平台编译器报错。
- 氚云 `QueryTable` **不支持** SQL Server 的 `SELECT TOP n` 语法，取前 N 条必须使用 `LIMIT n`，写在 `ORDER BY` 之后，例如 `select ObjectId from i_表单编码 where Status = 1 order by ModifiedTime desc limit 1`；写成 `top` 会导致平台报错。
- 空值使用 `IS NULL` 或 `IS NOT NULL`，不使用 `= NULL`。
- 不确定表单编码、控件编码、表名或字段名时，先通过 SQL 排查工具读取项目中的 `cmax.json` 与相关 `fields.md`。
- 业务主表为 `i_表单编码`，子表为 `i_子表控件编码`，关联表单多选中间表为 `i_表单编码_关联表单多选控件编码` 或 `i_子表控件编码_关联表单多选控件编码`。
