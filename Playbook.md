# Add a new AO

1. Create the channel in Slack following the appropriate naming convention:
    1. For an AO, `so_<color>_ao_<name>`
    1. For a Black Ops, `so_<color>_black_ops_<location>`
1. Invite [PAXminer](https://f3soil.slack.com/archives/D04JV8XT84V) and [Channel Tools](https://f3soil.slack.com/archives/D05PE87NXAA) to the new channel.
1. Invite the Site Q and any relevant PAX to the new channel.
1. Wait an hour for PAXminer to have scanned the Slack channels and then run [queries/backblast-aos.sql](https://github.com/f3soil/resources/blob/main/queries/backblast-aos.sql) to enable PAXminer to scrape the channel.
1. Create a new location `index.md` in a new folder, named `<name>` or `<location>` from (1), in [website:content/locations/](https://github.com/f3soil/website/tree/main/content/locations):
    1. TODO: Document how to get precise GPS coordinates from Google Maps.
    1. TODO: Document how to get `map_embed` link from Google Maps.
1. Update the Weaselbot Site Q config:
    1. Requires our MySQL account.
    2. Update [resources:queries/site-qs.sql](https://github.com/f3soil/resources/blob/main/queries/site-qs.sql), in both CTEs, and run the latter one to update.

# Update for a new Site Q of an AO

1. Invite them to the [#site-qs](https://f3soil.slack.com/archives/C04KUE9BEA0) channel.
1. Update the website:
    1. Move the previous Site Q to the `qs` section and specify their `term`, e.g., [website:content/locations/outer-rim/index.md](https://github.com/f3soil/website/blob/main/content/locations/outer-rim/index.md?plain=1).
    1. Update the `q` to the new Site Q.
1. Update the Weaselbot Site Q config:
    1. Requires our MySQL account.
    2. Update [resources:queries/site-qs.sql](https://github.com/f3soil/resources/blob/main/queries/site-qs.sql), in both CTEs, and run the latter one to update.