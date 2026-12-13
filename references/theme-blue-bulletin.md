# 公众号排版组件库 —— 蓝白通报

> **使用说明**：本组件库为「蓝白通报」主题，所有组件使用**内联样式**，可直接复制粘贴到微信公众号编辑器。
>
> **设计风格**：从一份教育系统会议通讯报道提炼。亮蓝专题条外覆白粗边框、蓝色细边框导语框、首行缩进的公文式正文、满宽现场图配灰色图注、浅蓝左竖条结语与右对齐四行落款。全直角、无阴影、无渐变，端正克制，机构通报气质。
>
> **微信兼容铁律**：所有"装饰性空元素"（白色细线、进度条填充、短横）内部必须放 `<span leaf=""><br></span>` 占位；所有文字节点用 `<span leaf="">` 包裹；高亮样式挂外层 `<span>`，不要把 `font-size`/`border-bottom` 打在 `<strong>` 上。

---

## 设计变量速查表

```
主色调：       #4A8DF6（亮蓝，专题条 / 章节条 / 数据条）
深蓝强调：     #2E7BD1（边框 / 左竖条 / 章节序号 / 引导文字）
浅蓝底：       #E9F2FE（结语 / 提示卡 / 引用底）
页面底：       #F3F6F9（浅灰蓝，全局底色）
正文色：       #3F3F3F
图注 / 注释：  #8A95A5
白色：         #FFFFFF（白粗边框 4~5px、条内文字）
浅蓝下划线：   #A7C9F5
正文字号：     16px
正文行高：     2
字间距：       1px
首行缩进：     2em（两端对齐）
图注字号：     13px
最大宽度：     677px
内容区边距：   0 20px（模块左右各 20px）
圆角：         0（全直角）
阴影：         无
```

字体栈：-apple-system,BlinkMacSystemFont,'PingFang SC','Microsoft YaHei',sans-serif

---

## 组件（按语义编组，共 45 个）

### 1. 蓝底白框刊头（hero-blue-frame）

```html
<section style="margin:24px 20px 0;">
<section style="padding:18px 10px 16px;background:#4A8DF6;border:5px solid #FFFFFF;text-align:center;"><p style="margin:0;font-size:22px;line-height:1.6;font-weight:bold;color:#FFFFFF;letter-spacing:2px;text-align:center;"><span leaf="">专题名称占位</span></p><section style="width:130px;height:2px;background:#FFFFFF;margin:10px auto 0;"><span leaf=""><br></span></section></section>
</section>
```

### 2. 白框专题条（hero-topic-strip）

```html
<section style="margin:24px 20px 0;">
<section style="padding:14px 10px;background:#4A8DF6;border:4px solid #FFFFFF;text-align:center;"><p style="margin:0;font-size:18px;line-height:1.7;font-weight:bold;color:#FFFFFF;letter-spacing:1px;text-align:center;"><span leaf="">专题条文字占位</span></p></section>
</section>
```

### 3. 双行主标题刊头（hero-two-line-title）

```html
<section style="margin:24px 20px 0;">
<section style="padding:24px 20px;background:#E9F2FE;border-left:5px solid #4A8DF6;"><p style="margin:0;font-size:22px;line-height:1.6;font-weight:bold;color:#2E7BD1;letter-spacing:2px;"><span leaf="">主标题占位</span></p><p style="margin:0;font-size:14px;line-height:1.8;color:#8A95A5;letter-spacing:1px;"><span leaf="">副标题占位</span></p></section>
</section>
```

### 4. 刊头满宽图（hero-cover-image）

```html
<section style="margin:0;">
<img src="https://placehold.orence.net/600x400/2E7BD1/FFFFFF?text=PLACEHOLDER" alt="头图占位" style="width:100%;max-width:100%;height:auto;display:block;margin:0 auto;">
</section>
```

### 5. 编号蓝条章节（chapter-numbered-strip）

