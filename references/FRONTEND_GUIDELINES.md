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
- 前端给主表控件赋值前，必须确认该控件在流程设计或表单设置-字段权限中处于可写状态；字段权限只读的控件，前端赋值提交后不会入库（氚云已知平台缺陷）。代码 `SetReadonly(true)` 只改变界面可编辑状态，不改变字段权限，详见下文「主表控件赋值」。

## 主表控件赋值

### 两种“只读”必须区分

| 只读来源 | 对前端 `SetValue()` 的影响 |
| --- | --- |
| 「表单设置-字段权限」或流程节点字段权限中配置为只读 | 提交时该值**不会入库**，界面仍显示、不报错，属于氚云平台缺陷 |
| 字段权限保持可写，在代码里调用 `SetReadonly(true)` 设置界面只读 | 提交时**正常入库**，不触发上述缺陷 |

因此业务既要“代码赋值”又要“用户不可改”时，标准做法是：**字段权限保持可写，赋值后用 `SetReadonly(true)` 做界面只读**，不要改字段权限配置。若控件同时受字段权限配置只读，则该缺陷依然存在，与代码里是否调用 `SetReadonly` 无关。

- 前端给子表整行数据赋值，或给子表内控件赋值，不受该缺陷影响，无需为此调整可写配置。
- 每个主表控件赋值位置的上方必须加中文注释，文案固定为：

```javascript
// 请在流程设计或表单设置-字段权限中打开 表单名称-字段名称 控件可写，否则提交后赋值不会入库
```

- 需要用代码做界面只读时，在赋值语句后紧接 `SetReadonly(true)`，并在注释中说明「由代码设置只读」，让后续维护者知道该只读来自代码而非字段权限。
- 交付涉及主表控件赋值的前端代码时，必须同时做两件事：一是在赋值代码旁加中文注释，二是在回复的最后单独列出提醒；两处文案统一为「请在流程设计或表单设置-字段权限中打开 XX 控件可写，否则提交后赋值不会入库」，其中 XX 替换为具体的“表单名称-字段名称”。不得只加代码注释而不在回复末尾提醒，也不得省略或合并该提醒。若该控件是需要代码设置界面只读的场景，提醒时补充说明：只需字段权限保持可写，界面只读用 `SetReadonly` 实现，无需把字段权限改成只读。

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
