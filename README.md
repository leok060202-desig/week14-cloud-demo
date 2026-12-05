
# Week 14 - DeepSeek AI 问答助手

## 一、项目介绍

这是一个基于 Python、Streamlit 和 DeepSeek API
开发的 AI 问答应用。

用户可以上传 TXT 文本文件，并与 AI 进行多轮对话。

## 二、项目功能

- TXT 文件上传
- DeepSeek AI 智能问答
- 多轮聊天
- 清空聊天记录
- API 密钥安全管理

## 三、技术栈

- Python
- Streamlit
- OpenAI SDK
- DeepSeek API

## 四、项目结构

```text
week14-cloud-demo/
├── .streamlit/
│   └── secrets.toml
├── app.py
├── requirements.txt
├── README.md
└── .gitignore
```

注意：secrets.toml 包含敏感信息，
不会上传到 GitHub。

## 五、安装依赖

```bash
python -m pip install -r requirements.txt
```

## 六、配置 API 密钥

在 `.streamlit/secrets.toml` 中配置：

```toml
DEEPSEEK_API_KEY = "你的API密钥"
```

请勿公开真实 API 密钥。

## 七、启动项目

```bash
streamlit run app.py
```

## 八、项目进度

- [x] 本地环境搭建
- [x] DeepSeek API 接入
- [x] TXT 文件上传
- [x] 多轮聊天
- [x] GitHub 仓库上传
- [ ] 云端部署
