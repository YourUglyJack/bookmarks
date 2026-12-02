# Bookmarks

[English version](#english)

一个基于 Django 开发的社交图片书签项目，用于保存、展示和分享图片，并建立用户关注关系与动态流。

> 本项目来自个人学习过程中的示例源码，具体参考书名已经无法确认，因此不标注未经核实的书籍信息。

## 功能简介

- 用户注册、登录、退出和密码管理
- 用户资料及头像维护，支持邮箱登录
- 创建图片书签、查看图片详情和无限滚动列表
- 图片点赞、关注用户及查看关注关系
- 用户行为动态流
- 使用浏览器 bookmarklet 快速保存网页图片
- 图片缩略图生成
- Django 管理后台

## 技术栈

- Python、Django 3.0
- SQLite（默认配置）
- HTML、CSS、JavaScript
- `easy-thumbnails`、Pillow
- `social_django`、`django-extensions`
- Django ContentType / GenericForeignKey（用于关联动态行为对象）

## 项目结构

```text
.
└── bookmarks/
    ├── manage.py
    ├── account/       # 用户、资料、认证和关注关系
    ├── actions/       # 用户行为记录和动态流
    ├── images/        # 图片书签、点赞、列表和 bookmarklet
    ├── common/        # 公共工具
    └── bookmarks/     # Django 配置、路由和 ASGI/WSGI
```

## 本地运行

### 1. 创建虚拟环境并安装依赖

在仓库根目录执行：

```bash
cd bookmarks
python -m venv .venv

# macOS / Linux
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1

python -m pip install "Django==3.0.14" Pillow easy-thumbnails social-auth-app-django django-extensions
```

仓库目前没有 `requirements.txt`。如果运行时提示缺少其他模块，请按错误信息补充依赖，并考虑将验证过的版本写入依赖清单。

### 2. 初始化数据库

```bash
python manage.py migrate
python manage.py createsuperuser
```

### 3. 启动开发服务器

```bash
python manage.py runserver
```

常用地址：

- 用户仪表盘：<http://127.0.0.1:8000/account/dashboard/>
- 登录页面：<http://127.0.0.1:8000/account/login/>
- 管理后台：<http://127.0.0.1:8000/admin/>

运行测试：

```bash
python manage.py test
```

## 配置与安全

默认数据库为 SQLite。上传的图片和头像保存在 `media/` 下。密码重置邮件使用控制台邮件后端，邮件内容会输出到运行服务器的终端。社交登录功能需要配置第三方平台凭据。

该仓库包含仅供开发使用的配置（包括 `DEBUG = True` 和固定的 `SECRET_KEY`），不应直接用于生产环境。部署前应通过环境变量管理密钥、关闭调试模式、配置允许的主机、邮件服务、第三方登录凭据，以及生产级静态文件和媒体文件存储。

---

<a id="english"></a>

# English

Bookmarks is a Django learning project for saving, organizing, and sharing images from the web. It also includes user profiles, a follow system, and an activity feed.

> This repository contains code written while studying from a book. The book title is no longer known, so no unverified attribution is included.

## Features

- User registration, login, logout, and password management
- User profiles and profile photos; authentication by email
- Create image bookmarks, view image details, and browse an infinite-scroll list
- Like images, follow users, and view follower relationships
- Activity feed for user actions
- Browser bookmarklet for saving images from web pages
- Image thumbnail generation
- Django admin site

## Tech stack

- Python and Django 3.0
- SQLite (default configuration)
- HTML, CSS, and JavaScript
- `easy-thumbnails` and Pillow
- `social_django` and `django-extensions`
- Django ContentType / GenericForeignKey for associating activity records with different object types

## Project structure

```text
.
└── bookmarks/
    ├── manage.py
    ├── account/       # Users, profiles, authentication, and following
    ├── actions/       # User action records and activity feed
    ├── images/        # Image bookmarks, likes, lists, and bookmarklet
    ├── common/        # Shared utilities
    └── bookmarks/     # Django settings, URLs, and ASGI/WSGI
```

## Run locally

### 1. Create a virtual environment and install dependencies

From the repository root:

```bash
cd bookmarks
python -m venv .venv

# macOS / Linux
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1

python -m pip install "Django==3.0.14" Pillow easy-thumbnails social-auth-app-django django-extensions
```

The repository does not currently include `requirements.txt`. If runtime errors report missing packages, install them as needed and consider recording verified versions in a dependency file.

### 2. Initialize the database

```bash
python manage.py migrate
python manage.py createsuperuser
```

### 3. Start the development server

```bash
python manage.py runserver
```

Useful URLs:

- User dashboard: <http://127.0.0.1:8000/account/dashboard/>
- Login page: <http://127.0.0.1:8000/account/login/>
- Admin site: <http://127.0.0.1:8000/admin/>

Run tests with:

```bash
python manage.py test
```

## Configuration and security

SQLite is the default database. Uploaded images and profile photos are stored under `media/`. Password-reset emails use Django's console email backend and are printed to the server terminal. Social login requires credentials from the relevant third-party providers.

The repository contains development-only settings, including `DEBUG = True` and a hard-coded `SECRET_KEY`; do not use them in production. Before deployment, load secrets from environment variables, disable debug mode, configure allowed hosts, email and social-auth credentials, and use production-grade static and media storage.