```html
<section style="margin:0 20px 0;">
<section style="margin:26px 20px 0;padding:14px 10px;background:#4A8DF6;border:4px solid #FFFFFF;text-align:center;"><p style="margin:0;font-size:18px;line-height:1.7;font-weight:bold;color:#FFFFFF;letter-spacing:1px;text-align:center;"><span leaf="">01　章节标题占位</span></p><section style="width:130px;height:2px;background:#FFFFFF;margin:10px auto 0;"><span leaf=""><br></span></section></section>
</section>
```

### 6. 白框蓝条小节（chapter-sub-strip）

```html
<section style="margin:0 20px 0;">
<section style="margin:26px 20px 0;padding:14px 10px;background:#4A8DF6;border:4px solid #FFFFFF;text-align:center;"><p style="margin:0;font-size:16px;line-height:1.7;font-weight:bold;color:#FFFFFF;letter-spacing:1px;text-align:center;"><span leaf="">小节标题占位</span></p><section style="width:130px;height:2px;background:#FFFFFF;margin:10px auto 0;"><span leaf=""><br></span></section></section>
</section>
```

### 7. 蓝色细线小标题（chapter-thin-rule）

```html
<section style="">
<p style="margin:28px 20px 12px;font-size:17px;line-height:1.7;font-weight:bold;color:#2E7BD1;letter-spacing:1px;border-bottom:2px solid #2E7BD1;padding-bottom:6px;"><span leaf="">小标题占位</span></p>
</section>
```

### 8. 章节序号与英文标签（chapter-index-label）

```html
<section style="margin:26px 20px 0;">
<section style="padding:14px 16px;border:2px solid #2E7BD1;background:#FFFFFF;"><p style="margin:0;font-size:12px;line-height:1.6;font-weight:bold;color:#4A8DF6;letter-spacing:2px;"><span leaf="">PART 01</span></p><p style="margin:0;font-size:18px;line-height:1.7;font-weight:bold;color:#3F3F3F;letter-spacing:1px;"><span leaf="">章节标题占位</span></p></section>
</section>
```

### 9. 目录索引条（chapter-toc-strip）

```html
<section style="margin:0 20px 0;">
<section style="margin:26px 20px 0;padding:20px;border:2px solid #2E7BD1;background:#FFFFFF;"><p style="margin:0 0 6px;font-size:15px;line-height:1.9;color:#2E7BD1;letter-spacing:1px;"><span leaf="">目录要点一占位</span></p><p style="margin:0 0 6px;font-size:15px;line-height:1.9;color:#2E7BD1;letter-spacing:1px;"><span leaf="">目录要点二占位</span></p><p style="margin:0;font-size:15px;line-height:1.9;color:#2E7BD1;letter-spacing:1px;"><span leaf="">目录要点三占位</span></p></section>
</section>
```

### 10. 首行缩进正文段（para-indent）

```html
<section style="margin:0 20px 18px;">
<p style="margin:0;font-size:16px;line-height:2;letter-spacing:1px;color:#3F3F3F;text-indent:2em;text-align:justify;"><span leaf="">正文内容占位，用于展示首行缩进与行距节奏。说明文字占位，说明文字占位，说明文字占位。</span></p>
</section>
```

### 11. 蓝色加粗强调段（para-blue-bold）

```html
<section style="margin:0 20px 18px;">
<p style="margin:0;font-size:16px;line-height:2;letter-spacing:1px;color:#3F3F3F;text-indent:2em;text-align:justify;text-indent:0;"><span leaf="">说明文字占位<span style="color:#2E7BD1;font-weight:bold;"><span leaf="">重点内容占位</span></span>，其余说明文字占位。</span></p>
</section>
```

### 12. 关键词下划线段（para-underline）

```html
<section style="margin:0 20px 18px;">
<p style="margin:0;font-size:16px;line-height:2;letter-spacing:1px;color:#3F3F3F;text-indent:2em;text-align:justify;"><span leaf="">说明文字占位<span style="border-bottom:2px solid #A7C9F5;font-weight:600;"><span leaf="">关键词占位</span></span>，后续说明文字占位。</span></p>
</section>
```

### 13. 行内代码段（para-inline-code）

