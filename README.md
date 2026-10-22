# 智能家居语音交互助手系统

使用 Vue 3 + FastAPI 实现的智能家居语音交互演示项目。支持用户注册登录、设备控制、语音和文本指令、场景、提醒、天气、个性化设置与操作日志。

## 技术栈

- 前端：Vue 3、Vite、Element Plus、Pinia、Axios。
- 后端：Python、FastAPI、SQLAlchemy、SQLite、JWT。
- 测试：pytest。

## 目录

```text
backend/     后端源码、测试与接口说明
frontend/    前端源码与页面说明
```

## 本地启动

准备 Python 3.10+，以及满足 Vite 7 要求的 Node.js（20.19+ 或 22.12+）。

在 PowerShell 中启动后端：

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m app.db.init_db
.\.venv\Scripts\python.exe run.py
```

另开终端启动前端：

```powershell
cd frontend
npm ci
npm run dev
```

前端访问 [http://127.0.0.1:5173](http://127.0.0.1:5173)，接口文档访问 [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)。

数据库初始化后可使用演示账号 `testuser` / `test123456`。设备控制为演示功能，具体实现见后端说明。

## 语音功能

支持浏览器语音识别、文本输入和可选的云端语音识别。云端识别需要自行配置服务，未配置时可使用浏览器识别或文本输入。具体配置见 [后端说明](backend/README.md)。

运行时数据库、ASR 密钥配置、环境变量文件和日志不随源码上传，首次运行时需在本地初始化或配置。本项目当前用于本地开发与演示。

## 检查命令

后端测试：

```powershell
cd backend
.\.venv\Scripts\python.exe -m pytest
```

前端构建：

```powershell
cd frontend
npm run build
```

## 更多说明

- [后端说明](backend/README.md)
- [前端说明](frontend/README.md)
- [软件工程支撑材料](backend/docs/software_engineering_support.md)
