# Cheso Image × DeepSeek Harness

English | [简体中文](README.zh.md)

Use [Cheso](https://cheso.ai) in DeepSeek Harness to generate and edit images, product visuals, and illustrations. Preview the result in DeepSeek Harness and continue editing in Cheso.

## Installation and usage

Requires DeepSeek Harness 0.2.1-rc.1 or later with the Web profile.

```sh
dsh plugin --profile web add dsh-cheso-image
```

Open **Plugins → Cheso Image**, connect your Cheso account, and describe the image you want to create or edit. Open the artifact card to preview the result.

## Example prompts

- **Product visual**. Attach a product photo and ask “Keep the packaging and logo as shown. Replace the background with a warm studio setting and leave room for a headline.”
- **Editorial illustration**. Attach an article draft and ask “Create a wide editorial illustration about the article’s main idea. Use a limited palette and keep the image free of text.”
- **Social cover**. Attach your brand references and ask “Create a square cover image with a strong focal point and open space for the title.”

## Features

- Create tasks, wait for results, and view finished files. When Cheso asks a question, DSH shows the question and options and waits for you to answer or skip it.
- Results appear in an artifact card at the end of the turn. Click a file to preview it in the right sidebar.
- Tasks run entirely on Cheso. DSH stores only the conversation, sign-in authorization, and short-lived preview URLs.

| Tool | Purpose |
| --- | --- |
| `cheso_create` | Create a task and immediately return its `task_id` |
| `cheso_wait` | Wait for a task, pause for your response when Cheso asks a question, and return a card linking to the finished files |
| `cheso_stop` | Stop a running Cheso task |
| `cheso_project_files` | List files in an existing project by project ID or full project URL |
| `cheso_login` / `cheso_login_wait` | Show the authorization card, then check sign-in status |
| `cheso_whoami` | Show the signed-in account and credit balance |
| `cheso_logout` | Clear authorization for the current site and ask Cheso to revoke it |