```html
<section style="margin:0 20px 18px;">
<p style="margin:0;font-size:16px;line-height:2;letter-spacing:1px;color:#3F3F3F;text-indent:2em;text-align:justify;"><span leaf="">说明文字占位<span style="background:#F3F6F9;color:#2E7BD1;padding:1px 6px;font-size:14px;"><span leaf="">code</span></span>，后续说明文字占位。</span></p>
</section>
```

### 14. 蓝色细边框导语框（quote-lead-box）

```html
<section style="margin:0 20px 0;">
<section style="margin:26px 20px 0;padding:20px;border:2px solid #2E7BD1;background:#FFFFFF;"><p style="margin:0;font-size:16px;line-height:2;letter-spacing:1px;color:#3F3F3F;text-indent:2em;text-align:justify;"><span leaf="">专题导语占位，导语内容占位，导语内容占位。</span></p></section>
</section>
```

### 15. 浅蓝左竖条引用（quote-left-bar）

```html
<section style="margin:0 20px 0;">
<section style="margin:26px 20px 0;padding:18px 20px;background:#E9F2FE;border-left:5px solid #4A8DF6;"><p style="margin:0;font-size:16px;line-height:2;letter-spacing:1px;color:#3F3F3F;text-indent:2em;text-align:justify;"><span leaf="">引用内容占位，引用内容占位，引用内容占位。</span></p></section>
</section>
```

### 16. 白底蓝框说明卡（notice-blue-frame）

```html
<section style="margin:0 20px 0;">
<section style="margin:26px 20px 0;padding:20px;border:2px solid #2E7BD1;background:#FFFFFF;"><p style="margin:0;font-size:16px;line-height:2;letter-spacing:1px;color:#3F3F3F;text-indent:2em;text-align:justify;text-indent:0;"><span leaf="">说明卡内容占位，说明内容占位。</span></p></section>
</section>
```

### 17. 浅蓝底提示卡（notice-light-card）

```html
<section style="">
<section style="margin:0 20px;padding:14px 18px;background:#E9F2FE;border-top:2px solid #4A8DF6;"><p style="margin:0;font-size:15px;line-height:1.9;color:#3F3F3F;letter-spacing:1px;text-indent:0;"><span leaf="">提示内容占位，提示文字占位。</span></p></section>
</section>
```

### 18. 深蓝底注意卡（notice-deep-card）

```html
<section style="">
<section style="margin:0 20px;padding:14px 18px;background:#2E7BD1;"><p style="margin:0;font-size:15px;line-height:1.9;color:#FFFFFF;letter-spacing:1px;text-indent:0;"><span leaf="">！注意事项占位，注意文字占位。</span></p></section>
</section>
```

### 19. 编者按语卡（notice-editor-note）

```html
<section style="">
<section style="margin:0 20px;padding:16px 18px;border:2px solid #2E7BD1;background:#E9F2FE;"><p style="margin:0 0 8px;font-size:15px;line-height:1.8;font-weight:bold;color:#2E7BD1;letter-spacing:1px;"><span leaf="">编者按语占位</span></p><p style="margin:0;font-size:16px;line-height:2;letter-spacing:1px;color:#3F3F3F;text-indent:2em;text-align:justify;text-indent:0;"><span leaf="">按语内容占位，按语说明占位。</span></p></section>
</section>
```

### 20. 白框蓝底引导条（cta-blue-strip）

```html
<section style="margin:0 20px 0;">
<section style="margin:26px 20px 0;padding:14px 10px;background:#4A8DF6;border:4px solid #FFFFFF;text-align:center;"><p style="margin:0;font-size:16px;line-height:1.7;font-weight:bold;color:#FFFFFF;letter-spacing:1px;text-align:center;"><span leaf="">结尾引导占位</span></p><section style="width:130px;height:2px;background:#FFFFFF;margin:10px auto 0;"><span leaf=""><br></span></section></section>
</section>
```

### 21. 蓝细边框引导框（cta-framed-box）

