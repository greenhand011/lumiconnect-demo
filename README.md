🌟 LumiConnect - 轻量级需求协同平台
LumiConnect 是一个简洁美观的实时协作平台，专为 甲方（客户） 和 乙方（供应商） 之间的需求发布与交付流程设计。使用现代Web技术构建，无需复杂安装，打开浏览器即可使用。

✨ 功能特性
🔀 双角色切换

甲方模式：发布新需求，追踪进展

乙方模式：查看待办任务，上传交付物

📋 需求管理

创建需求卡片，添加标签分类

实时状态追踪（待处理/已交付）

简洁的任务列表展示

🚀 云端同步

使用 Supabase 作为后端数据库

数据实时同步，无需刷新页面

安全的 API 连接

📱 响应式设计

适配桌面和移动设备

简洁现代的 UI 界面

流畅的交互动画

🛠️ 技术栈
前端: HTML5, CSS3, JavaScript (原生)

后端: Supabase (PostgreSQL + 实时API)

部署: GitHub Pages / 静态托管

版本控制: Git

📦 快速开始
克隆仓库

bash
git clone https://github.com/yourusername/lumiconnect.git
cd lumiconnect
配置 Supabase

访问 supabase.com 创建项目

创建 requests 表：

sql
CREATE TABLE requests (
  id SERIAL PRIMARY KEY,
  title VARCHAR(255),
  tags VARCHAR(100),
  status INTEGER DEFAULT 0,
  product_url VARCHAR(500),
  created_at TIMESTAMP DEFAULT NOW()
);
修改配置

打开 index.html

替换第 133-134 行的 Supabase 凭据：

javascript
const SUPABASE_URL = 'https://your-project.supabase.co'
const SUPABASE_KEY = 'your-anon-key'
部署

推送到 GitHub 仓库

启用 GitHub Pages 或直接打开 index.html

📁 项目结构
text
lumiconnect/
├── index.html          # 主页面文件
├── README.md           # 说明文档
└── screenshot.png      # 项目截图（可选）
📸 界面预览
甲方界面（发布需求）：

顶部蓝色主题

需求发布表单

任务状态看板

乙方界面（交付工作）：

顶部绿色主题

待办任务列表

一键交付功能

🔧 开发指南
扩展功能建议：

添加用户认证系统

增加文件上传功能

实现实时聊天

添加任务截止日期

集成邮件通知

数据库表说明：

requests 表存储所有需求

status: 0=待处理, 1=进行中, 2=已完成

product_url: 交付物链接或文件名

🤝 贡献指南
欢迎提交 Issue 和 Pull Request！

Fork 本项目

创建功能分支 (git checkout -b feature/AmazingFeature)

提交更改 (git commit -m 'Add some AmazingFeature')

推送到分支 (git push origin feature/AmazingFeature)

开启 Pull Request

📄 许可证
本项目基于 MIT 许可证开源 - 查看 LICENSE 文件了解详情
