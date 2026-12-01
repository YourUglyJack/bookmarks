# Bookmarks

一个基于 Django 开发的社交图片书签项目，用于保存、展示和分享图片，并建立用户关注关系与动态流。

本项目来自个人学习过程中的示例源码，具体参考书名已经无法确认，因此 README 不标注未经核实的书籍信息。

## 功能简介

- 用户注册、登录、退出和密码管理
- 用户资料及头像维护
- 邮箱地址登录
- 图片书签创建、详情查看和无限滚动列表
- 图片点赞与用户关注
- 用户公开资料和关注列表
- 用户行为动态流
- 浏览器书签工具（bookmarklet）快速保存图片
- 缩略图生成
- Django 管理后台

## 技术栈

- Django 3.0
- Python
- SQLite
- HTML / CSS / JavaScript
- `easy-thumbnails`
- `django-social-auth`（social_django）
- `django-extensions`
- Pillow（图片与头像处理）
- 通用外键和动态内容行为记录

## 项目结构

```text
.
├── README.md
└── bookmarks/
    ├── manage.py
    ├── account/       # 用户、资料、登录注册和关注关系
    ├── actions/       # 用户行为记录与动态展示
    ├── images/        # 图片书签、点赞、列表和 bookmarklet
    ├── common/        # 公共装饰器等工具
    └── bookmarks/     # 项目配置、路由和 ASGI/WSGI
```

主要应用：

- `account`：用户仪表盘、资料编辑、注册登录、关注用户等。
- `images`：保存图片、浏览图片、点赞、无限滚动及页面内 JavaScript 交互。
- `actions`：使用 Django ContentType 记录和展示用户行为。
- `common`：包含 AJAX 请求判断等公共辅助功能。

## 本地运行

### 1. 创建虚拟环境

在仓库根目录执行：

```bash
cd bookmarks
python -m venv .venv
```

激活虚拟环境：

```bash
# macOS / Linux
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

### 2. 安装依赖

仓库当前没有提供 `requirements.txt`。可先安装项目中使用的主要包：

```bash
python -m pip install "Django==3.0.14" Pillow easy-thumbnails social-auth-app-django django-extensions
```

如果运行时提示缺少其他模块，请根据异常信息补充安装，并建议将最终依赖固定到 `requirements.txt`。

### 3. 初始化数据库

```bash
python manage.py migrate
python manage.py createsuperuser
```

### 4. 启动开发服务器

```bash
python manage.py runserver
```

打开：

- 首页：<http://127.0.0.1:8000/account/dashboard/>
- 登录页：<http://127.0.0.1:8000/account/login/>
- 管理后台：<http://127.0.0.1:8000/admin/>

项目的 `ALLOWED_HOSTS` 包含 `localhost` 和 `127.0.0.1`，本地开发可以直接使用上述地址。

## 测试

在项目目录 `bookmarks` 下运行：

```bash
python manage.py test
```

## 配置说明

- 默认使用 SQLite 数据库，数据库文件为项目目录下的 `db.sqlite3`。
- 图片和用户头像保存在 `media/`目录下。
- 密码重置邮件使用控制台后端，只会在终端中输出邮件内容，不会真正发送。
- 项目使用自定义邮箱认证后端，可以使用邮箱登录。
- 社交登录依赖相关 Python 包及第三方平台凭据，部署前需要补充相应配置。

## 安全提示

当前代码包含开发环境配置，包括 `DEBUG = True` 和仓库中的固定 `SECRET_KEY`。此项目适合本地学习，不应直接用于生产环境。部署前应通过环境变量保存密钥，关闭调试模式，限制允许访问的主机，并配置合法的 HTTPS、数据库、文件存储和第三方登录参数。