```html
<section style="margin:0 20px 0;">
<section style="margin:26px 20px 0;padding:20px;border:2px solid #2E7BD1;background:#FFFFFF;"><p style="margin:0;font-size:16px;line-height:2;color:#3F3F3F;letter-spacing:1px;text-align:center;"><span leaf="">引导说明占位，引导文字占位。</span></p></section>
</section>
```

### 22. 右对齐落款式引导（cta-right-align）

```html
<section style="">
<section style="margin:0 20px;padding:16px 18px;background:#FFFFFF;text-align:right;"><p style="margin:0;font-size:15px;line-height:2;color:#3F3F3F;text-align:right;letter-spacing:1px;"><span leaf="">引导语占位</span></p></section>
</section>
```

### 23. 编号步骤条（process-step-strip）

```html
<section style="">
<section style="margin:0 20px;padding:12px 16px;background:#4A8DF6;border:4px solid #FFFFFF;"><p style="margin:0;font-size:16px;line-height:1.8;font-weight:bold;color:#FFFFFF;letter-spacing:1px;"><span leaf="">STEP 01　步骤标题占位</span></p></section>
</section>
```

### 24. 流程总览条（process-overview）

```html
<section style="">
<section style="margin:0 20px;padding:14px 18px;background:#E9F2FE;border-left:5px solid #4A8DF6;"><p style="margin:0;font-size:15px;line-height:1.9;color:#2E7BD1;letter-spacing:1px;text-align:center;"><span leaf="">流程阶段一占位　→　流程阶段二占位　→　流程阶段三占位</span></p></section>
</section>
```

### 25. 上下堆叠流程节点（process-stacked-nodes）

```html
<section style="">
<section style="margin:0 20px;border-top:2px solid #2E7BD1;border-bottom:2px solid #2E7BD1;"><p style="margin:0;padding:8px 0;font-size:15px;line-height:1.9;color:#3F3F3F;letter-spacing:1px;border-bottom:1px solid #E9F2FE;"><span leaf="">流程节点一占位</span></p><p style="margin:0;padding:8px 0;font-size:15px;line-height:1.9;color:#3F3F3F;letter-spacing:1px;border-bottom:1px solid #E9F2FE;"><span leaf="">流程节点二占位</span></p><p style="margin:0;padding:8px 0;font-size:15px;line-height:1.9;color:#3F3F3F;letter-spacing:1px;"><span leaf="">流程节点三占位</span></p></section>
</section>
```

### 26. 检查清单（process-checklist）

```html
<section style="">
<section style="margin:0 20px;padding:14px 18px;border:2px solid #2E7BD1;background:#FFFFFF;"><p style="margin:0 0 6px;font-size:15px;line-height:1.9;color:#3F3F3F;letter-spacing:1px;"><span leaf="">□　检查项一占位</span></p><p style="margin:0 0 6px;font-size:15px;line-height:1.9;color:#3F3F3F;letter-spacing:1px;"><span leaf="">□　检查项二占位</span></p><p style="margin:0;font-size:15px;line-height:1.9;color:#3F3F3F;letter-spacing:1px;"><span leaf="">□　检查项三占位</span></p></section>
</section>
```

### 27. 满宽图片（media-full-image）

```html
<section style="margin:22px 20px 0;">
<img src="https://placehold.orence.net/600x400/2E7BD1/FFFFFF?text=PLACEHOLDER" alt="满宽图片占位" style="width:100%;max-width:100%;height:auto;display:block;margin:0 auto;">
</section>
```

### 28. 图片与图注（media-image-caption）

```html
<section style="margin:22px 20px 0;">
<img src="https://placehold.orence.net/600x400/2E7BD1/FFFFFF?text=PLACEHOLDER" alt="配图占位" style="max-width:100%;height:auto;display:block;margin:0 auto;"><section style="margin:8px 20px 0;font-size:13px;line-height:1.8;color:#8A95A5;text-align:center;letter-spacing:0;"><span leaf="">图 | 图片说明占位</span></section>
</section>
```

### 29. 双图对比（上下堆叠）（media-two-stack）

