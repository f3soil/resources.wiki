# Region AO Administration

## Add a new AO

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
1. Add the AO to [QSignups](https://f3soil.slack.com/archives/D04JRJAFGQN):
    1. Manage Region Calendar > Add an AO
    1. Manage Region Calendar > Add a recurring event

## Update the location or schedule of an AO

1. Update the AO in [QSignups](https://f3soil.slack.com/archives/D04JRJAFGQN):
    1. Manage Region Calendar > Edit an AO
    1. Manage Region Calendar > Edit a recurring event
    1. Manage Region Calendar > Delete a recurring event
1. Following the [Best Practices for Managing AOs](https://docs.google.com/document/d/1yRJ4eXtgacgqewplCWsGW7utcEMbSM4O_7zyZaWXZk8/edit#heading=h.1yxc41xjh4w), [submit a workout change request for the F3 Nation Map](https://old.f3nation.com/map-changes/).

## Update for a new Site Q of an AO

1. Invite them to the [#site-qs](https://f3soil.slack.com/archives/C04KUE9BEA0) channel.
1. Grant them the "Workspace Admin" role in [Slack > Administration > Manage members](https://f3soil.slack.com/admin).
1. Update the website:
    1. Move the previous Site Q to the `qs` section and specify their `term`, e.g., [website:content/locations/outer-rim/index.md](https://github.com/f3soil/website/blob/main/content/locations/outer-rim/index.md?plain=1).
    1. Update the `q` to the new Site Q.
1. Update the Weaselbot Site Q config:
    1. Requires our MySQL account.
    2. Update [resources:queries/site-qs.sql](https://github.com/f3soil/resources/blob/main/queries/site-qs.sql), in both CTEs, and run the latter one to update.

## Rename a Black Ops location as an AO

1. [Rename the AO channel](https://slack.com/help/articles/201654073-Rename-a-channel) in Slack.
1. Rename the AO in [QSignups](https://f3soil.slack.com/archives/D04JRJAFGQN):
    1. Manage Region Calendar > Edit an AO.
    1. Change the "AO Title".
1. Update the name on the website:
    1. Rename the AO folder in `content/locations`.
    1. Update the AO `index.md` file under its folder in `content/locations`:
        1. Update both `title` and `name`.
        1. Update `launched` to the new, official launch date.
        1. Doublecheck that the `q` is correct.
    1. Update the site `config.toml`:
        1. Find the block of `[[params.menu.main]]` that corresponds to the Black Ops location.
        1. Update `url` so it matches the folder name from the previous step.
        1. Update `title` so it matches the AO name from the previous step.
        1. Cut the block (`[[params.menu.main]]`, `url`, `title`, and `sector`) and sort it among its other Sector AOs based on its new name (ignoring articles).
    1. Update the AO Map (`static/img/ao_map.png`):
        1. Update the map on [ZeeMaps]( https://www.zeemaps.com/map?group=4619598) (requires password).
        1. Take a screenshot, framed in similar proportions, and replace the [website:static/img/ao_map.png](https://github.com/f3soil/website/blob/main/static/img/ao_map.png).
    1. You can test changes by running `hugo serve` and viewing the local build of the site it links, e.g., http://localhost:1313/.
    1. Once all changes are complete then commit and push (standard Git workflow).
1. Following the [Best Practices for Managing AOs](https://docs.google.com/document/d/1yRJ4eXtgacgqewplCWsGW7utcEMbSM4O_7zyZaWXZk8/edit#heading=h.1yxc41xjh4w), [submit a new workout for the F3 Nation Map](https://old.f3nation.com/submit-new-workout/) (does this require the Nantan?).

# SiteQ AO Administration

## Add a special flag (F3versary, IronPAX, etc.) to a single event

1. Update the event in [QSignups](https://f3soil.slack.com/archives/D04JRJAFGQN):
    1. Manage Region Calendar > Edit a single event
    1. Select the AO
    1. Select the event to edit
    1. Make your changes
    1. *ALWAYS* double check every field, including the Q (which you have to tap/click into), is still correct. There is a bug with QSignups that makes it sometimes remember the values of the fields from a previous session which then effectively overwrite the original, correct values.

## Delete a single event

1. Update the event in [QSignups](https://f3soil.slack.com/archives/D04JRJAFGQN):
    1. Manage Region Calendar > Delete a single event
    1. Select the AO
    1. Select the event to delete

# Slackblasts Administration

## Update the Backblast or PreBlast templates

1. From any Slack channel send the message `/config-slackblast`.
1. In the modal window that pops up select "General Settings".
    - If the modal window never pops up try previous step again.
    - If the modal window pops up but never populates close it and try previous step again.
1. Scroll down to the "Backblast Moleskine Template / Starter" or "Preblast Moleskine Template / Starter" and tap on the body text to edit.
1. Make any changes and then select "Done", then select "Submit", then select "Close".
1. Edits can take some time to appear saved due to some sort of queueing and/or caching. My preferred way to verify edits is to:
    1. Wait 60 seconds.
    1. Switch to another channel.
    1. Send the message `/backblast` to verify content and then back out of it.