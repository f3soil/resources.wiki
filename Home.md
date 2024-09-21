# Playbook

## Add a new AO

TBD

## Update for a new Site Q of an AO

1. Invite them to the [#site-qs](https://f3soil.slack.com/archives/C04KUE9BEA0) channel.
1. Update the website:
    1. Move the previous Site Q to the `qs` section and specify their `term`, e.g., [website:content/locations/outer-rim/index.md](https://github.com/f3soil/website/blob/main/content/locations/outer-rim/index.md?plain=1).
    1. Update the `q` to the new Site Q.
1. Update the Weaselbot config:
    1. Requires our MySQL account.
    2. Update [resources:queries/site-qs.sql](https://github.com/f3soil/resources/blob/main/queries/site-qs.sql), in both CTEs, and run the latter one to update.