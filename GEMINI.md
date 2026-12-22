# Zinn Digital

The `zinn` MCP server manages the user's Zinn Digital account: apps, sites, domains, DNS, backups and support.

- Deploys: `container_apps_list`, `container_app_status`, `container_app_deploy`, `container_app_logs`, `container_app_restart`, `container_app_scale`, `container_app_env_set`.
- Before any tool that changes a live app or site, say what will change and that the previous release stays available to roll back to.
- After a deploy, report the live URL from `container_app_status`.
- The first call signs the user in to Zinn Digital in the browser (OAuth). Never ask for a key in the chat.
