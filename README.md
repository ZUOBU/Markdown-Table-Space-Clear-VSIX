## 功能
1. 用于清理Markdown文件中表格内的多余空格；
2. 将 --- 限制为 3 个破折号；
3. 可选择仅清理选中部分。

## 如何使用
在Markdown文件中，右键点击，选择`Markdown Table Space Clear`或`Markdown Table Space Clear (selected)`即可。

## 示例转换

**格式化前：**
```markdown
|  Name   |   Age    |
|---------|----------|
| Alice   |    25    |
```

**格式化后：**
```markdown
| Name | Age |
| --- | --- |
| Alice | 25 |
```