# virgil: a home server run like a small production system

virgil is a Linux server I run at home. It gives me private versions of services people usually rent: an AI chat, a photo library, music, books, file storage and game servers. It is in daily use, with real data to protect, so I treat it as an operations project: access control, backups, monitoring, documentation and measured improvement.

*The layout, configuration and security details are left out on purpose.*

## What it does

| Area | How |
| --- | --- |
| System | Debian Linux, Docker Compose, systemd timers |
| Access | Private and encrypted, for approved devices only |
| Private AI | A language model running on the server's own graphics card |
| Media and files | Self-hosted photo, music, book and file sharing apps |
| Backups | Encrypted, every night, with daily, weekly and monthly copies, plus an offsite copy |
| Monitoring | A status page checked every 2 minutes, a daily health report and a live dashboard |

Each app gets only the access it needs.

## A problem worth fixing: the alarm nobody reads

The daily health report showed a warning on **48 of 59 days**. On 47 of those, the only cause was an update or a restart waiting. A warning that is always on gets ignored, so a real fault would have looked like any other day.

The status page now separates "waiting" (yellow) from "broken" (red). The health check was then tested with 13 simulated faults and caught all of them.

## Results

I used 5S, a method from industrial engineering, to organize the server and measured before and after.

| Measure | Before | After |
| --- | --- | --- |
| Addresses to remember | 9 | 1 |
| Services covered by the daily check | 4 of 11 | 11 of 11 |
| Services with written update and undo steps | 1 of 11 | 11 of 11 |
| Time to restore the AI chat from backup | Never tested | 30.6 seconds (one test) |

## What I learned

- **Safe by default beats remembering.** The backup once relied on a list of folders to include, and some were missed. Now it covers whole areas and lists only what to skip.
- **Test the alarm, not only the system.** The old check could miss a dead app while another was healthy.
- **"It opens" does not prove a restore worked.** One app started normally with an empty database. Recovery checks now look at the data itself.

## How it was built

I set the goals and rules, make the decisions and approve every change. I used Claude, an AI assistant, for much of the hands-on work, including scripts, configuration, testing and documentation. The server runs without it.
