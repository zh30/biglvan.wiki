Suggest to enable quickSuggestions for Markdown as shown below

```json
"[markdown]": {
    "editor.quickSuggestions": true
}
```

---
vscode 默认是禁用 markdown 文档的代码提示的，打开的方法需要进行以下操作：
1. 点击 vscode 左下角的齿轮图标（设置）。
2. 点击设置（Settings）。
3. 在顶部搜索框中搜索 markdown。
4. 找到最后几项中的 [markdown]。点击 `Edit in settings.json`。
5. 粘贴这段代码 `"editor.quickSuggestions": true`，然后保存。

就可以使用 Biglvan 的 markdown 的用户代码片段了。