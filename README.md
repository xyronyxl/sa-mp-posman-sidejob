<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Press+Start+2P&size=22&duration=3000&pause=500&color=00FFAA&center=true&vCenter=true&width=700&lines=Posman+Sidejob+System;SA-MP+Delivery+Job;Full+Featured+Sidejob;By+%40AufaaaQ" alt="Typing SVG" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/SA--MP-0.3.7-000000?style=flat-square&logo=rocket&logoColor=white" alt="SA-MP" />
  <img src="https://img.shields.io/badge/Pawn-000000?style=flat-square&logo=pawn&logoColor=white" alt="Pawn" />
  <img src="https://img.shields.io/badge/MySQL-R41+-00758F?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/YSI-4.0-FF6B00?style=flat-square&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSI2NCIgaGVpZ2h0PSI2NCIgdmlld0JveD0iMCAwIDY0IDY0Ij48cGF0aCBkPSJNMzIgMkMxNS40IDIgMiAxNS40IDIgMzJzMTMuNCAzMCAzMCAzMCAzMC0xMy40IDMwLTMwUzQ4LjYgMiAzMiAyem0wIDU2QzE3LjYgNTggNiA0Ni40IDYgMzJTMTcuNiA2IDMyIDZzMjYgMTEuNiAyNiAyNi0xMS42IDI2LTI2IDI2eiIgZmlsbD0iI2ZmZiIvPjwvc3ZnPg==&logoColor=white" alt="YSI" />
  <img src="https://img.shields.io/badge/Streamer-2.9.1-00FFAA?style=flat-square&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSI2NCIgaGVpZ2h0PSI2NCIgdmlld0JveD0iMCAwIDY0IDY0Ij48Y2lyY2xlIGN4PSIzMiIgY3k9IjMyIiByPSIzMCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjZmZmIiBzdHJva2Utd2lkdGg9IjQiLz48cGF0aCBkPSJNMzIgMkwzMiAxME0zMiA1NEwzMiA2Mk0yIDMyTDEwIDMyTTU0IDMyTDYyIDMyIiBzdHJva2U9IiNmZmYiIHN0cm9rZS13aWR0aD0iNCIvPjwvc3ZnPg==&logoColor=white" alt="Streamer" />
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=header" alt="Header" />
</p>

<h1 align="center">
  Posman Sidejob System
</h1>

<p align="center">
  <b>Complete Postman Delivery System for SA-MP Servers</b>
</p>

<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=16&duration=2000&pause=1000&color=FF6B00&center=true&vCenter=true&width=500&lines=Original+Script+%40AufaaaQ;Remake+%26+Recode+%40xyronyxl" alt="Credit Typing" />
</p>


## Features

| # | Feature | Description |
|---|---------|-------------|
| 1 | **Delivery System** | 10 delivery points per shift with random routing |
| 2 | **News System** | Read daily news at delivery boxes |
| 3 | **Custom Bikes** | Special postman bikes with unique attachments |
| 4 | **Admin Panel** | Create, edit, delete delivery points easily |
| 5 | **Bonus System** | Earn extra $5,000 for completing all deliveries |
| 6 | **Late Fee System** | Penalty for abandoning the job |
| 7 | **Statistics** | Check your current progress anytime |
| 8 | **Resign System** | Quit job with cooldown period |


## Commands

### Player Commands

| Command | Description |
|---------|-------------|
| `/takepaper` | Take newspaper from the postman bike |
| `/droppaper` | Deliver newspaper to the posman box |
| `/read` | Read daily news at posman box |
| `/posmanstats` | View your current delivery progress |
| `/resignposman` | Quit the posman job |
| `/posmanbonus` | Check bonus availability |

### Admin Commands (Level 4+)

| Command | Description |
|---------|-------------|
| `/createposman` | Create a new delivery box at your position |
| `/editposman [id]` | Edit existing delivery box position |
| `/deleteposman [id]` | Remove a delivery box |
| `/gotoposman [id]` | Teleport to a delivery box |
| `/posmanboxes` | List all delivery boxes |