```html
<section style="">
<section style="margin:0 20px;border-top:2px solid #2E7BD1;border-bottom:2px solid #2E7BD1;"><section style="padding:12px 0;"><img src="https://placehold.orence.net/600x400/2E7BD1/FFFFFF?text=PLACEHOLDER" alt="对比图一占位" style="max-width:100%;height:auto;display:block;margin:0 auto;"><section style="margin:8px 20px 0;font-size:13px;line-height:1.8;color:#8A95A5;text-align:center;letter-spacing:0;"><span leaf="">图 | 对比说明一占位</span></section></section><section style="padding:12px 0;border-top:1px solid #E9F2FE;"><img src="https://placehold.orence.net/600x400/2E7BD1/FFFFFF?text=PLACEHOLDER" alt="对比图二占位" style="max-width:100%;height:auto;display:block;margin:0 auto;"><section style="margin:8px 20px 0;font-size:13px;line-height:1.8;color:#8A95A5;text-align:center;letter-spacing:0;"><span leaf="">图 | 对比说明二占位</span></section></section></section>
</section>
```

### 30. 视频静态占位（media-video-static）

```html
<section style="">
<section style="margin:0 20px;padding:24px 18px;background:#E9F2FE;border-left:5px solid #4A8DF6;text-align:center;"><p style="margin:0 0 4px;font-size:15px;line-height:1.8;color:#2E7BD1;letter-spacing:1px;text-align:center;"><span leaf="">视频内容占位</span></p><p style="margin:0;font-size:13px;line-height:1.8;color:#8A95A5;letter-spacing:1px;text-align:center;"><span leaf="">视频说明占位</span></p></section>
</section>
```

### 31. 深色代码块（code-dark）

```html
<section style="">
<section style="margin:0 20px;padding:12px 16px;background:#2E3B4E;"><p style="margin:0;font-size:14px;line-height:1.6;color:#FFFFFF;letter-spacing:0;"><span leaf="">代码行一占位</span></p><p style="margin:0;font-size:14px;line-height:1.6;color:#FFFFFF;letter-spacing:0;"><span leaf="">　代码行二占位</span></p></section>
</section>
```

### 32. 浅色代码块（code-light）

```html
<section style="">
<section style="margin:0 20px;padding:12px 16px;background:#F3F6F9;border-left:5px solid #4A8DF6;"><p style="margin:0;font-size:14px;line-height:1.6;color:#3F3F3F;letter-spacing:0;"><span leaf="">代码内容占位</span></p></section>
</section>
```

### 33. 数据表格（data-table）

```html
<section style="">
<section style="margin:0 20px;"><table style="width:100%;border-collapse:collapse;font-size:14px;"><tr><th style="background:#4A8DF6;color:#FFFFFF;padding:8px 12px;text-align:left;font-weight:bold;"><span leaf="">字段占位</span></th><th style="background:#4A8DF6;color:#FFFFFF;padding:8px 12px;text-align:left;font-weight:bold;"><span leaf="">数值占位</span></th></tr><tr><td style="padding:8px 12px;border-bottom:1px solid #E9F2FE;color:#3F3F3F;"><span leaf="">项目占位</span></td><td style="padding:8px 12px;border-bottom:1px solid #E9F2FE;color:#3F3F3F;"><span leaf="">数字占位</span></td></tr><tr><td style="padding:8px 12px;border-bottom:1px solid #E9F2FE;color:#3F3F3F;background:#F3F6F9;"><span leaf="">项目占位</span></td><td style="padding:8px 12px;border-bottom:1px solid #E9F2FE;color:#3F3F3F;background:#F3F6F9;"><span leaf="">数字占位</span></td></tr></table></section>
</section>
```

### 34. 指标卡（上下堆叠）（data-metric-stack）

