
<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:1D4ED8,100:06B6D4&height=220&section=header&text=Alassane%20Diallo&fontSize=45&fontColor=FFFFFF&animation=fadeIn&fontAlignY=35&desc=Full%20Stack%20Software%20Developer&descAlignY=58&descSize=20"/>

<a href="https://github.com/Adiallo1404">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1000&color=0891B2&center=true&vCenter=true&width=850&lines=Full+Stack+Software+Developer;Java+%7C+Spring+Boot+%7C+React+%7C+Angular;React+Native+%7C+Mobile+Development;AI+Integration+%7C+Microservices+%7C+Cloud;Building+Secure+and+Scalable+Applications" alt="Typing SVG"/>
</a>

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/alassane-diallo-dev)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:alassanediallozig@gmail.com)
[![Live Project](https://img.shields.io/badge/POTTAL_AI-Live_Demo-6366F1?style=for-the-badge&logo=vercel&logoColor=white)](https://pottalai.vercel.app)

![Profile Views](https://komarev.com/ghpvc/?username=Adiallo1404&color=0891b2&style=flat-square&label=Profile+Views)

</div>

---

## 👨‍💻 About Me

I am a **Full Stack Software Developer** passionate about designing and developing secure, scalable and maintainable web and mobile applications.

My technical interests include enterprise software development, artificial intelligence integration, distributed systems, microservices architecture and cloud deployment.

- 💻 Full Stack development with Java, Spring Boot, React and Angular.
- 📱 Mobile application development with React Native.
- 🤖 AI agent integration and intelligent business applications.
- 🔐 Application security, OAuth2, OpenID Connect and Keycloak.
- ☁️ Containerization and cloud deployment.
- 📍 Based in Île-de-France, France.
- 💼 Open to full-time software engineering opportunities (CDI).

---

## 🛠️ Technical Skills

### Backend Development

<p>
<img src="https://skillicons.dev/icons?i=java,spring,maven,hibernate&theme=dark"/>
</p>

Java · Spring Boot · Spring Security · Spring AI · REST APIs · JPA · Hibernate · QueryDSL · MapStruct

### Frontend & Mobile Development

<p>
<img src="https://skillicons.dev/icons?i=react,angular,ts,js,html,css,vite&theme=dark"/>
</p>

React · Angular · React Native · TypeScript · JavaScript · Responsive Design

### Databases

<p>
<img src="https://skillicons.dev/icons?i=postgres&theme=dark"/>
</p>

PostgreSQL · SQL · Relational Database Design

### Artificial Intelligence

![Spring AI](https://img.shields.io/badge/Spring_AI-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-F55036?style=for-the-badge)
![LLM](https://img.shields.io/badge/LLM_Integration-412991?style=for-the-badge)
![AI Agent](https://img.shields.io/badge/AI_Agents-0891B2?style=for-the-badge)
![SSE](https://img.shields.io/badge/SSE_Streaming-0F172A?style=for-the-badge)

### Security & Identity Management

![Keycloak](https://img.shields.io/badge/Keycloak-4D4D4D?style=for-the-badge&logo=keycloak&logoColor=white)
![OAuth2](https://img.shields.io/badge/OAuth2-EB5424?style=for-the-badge)
![OpenID Connect](https://img.shields.io/badge/OpenID_Connect-F78C40?style=for-the-badge)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)

### DevOps & Cloud

<p>
<img src="https://skillicons.dev/icons?i=docker,git,github,vercel,postman,idea,vscode&theme=dark"/>
</p>

Docker · Git · GitHub · Render · Vercel · Neon PostgreSQL · Swagger / OpenAPI

---

## 🚀 Featured Project — POTTAL AI

<div align="center">

<h3>Intelligent Association Management Platform</h3>

![Status](https://img.shields.io/badge/Status-Live-success?style=for-the-badge)
![Version](https://img.shields.io/badge/Version-V3-6366F1?style=for-the-badge)
![Architecture](https://img.shields.io/badge/Architecture-Full_Stack-0891B2?style=for-the-badge)

[![Explore POTTAL AI](https://img.shields.io/badge/Explore_POTTAL_AI-0F172A?style=for-the-badge&logo=vercel&logoColor=white)](https://pottalai.vercel.app)

</div>

**POTTAL AI** is a full stack platform designed to help associations and non-profit organizations manage their operations through a centralized, secure and intelligent digital environment.

### Key Features

- Intelligent AI assistant connected to business data.
- AI tool calling with role-based authorization.
- Conversation history and contextual memory.
- Server-Sent Events (SSE) for AI response streaming.
- Multi-provider AI architecture.
- Member and association management.
- Contributions and payment tracking.
- Multi-currency financial management.
- Hierarchical association management.
- Consolidated financial reporting.
- Project management and budget monitoring.
- PDF and Excel financial exports.
- Document management and notifications.
- Centralized authentication with Keycloak.

### System Architecture

```mermaid
flowchart TD
    U[Users] --> F[React / TypeScript]
    F <-->|OIDC / OAuth2| K[Keycloak]
    F -->|REST API / JWT / SSE| B[Spring Boot API]
    B -->|JWT Validation| K
    B --> D[(PostgreSQL - Neon)]
    B --> A[Spring AI Agent]
    A --> R[AI Model Router]
    R --> G[Groq]
    R -. Optional .-> O[OpenAI]
    R -. Optional .-> C[Anthropic]
    A --> T[Authorized Business Tools]
    T --> B
```

### Project Repositories

| Component | Technologies | Repository |
|---|---|---|
| Backend API | Java, Spring Boot, Spring AI | [View Backend V3](https://github.com/Adiallo1404/GestionAssociations/tree/v3) |
| Frontend | React, TypeScript, Vite | [View Frontend V3](https://github.com/Adiallo1404/gestion-associations-front/tree/v3) |
| Identity Provider | Keycloak, Docker | [View Repository](https://github.com/Adiallo1404/gestassoc-keycloak-image) |
| Live Application | Vercel, Render, Neon | [Open POTTAL AI](https://pottalai.vercel.app) |

---

## 🏗️ Current Focus

- AI-powered enterprise applications.
- Microservices and distributed systems.
- Secure software architecture.
- Full Stack web and mobile development.
- Cloud-native application deployment.
- Software quality and automated testing.

---

## 📊 GitHub Statistics

<div align="center">

<img width="49%" src="https://github-readme-stats.vercel.app/api?username=Adiallo1404&show_icons=true&theme=tokyonight&hide_border=true&rank_icon=github"/>
<img width="41%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Adiallo1404&layout=compact&theme=tokyonight&hide_border=true"/>

<br/>

<img width="75%" src="https://streak-stats.demolab.com?user=Adiallo1404&theme=tokyonight&hide_border=true"/>

</div>

---

## 📈 Contribution Activity

<div align="center">

<img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=Adiallo1404&theme=tokyo-night&hide_border=true&area=true"/>

</div>

---

## 🤝 Let's Connect

I am open to full-time opportunities as a **Full Stack Software Developer**, contributing to innovative projects and building reliable software solutions.

<div align="center">

[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/alassane-diallo-dev)

[![Email](https://img.shields.io/badge/Contact_Me-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:alassanediallozig@gmail.com)

<br/>

**Building technology that creates real impact.**

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:1D4ED8,100:06B6D4&height=120&section=footer"/>


</div>
