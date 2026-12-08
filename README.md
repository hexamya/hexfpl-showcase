<div align="center">

<img src="assets/hexfpl-logo.png" alt="HexFPL logo" width="128" />

# HexFPL

### Fantasy Premier League Analytics & Automation

Football data, fantasy insights, and automated delivery — in one Telegram experience.

[![Open HexFPL](https://img.shields.io/badge/Open_HexFPL-Telegram-229ED9?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/hexfplbot)

![Domain](https://img.shields.io/badge/Domain-Fantasy_Football-334155?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-Sports_Analytics-334155?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Telegram-334155?style=flat-square)

</div>

---

## Overview

HexFPL is an independent, data-driven product for Fantasy Premier League (FPL) managers. It brings football data, fantasy analytics, and automated information delivery together through a Telegram bot.

The project combines sports analytics and backend engineering with the practical experience of developing and maintaining a user-facing product across a football season.

## Product focus

Fantasy managers make recurring decisions about players, transfers, captaincy, and squad selection. The underlying information is distributed across data sources and changes throughout each gameweek.

HexFPL aims to make this information more accessible by collecting, processing, and presenting relevant fantasy football data in a messaging-first experience.

## Core areas

| Area | Description |
| :--- | :--- |
| **Fantasy data integration** | Collect and organize relevant FPL data for downstream analysis. |
| **Player and team analytics** | Work with player performance, team information, and fantasy metrics. |
| **Fantasy insights** | Support interpretation of data for gameweek decisions. |
| **Telegram experience** | Deliver information in a familiar, accessible messaging environment. |
| **Automation** | Reduce repetitive manual work in collecting and distributing information. |
| **Product development** | Iterate on the user experience and maintain the service throughout the season. |

## Conceptual system design

```mermaid
flowchart TD
    A["Football and FPL data"] --> B["Data integration"]
    B --> C["Processing and validation"]
    C --> D["Structured fantasy data"]
    D --> E["Analytics and presentation"]
    E --> F["Telegram bot"]
    U["FPL managers"] --> F
    F --> U
    S["Scheduled workflows"] --> B
```

*Conceptual workflow; private implementation details are omitted.*

## Engineering focus

| Challenge | Design objective |
| :--- | :--- |
| Time-sensitive data | Keep information relevant during gameweeks and deadlines. |
| Data consistency | Process changing player, team, and fantasy records reliably. |
| Usability | Make analytical information understandable in a messaging interface. |
| Automation | Minimize repetitive manual collection and delivery tasks. |
| Maintainability | Adapt the product as the fantasy season and its data evolve. |

## Technology focus

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram_Bot_API-229ED9?style=flat-square&logo=telegram&logoColor=white)
![APIs](https://img.shields.io/badge/API_Integration-475569?style=flat-square)
![Data analytics](https://img.shields.io/badge/Data_Analytics-475569?style=flat-square)
![Automation](https://img.shields.io/badge/Automation-475569?style=flat-square)

The project brings together Python development, data integration, analytics, Telegram bot development, and automated workflows.

## My role

**Hesam Jafari — Creator & Developer**

I developed and maintained HexFPL, contributing across product development, backend engineering, fantasy football data integration, analytics, and Telegram-based delivery.

HexFPL reflects the intersection of my interests in football, data science, automation, and building practical digital products.

---

<div align="center">

**[Launch @HexFPLBot](https://t.me/hexfplbot)** · [Developer profile](https://github.com/hexamya)

<sub>Public product showcase. Private source code and user data are not included. HexFPL is an independent project and is not affiliated with the Premier League.</sub>

</div>
