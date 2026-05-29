# 技术规格文档

## 技术栈

| 层级 | 技术 | 说明 |
|------|------|------|
| 前端 | HTML5 + CSS3 + Vanilla JS | 无框架，单文件架构 |
| 存储 | Supabase Storage | 照片文件存储 |
| 数据库 | Supabase Database | 照片元数据 |
| 部署 | Vercel | 静态站点托管 |
| 动画 | CSS Animations + JS | 开场动画 + 交互动效 |

## 项目结构

```
intership/
├── index.html          # 主应用文件（含 CSS + JS）
├── assets/             # 静态资源
│   └── doraemon.gif    # 哆啦A梦时光机动画
├── docs/               # 项目文档
│   ├── requirements.md
│   ├── tech-specs.md
│   ├── design-standards.md
│   └── execution-steps.md
├── DEVLOG.md           # 开发者日志
└── CLAUDE.md           # 项目 AI 指引
```

## 数据模型

### trips 表（旅行项目）
```
{
  id: string (uuid),
  name: string,        // "2026.1 广州"
  city: string,        // "广州"
  date: string,        // "2026-01"
  cover_url: string,   // 封面图 URL（可选）
  created_at: timestamp
}
```

### photos 表（照片）
```
{
  id: string (uuid),
  trip_id: string,     // 关联 trip.id
  url: string,         // Supabase Storage URL
  width: number,       // 原始宽度
  height: number,      // 原始高度
  created_at: timestamp
}
```

## API 设计（Supabase JS Client）

- `supabase.from('trips').select('*')` - 获取所有旅行
- `supabase.from('photos').select('*').eq('trip_id', id)` - 获取某次旅行的照片
- `supabase.storage.from('photos').upload(path, file)` - 上传照片
- `supabase.from('photos').insert(data)` - 新增照片记录
- `supabase.from('photos').delete().eq('id', id)` - 删除照片
- `supabase.storage.from('photos').remove([path])` - 删除照片文件

## 浏览器兼容性
- iOS Safari 14+
- Android Chrome 90+
- 微信内置浏览器
- 桌面 Chrome/Firefox/Safari 最新版
