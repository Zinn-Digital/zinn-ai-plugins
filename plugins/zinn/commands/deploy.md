---
description: Deploy a Zinn Digital app and report the live URL
argument-hint: "[app name or id]"
---

Deploy the Zinn Digital app named "$ARGUMENTS" with the `zinn` MCP server.

1. If no app was named, call `container_apps_list` and ask which app to deploy.
2. Call `container_app_status` for that app and show the current release.
3. Call `container_app_deploy` with the new digest-pinned image. Say first that it replaces the live app and that the previous release stays available to roll back to.
4. Call `container_app_status` again and report the live URL and the new release.
5. If the deploy failed, call `container_app_logs` and explain what went wrong in plain words.

The first call opens a Zinn Digital sign-in in your browser (OAuth). No key is pasted into this chat.