```html
<section style="">
<section style="margin:0 20px;border-top:2px solid #2E7BD1;border-bottom:2px solid #2E7BD1;"><p style="margin:0;padding:10px 0;font-size:16px;line-height:1.9;color:#2E7BD1;letter-spacing:1px;border-bottom:1px solid #E9F2FE;"><span leaf="">指标一占位　数字占位</span></p><p style="margin:0;padding:10px 0;font-size:16px;line-height:1.9;color:#2E7BD1;letter-spacing:1px;"><span leaf="">指标二占位　数字占位</span></p></section>
</section>
```

### 35. 进度条（data-progress）

```html
<section style="">
<section style="margin:0 20px;padding:14px 18px;background:#E9F2FE;"><p style="margin:0 0 8px;font-size:14px;line-height:1.8;color:#3F3F3F;letter-spacing:1px;"><span leaf="">进度说明占位</span></p><section style="width:100%;height:10px;background:#FFFFFF;border:1px solid #2E7BD1;"><section style="width:60%;height:10px;background:#4A8DF6;"><span leaf=""><br></span></section></section></section>
</section>
```

### 36. 无序列表（list-unordered）

```html
<section style="">
<section style="margin:0 20px;padding:14px 18px;background:#FFFFFF;border:2px solid #2E7BD1;"><p style="margin:0 0 6px;font-size:15px;line-height:1.9;color:#3F3F3F;letter-spacing:1px;"><span leaf="">·　列表项一占位</span></p><p style="margin:0 0 6px;font-size:15px;line-height:1.9;color:#3F3F3F;letter-spacing:1px;"><span leaf="">·　列表项二占位</span></p><p style="margin:0;font-size:15px;line-height:1.9;color:#3F3F3F;letter-spacing:1px;"><span leaf="">·　列表项三占位</span></p></section>
</section>
```

### 37. 有序列表（list-ordered）

```html
<section style="">
<section style="margin:0 20px;padding:14px 18px;background:#F3F6F9;border-left:5px solid #4A8DF6;"><p style="margin:0 0 6px;font-size:15px;line-height:1.9;color:#3F3F3F;letter-spacing:1px;"><span leaf="">01　列表项一占位</span></p><p style="margin:0 0 6px;font-size:15px;line-height:1.9;color:#3F3F3F;letter-spacing:1px;"><span leaf="">02　列表项二占位</span></p><p style="margin:0;font-size:15px;line-height:1.9;color:#3F3F3F;letter-spacing:1px;"><span leaf="">03　列表项三占位</span></p></section>
</section>
```

### 38. 任务清单（list-task）

```html
<section style="">
<section style="margin:0 20px;padding:14px 18px;border:2px solid #2E7BD1;background:#FFFFFF;"><p style="margin:0 0 6px;font-size:15px;line-height:1.9;color:#3F3F3F;letter-spacing:1px;"><span leaf="">□　待办项一占位</span></p><p style="margin:0;font-size:15px;line-height:1.9;color:#2E7BD1;letter-spacing:1px;"><span leaf="">■　完成项二占位</span></p></section>
</section>
```

### 39. FAQ问答块（faq-qa）

```html
<section style="">
<section style="margin:0 20px;border:2px solid #2E7BD1;background:#FFFFFF;"><p style="margin:0;padding:12px 16px;font-size:16px;line-height:1.8;font-weight:bold;color:#2E7BD1;letter-spacing:1px;background:#E9F2FE;"><span leaf="">问题占位</span></p><p style="margin:0;padding:12px 16px;font-size:15px;line-height:1.9;color:#3F3F3F;letter-spacing:1px;text-indent:0;"><span leaf="">回答内容占位，回答说明占位。</span></p></section>
</section>
```

### 40. 延伸阅读条（resource-reading）

```html
<section style="">
<section style="margin:0 20px;padding:12px 16px;background:#F3F6F9;border-left:5px solid #2E7BD1;"><p style="margin:0 0 4px;font-size:15px;line-height:1.8;color:#2E7BD1;letter-spacing:1px;"><span leaf="">延伸阅读占位</span></p><p style="margin:0;font-size:14px;line-height:1.8;color:#8A95A5;letter-spacing:1px;"><span leaf="">条目标题占位</span></p></section>
</section>
```

### 41. 作者信息卡（author-card）

