# pihole

The extras I use with Pi-hole at home on a Raspberry Pi (2022-2023): a small custom blocklist
and two cron jobs that keep Pi-hole up to date without me logging in.

| File | What it does |
|------|--------------|
| `adlist100.txt` | My own blocklist, 7 domains: embedded auto-play video players (the fireworktv CDN) and a few ad and tracking hosts the big lists missed |
| `crontab` | Root crontab: refresh all blocklists at 08:00 daily (`pihole -g`), check for a Pi-hole update at 08:29 |
| `pihole-update-when-push.sh` | Checks the Pi-hole admin page for "update available" and runs `pihole -up` when there is one |
| `pi-hole.daily-8AM.sh` | The 08:00 blocklist refresh line on its own |

## Use the blocklist

In the Pi-hole admin page, go to **Adlists** and add:

```
https://raw.githubusercontent.com/ageek/pihole/main/adlist100.txt
```

Then update gravity: `pihole -g`.

## Use the cron jobs

Copy the script to `/root/`, make it executable (`chmod +x`), and add the two lines from
`crontab` with `sudo crontab -e`. Logs go to `/root/pi-hole-8AM.log` and
`/root/pi-hole-update.log`.

**Note:** written for Pi-hole v5. Pi-hole v6 (2025) replaced the web interface, so the update
check in `pihole-update-when-push.sh` needs re-checking on v6.
