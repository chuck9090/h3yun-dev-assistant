# 前端 ES5 规则

## 硬性规则

- `if`、`else if`、`else`、`for`、`for in`、`while`、`do while` 等控制流语句必须使用大括号，即使代码块中只有一条语句也不得省略；大括号采用 K&R 风格，与控制流语句同行。只调整既有代码格式时不得改变业务逻辑。
- 使用 `var` 和 `function`；禁止 `let`、`const`、箭头函数、`class`、`Promise`、`async/await`、解构、模板字符串和可选链。
- 不直接操作 DOM；控件仅使用氚云 API，例如 `GetValue()`、`SetValue()`、`SetVisible()`、`SetReadonly()`。
- `$.extend($.JForm, {...})` 只定义平台支持的事件入口。单一事件的辅助逻辑放在事件内部；跨事件复用时定义到带表单编码前缀的 `window` 方法。
- 如需使用匿名函数隔离单一事件的局部变量，匿名函数必须写在具体事件内部，并传入该事件的 `this`；不得用匿名函数包裹整个 `$.extend($.JForm, {...})`。推荐写法：

```javascript
$.extend($.JForm, {
    OnLoad: function () {
        (function (that) {
            // 当前事件的辅助逻辑、局部变量和事件绑定。
        }(this));
    },

    OnValidate: function (actionControl) {
        return true;
    }
});
```
- 不循环调用服务端接口；子表新增优先批量操作。
- 前端给主表控件赋值前，必须确认该控件已在流程设计或表单设置-字段权限中开启可写；只读控件上的前端赋值不会在提交时保存到数据库（氚云已知平台缺陷）。

## 主表控件赋值

- 前端通过 `SetValue()` 给主表控件赋值时，该控件必须已在流程设计或表单设置-字段权限中开启可写（可编辑）。若控件为只读，赋值后界面上能正常显示，但用户点击提交时该值不会被保存到数据库，且不报错，属于氚云平台缺陷，排查成本极高。
- 前端给子表整行数据赋值，或给子表内控件赋值，不受该缺陷影响，无需为此调整可写配置。
- 每个主表控件赋值位置的上方必须加中文注释，文案固定为：

```javascript
// 请在流程设计或表单设置-字段权限中打开 表单名称-字段名称 控件可写，否则提交后赋值不会入库
```

- 交付涉及主表控件赋值的前端代码时，必须同时做两件事：一是在赋值代码旁加中文注释，二是在回复的最后单独列出提醒；两处文案统一为「请在流程设计或表单设置-字段权限中打开 XX 控件可写，否则提交后赋值不会入库」，其中 XX 替换为具体的“表单名称-字段名称”。不得只加代码注释而不在回复末尾提醒，也不得省略或合并该提醒；若业务要求该控件对用户保持只读，须先说明该冲突并让用户确认处理方式，不得静默交付。

## 表单按钮

- 点击顺序：`OnValidate` -> `BeforeSubmit` -> 后端 `OnSubmit` -> `AfterSubmit`。
- 流程表单的 `Submit` 同时表示发起和同意。仅发起时执行的校验，必须结合 `ResponseContext` 判断新增、草稿或发起节点，不能只判断 `Submit`。
- 未说明发起节点被调整时，默认发起节点编码为 `Activity2`，可按以下结构判断：

```javascript
if (actionControl.Action == "Submit" && (
    $.SmartForm.ResponseContext.IsCreateMode ||
    $.SmartForm.ResponseContext.BizObjectStatus == 0 ||
    $.SmartForm.ResponseContext.ActivityCode == "Activity2"
)) {
    // 仅在流程发起时执行的校验。
}
```

- 自定义 Post 按钮在 `OnValidate` 中完成必要校验后返回 `false`，阻止平台默认提交。

## 列表按钮

- 列表按钮前置校验使用 `$.ListView.ActionPreDo`。
- 批量操作先校验选中行与数量上限，再传递选中 `ObjectId` 的 JSON 字符串。