### News Admin Commands (Level 3+)

| Command | Description |
|---------|-------------|
| `/createstory [title] | [story]` | Create new news |
| `/deletestory [id]` | Remove a news story |
| `/editstory [id] [title] | [story]` | Edit existing news |
| `/liststory` | List all news stories |


## SQL Database

```sql
CREATE TABLE IF NOT EXISTS `posman_map` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `x` float NOT NULL,
  `y` float NOT NULL,
  `z` float NOT NULL,
  `angle` float NOT NULL,
  `world` int(11) NOT NULL DEFAULT 0,
  `interior` int(11) NOT NULL DEFAULT 0,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;

CREATE TABLE IF NOT EXISTS `posman_news` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `title` varchar(128) NOT NULL,
  `story` text NOT NULL,
  `date` varchar(32) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;
```


Installation

1. Place scriptposman.pwn in gamemodes/modules/jobs/side/
2. Add to your main gamemode:
   ```pawn
   #include "modules/jobs/side/scriptposman.pwn"
   ```
3. Execute SQL queries above in your database
4. Compile and run your server


Dependencies

Plugin Version Description
YSI 4.0+ y_hooks for callback handling
MySQL R41+ Database connectivity
Streamer Latest Dynamic objects and 3D labels
Dialog System - For displaying dialogs


Configuration

```pawn
#define MAX_POSMAN_VEHICLE      3    // Max bikes
#define POSMAN_SALARY           15000 // Base salary
#define MAX_POSMAN_BOXES        50   // Max delivery boxes
#define MAX_POSMAN_NEWS         50   // Max news stories
#define POSMAN_DELAY_COOLDOWN   900  // Cooldown after job (seconds)
#define POSMAN_MAX_PROGRESS     10   // Deliveries needed
```


How It Works

1. START    → Press 'H' at posman base (1291.98, -1878.47, 13.55)
2. DELIVER  → Follow checkpoint markers to delivery boxes
3. TAKE     → /takepaper near your bike at checkpoint
4. DROP     → /droppaper near the delivery box
5. COMPLETE → After 10 deliveries, return to base for payment
6. BONUS    → Finish all deliveries without quitting for +$5,000


Requirements

Your gamemode must have these variables/functions:

· PlayerData[playerid][pPosmanSidejob] - Integer
· PlayerData[playerid][pAdmin] - Integer
· PlayerData[playerid][pMaskOn] - Boolean
· FormatNumber() - Number formatting function
· AddPlayerSalary() - Salary system
· SetPosmanDelay() / GetPosmanDelay() - Cooldown system
· SendCustomMessage() - Formatted messages
· PermissionError() - Admin error messages
· SetEngineStatus() - Vehicle engine control
· RandomEx() - Random number generator
· JOB_SLOT - Attached object slot constant


File Structure

```
gamemodes/
└── modules/
    └── jobs/
        └── side/
            └── scriptposman.pwn
```

Credits

Original Script
©AufaaaQ

Remake & Recode
©xyronyxl

<p align="center">
  <a href="https://github.com/AufaaaQ">
    <img src="https://img.shields.io/badge/GitHub-AufaaaQ-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub AufaaaQ" />
  </a>
  <a href="https://github.com/xyronyxl">
    <img src="https://img.shields.io/badge/GitHub-xyronyxl-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub xyronyxl" />
  </a>
  <a href="https://discord.gg/82WFfpaaEX">
    <img src="https://img.shields.io/badge/Discord-Orbit+CloudByte-5865F2?style=flat-square&logo=discord&logoColor=white" alt="Discord" />
  </a>
</p>


License

This project is open source and available under the MIT License.


<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" alt="Footer" />
</p>

<p align="center">
  Made with by AufaaaQ & xyronyxl
</p>
