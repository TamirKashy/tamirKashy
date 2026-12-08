
# Hi, I'm Tamir Shevchenko Kashy 👋

**Software Engineer | Backend & DevOps | Cross-Platform App Developer**

Computer Science undergraduate at Holon Institute of Technology (HIT, expected 2027).

I design, develop, deploy and operate production software — from mobile and desktop applications to SaaS platforms, APIs, AI integrations and cloud infrastructure.

Most of my work involves live products with real users, authentication, billing, security, scalability and uptime concerns rather than practice projects.

🌐 **[tamirkashy.com](https://www.tamirkashy.com)** — Portfolio, CV & AI Assistant  
📫 **tamirkashy13@gmail.com** · [LinkedIn](https://www.linkedin.com/in/tamir-shevchenko-kashy)

> Open to junior and student opportunities in Software Engineering, Backend Development, DevOps and Infrastructure — Israel or remote.

---

## 🚀 What I Do

- **Software Engineering** — Production web, mobile and desktop applications.
- **Backend Development** — REST APIs, authentication, databases, real-time communication and multi-tenant SaaS architecture.
- **DevOps & Infrastructure** — Docker, Linux, CI/CD, virtualization, networking and self-managed hosting infrastructure.
- **Mobile & Desktop Development** — Applications targeting iOS, iPadOS, Android, macOS and Windows.
- **AI Integration** — LLM-powered applications, retrieval-augmented generation, MCP servers and AI-assisted workflows.
- **Product Engineering** — Subscription systems, analytics, localization, monetization and application distribution.

---

## 📱 Mobile & Desktop Applications

[<img src="shely.png" alt="Shely SSH, SFTP and AI Assistant" width="400">](https://shely.app)

### [Shely](https://shely.app) — SSH, SFTP & AI Assistant

A cross-platform server management application built for developers, DevOps engineers, system administrators and homelab enthusiasts.

Shely combines remote server access, file management, infrastructure monitoring and AI-assisted troubleshooting into a single application.

**Target platforms:** iOS · iPadOS · Android · macOS · Windows

- **SSH terminal** — Interactive remote shell with saved connections, SSH keys and customizable terminal controls.
- **SFTP file management** — Remote file browsing, transfers and editing with syntax highlighting.
- **AI-powered assistant** — Context-aware troubleshooting, command suggestions and server management assistance.
- **Human-in-the-loop execution** — Explicit user approval before AI-proposed commands are executed, with granular permission controls.
- **Encrypted credential vault** — Argon2 key derivation and AES-GCM encryption for sensitive connection data.
- **Cross-device synchronization** — Synchronization of saved hosts, preferences and supported account data.
- **Server monitoring** — Infrastructure health and resource monitoring.
- **Subscription architecture** — Tiered plans, AI usage metering, credit allocation and additional credit packs.
- **Team functionality** — Shared infrastructure access and role-based permissions.
- **Internationalization** — Support for 12 languages, including RTL layouts.

**Engineering focus:** SSH · SFTP · Encryption · REST APIs · AI Integration · Cross-Platform Development · Subscription Architecture

[Website](https://shely.app)

---

[<img src="shiftylog.png" alt="ShiftyLog time tracking application" width="400">](https://shiftylog.app)

### [ShiftyLog](https://shiftylog.app) — Time Tracking & Workforce Productivity

A mobile productivity application that helps employees manage working hours, shifts, earnings and workplace wellbeing.

**Platforms:** iOS · Android

- **Time tracking** — Clock in and out, manage breaks and track multiple jobs.
- **Earnings calculation** — Configurable hourly rates, overtime, weekend and holiday compensation.
- **Shift planning** — Calendar-based scheduling, upcoming shifts and reminders.
- **Offline-first functionality** — Track shifts without an internet connection and synchronize when connectivity returns.
- **Cross-device synchronization** — Account-based synchronization between supported devices.
- **Reporting** — Work history, earnings summaries and PDF reports.
- **Firebase Analytics** — Privacy-aware product analytics and user retention measurement.
- **Monetization** — In-app subscriptions, advertising integration and remotely configurable ad placements.
- **User engagement** — Achievements, interactive companions, mini-games and wellbeing reminders.
- **Internationalization** — Multilingual support and accessible interfaces.

**Engineering focus:** Mobile Development · REST APIs · Firebase · Offline Synchronization · Analytics · AdMob · In-App Purchases · CI/CD

[Website](https://shiftylog.app)

---

## 🛠️ Currently in Development

### Filtzy — Photo Filtering Application

A mobile photo editing application focused on a simple, intuitive filtering experience.

- Photo filters and editing tools.
- Optional account creation and cloud-backed data.
- Mobile-first interface designed in Figma.
- Planned subscription and lifetime purchase options.

**Status:** In development

---

## 🌐 SaaS Platforms & Backend Services

[<img src="zapifyapi.png" alt="ZapifyAPI dashboard" width="400">](https://zapifyapi.com)

### [ZapifyAPI](https://zapifyapi.com) — Multi-API Platform & MCP Server

A self-service API platform hosting 40+ APIs across image processing, natural language processing, network diagnostics, developer utilities and data conversion.

- **Published MCP server** — Available on npm as [@zapifyapi/mcp-server](https://www.npmjs.com/package/@zapifyapi/mcp-server), exposing 30+ agent-ready tools over stdio.
- **Agent discovery** — MCP manifest, AI plugin metadata and OpenAPI specifications.
- **Authentication and metering** — Bearer API keys, per-key rate limiting, signed URLs and points-based usage.
- **Project isolation** — Separate API keys and point balances per project.
- **Billing** — Pay-as-you-go credit packs and recurring subscriptions.
- **Containerized deployment** — Docker-based service deployment and management.

**Stack:** PHP · JavaScript · Node.js · MySQL · Docker · MCP SDK

#### Connect ZapifyAPI to your MCP client

```json
{
  "mcpServers": {
    "zapifyapi": {
      "command": "npx",
      "args": ["@zapifyapi/mcp-server"],
      "env": {
        "ZAPIFYAPI_TOKEN": "your_token"
      }
    }
  }
}
```

[Documentation](https://zapifyapi.com/docs/guide-mcp) · [Source Code](https://github.com/TamirKashy/zapifyapi-mcp-server) · [npm](https://www.npmjs.com/package/@zapifyapi/mcp-server) · [Get a Free Token](https://zapifyapi.com/signup)

---

[<img src="zapticket.png" alt="ZapTicket dashboard" width="400">](https://zapticket.app)

### [ZapTicket](https://zapticket.app) — Live Chat & Ticketing SaaS

A multi-tenant customer support platform combining embeddable live chat, real-time messaging and ticket management.

- **Real-time communication** — Persistent WebSocket connections powered by SignalR.
- **Multi-tenant architecture** — Workspace-scoped database queries and tenant isolation.
- **Presence tracking** — Automatic offline fallback from live chat to ticket submission.
- **Dynamic widget configuration** — Branding and widget settings updated without redeployment.
- **Asynchronous CDN delivery** — Non-blocking embedded chat widget.
- **Ticket management** — Priorities, assignments, tags, internal notes and chat-to-ticket conversion.
- **Developer integration** — REST API and dedicated documentation.

**Stack:** C# · .NET · SignalR · Node.js · REST API

[Website](https://zapticket.app) · [Documentation](https://docs.zapticket.app)

---

[<img src="Playfree.png" alt="PlayFree game server dashboard" width="400">](https://playfree.uk)

### [PlayFree](https://playfree.uk) — On-Demand Game Server Hosting

An automated Minecraft Java hosting platform that provisions isolated game servers on demand.

- Automated server provisioning through the Pterodactyl API.
- Containerized game server environments.
- Server lifecycle management and persistent world storage.
- Priority queues and tiered resource allocation.
- Automated DNS SRV records and per-user subdomains.
- Live infrastructure and server status dashboard.
- Resource management designed to support a sustainable free hosting tier.

**Stack:** TypeScript · Next.js · PHP · Docker · Pterodactyl · Coolify

[Website](https://playfree.uk)

---

## ☁️ Infrastructure & DevOps

[<img src="hovixa.png" alt="Hovixa hosting platform" width="400">](https://hovixa.com)

### [Hovixa](https://hovixa.com) — Cloud & Hosting Infrastructure

A hosting platform and self-managed infrastructure environment that I build, maintain and operate.

Rather than treating deployment as a separate responsibility, I manage the infrastructure behind my products — from bare-metal servers to application deployment.

- **Bare-metal infrastructure** — Dedicated servers hosted at OVH.
- **Virtualization** — SolusVM, VPS provisioning and resource allocation.
- **Containerization** — Docker-based application and API environments.
- **Application deployment** — Coolify-managed services and automated deployments.
- **Web hosting** — cPanel/WHM, shared hosting and WordPress environments.
- **Networking** — DNS, SSL/TLS, network configuration and access controls.
- **Disaster recovery** — Dedicated backup infrastructure with restricted network access.
- **Billing infrastructure** — WHMCS and hosting service management.
- **Capacity planning** — Resource allocation, infrastructure costs and service scalability.

**Stack:** Linux · Docker · Coolify · SolusVM · cPanel/WHM · WHMCS · Networking · DNS

[Website](https://hovixa.com)

---

## 🤖 AI & Personal Portfolio

[<img src="tamirkashy.png" alt="Tamir Kashy Portfolio and AI Assistant" width="400">](https://www.tamirkashy.com)

### [Personal Portfolio](https://www.tamirkashy.com) — Portfolio & AI CV Assistant

An interactive portfolio featuring a retrieval-augmented AI assistant that answers questions about my professional background, technical skills and projects.

- Retrieval over CV content, project documentation and professional experience.
- Grounded responses based on available source material.
- Rate-limited public API with bounded response lengths.
- Traditional portfolio content alongside the AI experience.

**Stack:** TypeScript · AI Integration · RAG

[Visit My Portfolio](https://www.tamirkashy.com)

---

## 💻 Technologies & Tools

### Languages

![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

### Backend & Web

![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![SignalR](https://img.shields.io/badge/SignalR-512BD4?style=flat-square)

### DevOps & Infrastructure

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Coolify](https://img.shields.io/badge/Coolify-6B16ED?style=flat-square)
![CI/CD](https://img.shields.io/badge/CI%2FCD-2088FF?style=flat-square)

### Application Platforms

![iOS](https://img.shields.io/badge/iOS-000000?style=flat-square&logo=apple&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![macOS](https://img.shields.io/badge/macOS-000000?style=flat-square&logo=apple&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D4?style=flat-square)

### AI & Developer Tools

![MCP](https://img.shields.io/badge/MCP-222222?style=flat-square)
![LLM Integration](https://img.shields.io/badge/LLM_Integration-412991?style=flat-square)
![REST API](https://img.shields.io/badge/REST_API-009688?style=flat-square)
![WebSocket](https://img.shields.io/badge/WebSocket-010101?style=flat-square)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white)

---

## 🎓 Education & Professional Background

### B.Sc. Computer Science

**Holon Institute of Technology (HIT)**  
Expected graduation: 2027

Academic areas include:

- Algorithms & Data Structures
- Machine Learning
- Databases
- Probability & Mathematics
- Computability & Complexity
- Automata & Formal Languages
- LLM-Augmented Software Engineering

### Enterprise IT & Networking

Before and alongside my degree, I gained three years of hands-on experience in enterprise IT, networking and infrastructure.

My experience includes:

- Enterprise infrastructure deployments for clients including Strauss Group and Microsoft.
- Centrex IP telephony deployments.
- Voice VLAN and QoS configuration.
- Nationwide hardware deployment projects.
- Automated network-based workstation imaging.
- Scaling concurrent device provisioning from 2 to 10+ devices.

This background influences how I approach software engineering: reliability, automation, security and operational efficiency are part of the design process.

---

## 🔭 Currently Working On

- Expanding Shely across mobile and desktop platforms.
- Improving ShiftyLog onboarding, synchronization and user retention.
- Developing Filtzy.
- Extending ZapifyAPI's API catalogue and MCP integrations.
- Improving cloud infrastructure and deployment automation.
- Completing my Computer Science degree.

---

## 📂 A Note on Private Repositories

Most of my repositories are private because they contain production application source code, commercial services or client projects.

One of my public repositories is:

**[zapifyapi-mcp-server](https://github.com/TamirKashy/zapifyapi-mcp-server)** — An MCP server published on [npm](https://www.npmjs.com/package/@zapifyapi/mcp-server).

I'm happy to discuss architecture, implementation details, engineering decisions and code samples during technical interviews.

My live products demonstrate my ability to take software from initial concept through development, deployment, distribution and ongoing production maintenance.

---

## 📫 Let's Connect

[![Portfolio](https://img.shields.io/badge/Portfolio-tamirkashy.com-000000?style=for-the-badge)](https://www.tamirkashy.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/tamir-shevchenko-kashy)
[![Email](https://img.shields.io/badge/Email-Contact_Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:tamirkashy13@gmail.com)

**Building software. Operating infrastructure. Solving real problems.**