```html
<section style="">
<section style="margin:0 20px;padding:16px 18px;border:2px solid #2E7BD1;background:#FFFFFF;"><p style="margin:0 0 4px;font-size:16px;line-height:1.8;font-weight:bold;color:#2E7BD1;letter-spacing:1px;"><span leaf="">作者名称占位</span></p><p style="margin:0;font-size:14px;line-height:1.9;color:#3F3F3F;letter-spacing:1px;text-indent:0;"><span leaf="">作者简介占位，简介文字占位。</span></p></section>
</section>
```

### 42. 浅蓝左竖条结语（ending-summary）

```html
<section style="">
<section style="margin:0 20px;padding:20px;background:#E9F2FE;border-left:5px solid #4A8DF6;"><p style="margin:0;font-size:16px;line-height:2;letter-spacing:1px;color:#3F3F3F;text-indent:2em;text-align:justify;"><span leaf="">结语内容占位，结语说明占位，结语说明占位。</span></p></section>
</section>
```

### 43. 四行右对齐落款（ending-signature）

```html
<section style="">
<section style="margin:0 20px;padding:22px 18px;background:#FFFFFF;text-align:right;"><p style="margin:0;font-size:16px;line-height:2;color:#3F3F3F;letter-spacing:1px;text-align:right;"><span leaf="">撰稿占位</span></p><p style="margin:0;font-size:16px;line-height:2;color:#3F3F3F;letter-spacing:1px;text-align:right;"><span leaf="">审核占位</span></p><p style="margin:0;font-size:16px;line-height:2;color:#3F3F3F;letter-spacing:1px;text-align:right;"><span leaf="">单位名称占位</span></p><p style="margin:0;font-size:16px;line-height:2;color:#3F3F3F;letter-spacing:1px;text-align:right;"><span leaf="">日期占位</span></p></section>
</section>
```

### 44. 末尾互动区（ending-engagement）

```html
<section style="">
<section style="margin:0 20px;padding:18px;background:#F3F6F9;border-top:2px solid #2E7BD1;text-align:center;"><p style="margin:0 0 6px;font-size:15px;line-height:1.8;color:#3F3F3F;letter-spacing:1px;text-align:center;"><span leaf="">结尾引导占位</span></p><p style="margin:0;font-size:13px;line-height:1.8;color:#8A95A5;letter-spacing:1px;text-align:center;"><span leaf="">互动说明占位</span></p></section>
</section>
```

### 45. 收束线与署名条（ending-final-rule）

```html
<section style="">
<section style="margin:0 20px;padding:14px 0;border-top:2px solid #2E7BD1;text-align:center;"><section style="width:130px;height:2px;background:#4A8DF6;margin:0 auto 10px;"><span leaf=""><br></span></section><p style="margin:0;font-size:14px;line-height:1.8;color:#8A95A5;letter-spacing:1px;text-align:center;"><span leaf="">署名占位</span></p></section>
</section>
```

---

## 完整文章模板骨架

```html
<section style="width:100%;max-width:677px;margin:0 auto;padding:0 0 26px;background:#F3F6F9;color:#3F3F3F;font-family:-apple-system,BlinkMacSystemFont,'PingFang SC','Microsoft YaHei',sans-serif;font-size:16px;line-height:2;letter-spacing:1px;">

  <!-- 1. 封面：满宽头图（media-full-image）或蓝底白框刊头（hero-blue-frame） -->

  <!-- 2. 专题条：白框专题条（hero-topic-strip），紧跟封面 -->

  <!-- 3. 导语：蓝色细边框导语框（quote-lead-box） -->

  <!-- 4. 目录索引条（chapter-toc-strip），2 个以上章节时生成，紧跟导语 -->

  <!-- 5. 现场图 + 图注（media-image-caption） -->

  <!-- 6. 第一章：编号蓝条章节（chapter-numbered-strip） -->
  <!--    章内：首行缩进正文段 + 关键词下划线段 + 图片与图注 + 提示卡 / 步骤条 -->

  <!-- 7. 第二章…第N章：同组件 6，章节条间用较大上间距 -->

  <!-- 8. 结语：浅蓝左竖条结语（ending-summary） -->

  <!-- 9. 落款：四行右对齐落款（ending-signature），可接末尾互动区（ending-engagement） -->

</section>
```

