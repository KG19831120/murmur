# murmur - AI 电话排练 App

AI 电话排练 App——选择一个通话场景，AI 扮演通话对方，与你进行实时对话练习，帮助克服电话焦虑。

## 预览

直接在浏览器打开 `index.html` 即可运行：

```bash
open index.html
# 或
python -m http.server 8080
```

## 场景

- 💼 **求职面试** - 练习自我介绍和回答难题
- 💰 **薪资谈判** - 谈出理想薪资，不卑不亢
- 💔 **分手对话** - 如何有尊严地结束一段感情
- 🌸 **相亲通话** - 第一次通话不冷场的技巧
- ✂️ **提出分手** - 如何委婉又坚定地表达
- 📞 **借钱催款** - 催朋友还钱不伤感情的表达

## 功能

1. 选择通话场景
2. 输入想练习的内容和目标
3. AI 模拟对话（文本输入）
4. 排练结束后获得反馈评分和建议

## 部署

### Vercel
```bash
npx vercel --prod
```

### Netlify
```bash
npx netlify deploy --prod
```

### Cloudflare Pages
上传整个目录即可。

## 技术

- 纯 HTML/CSS/JS，无需构建
- 移动端优先的 App 风格界面
- 动态岛 + iOS 风格状态栏设计
- 使用 mock 数据模拟 AI 对话

## License

MIT
