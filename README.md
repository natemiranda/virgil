# virgil

virgil is my home server. It runs a private AI chat, my photo library, music, books, file storage and a couple of game servers. I use it every day.

I've left out the exact setup and security details since this page is public.

## Setup

| Area | What I use |
| --- | --- |
| System | Debian Linux, Docker Compose, systemd timers |
| Access | Private network, approved devices only |
| AI chat | A language model running on the server's own graphics card |
| Backups | Encrypted, every night, plus an offsite copy |
| Monitoring | Status page, daily health report and a live dashboard |

## Fixing the health report

The server writes a health report every morning. When I looked back through it, 48 of 59 days had a warning, and 47 of those were only about a pending update or restart. A real problem would have been easy to miss.

I built a status page that shows yellow when something is waiting and red when something is broken. Then I tested the health check with 13 fake failures, and it caught all of them.

## Organizing it with 5S

5S is a workplace organization method from manufacturing. I'm interested in industrial engineering, so I tried it on the server.

| | Before | After |
| --- | --- | --- |
| Addresses to remember | 9 | 1 |
| Services in the daily check | 4 of 11 | 11 of 11 |
| Services with update and undo steps written down | 1 of 11 | 11 of 11 |
| Time to restore the AI chat from backup | never tested | 30.6 seconds, one test |

## Things that went wrong

- The backup used a list of folders, and a few never made it onto the list. Now it copies everything except what I tell it to skip.
- The health report could miss an app that was down as long as another one was up. Now it checks each one.
- While testing a restore, an app opened fine with an empty database. Now I check that the data is there too.

## Use of AI

I decide what gets built and approve the changes. Claude did a lot of the hands-on work, including scripts, configuration, testing and documentation. The server doesn't need it to run.
