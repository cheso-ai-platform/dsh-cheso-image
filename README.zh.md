# Cheso Image × DeepSeek Harness

[English](README.md) | 简体中文

使用腾讯 [Cheso](https://cheso.ai) 创意平台，生成和编辑图片、产品视觉素材与插画，从智能生成到团队协作，一站式搞定。

## 安装与使用

需要 DeepSeek Harness 0.2.1-rc.1 或更新版本，使用 Web profile。

```sh
dsh plugin --profile web add dsh-cheso-image
```

在「插件 → Cheso Image」里连接 Cheso 账号，然后描述你想生成或编辑的图片。打开产物卡即可预览。

## 使用示例

- **产品配图**。附上产品照片，输入「保留原有包装和标志，换成暖色摄影棚背景，并留出标题空间」。
- **文章插画**。附上文章草稿，输入「围绕文章主旨制作一张横版插画，使用少量颜色，画面无需文字」。
- **社媒封面**。附上品牌参考素材，输入「制作一张方形封面图，突出画面主体，并留出标题位置」。

## 功能

- 支持创建任务、等待结果和展示成品。Cheso 提问时，DSH 会展示问题和选项，等你回答或明确跳过。
- 每个结果在回合末尾显示为产物卡，点击文件即可在右侧栏预览。
- 任务全程在 Cheso 上执行，DSH 侧只保存对话、登录授权和短期预览地址。

| 工具 | 用途 |
| --- | --- |
| `cheso_create` | 创建任务，立即返回 `task_id` |
| `cheso_wait` | 等待任务。有提问时先等用户操作，完成后返回产物卡 |
| `cheso_stop` | 停止正在运行的 Cheso 任务 |
| `cheso_project_files` | 按项目 ID 或完整项目链接查询已有项目的文件 |
| `cheso_login` / `cheso_login_wait` | 显示授权卡，然后检查登录状态 |
| `cheso_whoami` | 查看已登录账号和积分 |
| `cheso_logout` | 清除当前站点的授权，并请求 Cheso 撤销 |
