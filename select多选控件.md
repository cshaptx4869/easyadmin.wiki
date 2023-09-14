# xmSelect多选
> [https://maplemei.gitee.io/xm-select/#/component/options](https://maplemei.gitee.io/xm-select/#/component/options)

| 参数 | 说明 | 类型 | 是否必填 | 默认值 | 备注 |
| --- | --- | --- | --- | --- | --- |
| xm-select | 启用xmSelect | string | 是 |  | 必须作用再 select 元素上 |
| multiple | 开启多选模式 | string | 否 | | |
| xm-select-filterable | 开启搜索 | string | 否 | | |
| xm-select-size | 尺寸	| string | 否 | medium | | |
| xm-select-toolbar | 工具条 | string | 否 | | |

> 示例代码

```html
<select name="demo1" multiple xm-select xm-select-filterable xm-select-toolbar>
    <option value="1">北京</option>
    <option value="2" selected>上海</option>
    <option value="3">广州</option>
    <option value="4" selected>深圳</option>
    <option value="5">天津</option>
</select>
```