**骨架顺序**：封面 → 专题条 → 导语框 → 目录 → 正文与配图 → 各编号章节 → 结语 → 落款。目录/索引条必须在导语之后、第一个章节之前。

---

## 文章类型 → 组件组合配方

| 文章类型 | 核心组件组合 | 点缀组件 |
|---|---|---|
| 会议报道 / 活动纪要 | 编号蓝条章节 + 首行缩进正文段 + 图片与图注 + 四行右对齐落款 | 蓝色细边框导语框、浅蓝左竖条结语 |
| 单位通讯 / 工作简报 | 白框专题条 + 目录索引条 + 数据表格 + 蓝色细边框导语框 | 指标卡、检查清单 |
| 教育教研 / 课题纪实 | 编号蓝条章节 + 步骤条 + 分组对照区 + 结语 | 编者按语卡、要点标签条 |
| 观点 / 深度分析 | 首行缩进正文段 + 浅蓝左竖条引用 + 章节序号与英文标签 | 关键词下划线段、结论收束卡 |
| 教程 / 操作指南 | 编号步骤条 + 步骤说明卡 + 深色代码块 + 有序列表 | 深蓝底注意卡 |
| 数据复盘 / 报告 | 数据表格 + 指标卡 + 进度条 + 数据摘要条 | 浅蓝底提示卡 |

所有类型共用固定结构：封面 + 专题条 + 导语框 + 编号章节 + 结语 + 落款。

---

## Markdown → 蓝白通报排版 映射规则

| Markdown 元素 | 对应组件 | 说明 |
|---|---|---|
| `# 标题` | 不使用 | 公众号文章标题在平台设置；封面刊头从中提炼 |
| `## 章节标题` | 编号蓝条章节 | 按出现顺序自动分配 01/02/03… |
| `### 子标题` | 蓝色细线小标题 / 白框蓝条小节 | 章节内层级 |
| 普通段落 | 首行缩进正文段 | 16px / 行距 2 / 字距 1px / 首行缩进 2em；每段主动标 1~3 处浅蓝下划线 |
| `**加粗文字**` | 蓝色加粗强调段 | `color:#2E7BD1;font-weight:bold;` |
| `==高亮==` / `<u>文字</u>` | 关键词下划线段 | `border-bottom:2px solid #A7C9F5;font-weight:600;` |
| `` `code` `` | 行内代码段 / 单行命令块 | 灰底蓝字 |
| `> 引用段落` | 浅蓝左竖条引用 / 蓝色细边框导语框 | 开头引用用导语框 |
| ` ``` 代码块 ``` ` | 深色代码块 / 浅色代码块 | 每行一个 `<p>`，禁 `white-space:pre` |
| `![说明](url)` | 图片与图注 / 满宽图片 | 图注用「图 | 说明」，13px 灰字居中 |
| `- 项` / `1. 项` | 无序列表 / 有序列表 | 蓝细边框或浅蓝左竖条容器 |
| 并列要点 | 要点标签条 / 检查清单 | |
| 操作步骤 | 编号步骤条 + 步骤说明卡 | |
| 流程（多步） | 上下堆叠流程节点 / 流程总览条 | 不用 table 布局 |
| Markdown 表格 | 数据表格 | 蓝底白字表头、浅蓝分隔线 |
| 数据要点 | 指标卡（上下堆叠）/ 进度条 | |
| FAQ / 补充 | FAQ问答块 / 浅蓝底提示卡 | |
| 注意 / 警示 | 深蓝底注意卡 / 白底蓝框说明卡 | |
| 文末落款 | 四行右对齐落款 | 原文有署名则沿用，不写占位自我介绍 |
| 文末互动 | 末尾互动区 / 收束线与署名条 | 有且仅有末尾一处 |
