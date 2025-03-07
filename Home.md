
## [顯示錯誤層級的設定](https://github.com/daniel-qa/Visual-Studio/wiki/%E9%A1%AF%E7%A4%BA%E9%8C%AF%E8%AA%A4%E5%B1%A4%E7%B4%9A%E7%9A%84%E8%A8%AD%E5%AE%9A)

## [快捷鍵衝突](https://github.com/daniel-qa/Visual-Studio/wiki/%E5%BF%AB%E6%8D%B7%E9%8D%B5%E8%A1%9D%E7%AA%81)

## [Git](https://github.com/daniel-qa/Visual-Studio/wiki/VS-Git)

## [VS 處理合併衝突的合併編輯器](https://github.com/daniel-qa/Visual-Studio/wiki/VS-%E8%99%95%E7%90%86%E5%90%88%E4%BD%B5%E8%A1%9D%E7%AA%81%E7%9A%84%E5%90%88%E4%BD%B5%E7%B7%A8%E8%BC%AF%E5%99%A8)


## 忽略 javascript 錯誤

**取消勾选异常类型：表示忽略这种类型的异常，调试器不会因为它中断代码**。

## 在 Microsoft Visual Studio Community 2022 中忽略特定 JavaScript 错误

如果希望在调试 JavaScript 代码时忽略特定的错误（如 `TypeError: Cannot read properties of undefined (reading 'nextSibling')`），可以通过以下方法实现：

---

### 方法 1：配置 Visual Studio 的调试选项

Visual Studio 调试器允许通过异常设置忽略特定类型的 JavaScript 异常。

#### 步骤

1. **打开 Exception Settings 面板**：
   - 在 Visual Studio 中，依次点击菜单 **Debug → Windows → Exception Settings**。

2. **配置异常设置**：
   - 在 **Exception Settings** 面板中，展开 **JavaScript Runtime Exceptions**。
   - 找到并取消选中与错误相关的异常类型（例如，`TypeError`）。

3. **手动添加自定义异常**（可选）：
   - 如果找不到对应的异常类型，可以右键单击 **Exception Settings** 面板，选择 **Add Exception**。
   - 输入错误的相关信息（如错误名称或描述），以便调试器忽略此类错误。

![](https://github.com/daniel-qa/Visual-Studio/blob/main/PIC/VS%20Debug%20%E7%9A%84%20Exceptions%20%E8%A8%AD%E5%AE%9A.png?raw=true)

---

通过上述设置，调试器在遇到指定的异常时将不再中断执行，帮助你更专注于代码逻辑的其他部分。



* **快速尋找**：

按 **Ctrl + , （逗號），這會打開搜尋框**。

然後可以**輸入檔案名的一部分，會顯示符合的檔案列表**。
