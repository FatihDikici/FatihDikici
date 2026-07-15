<div align="center">

<img src="assets/hero.svg" width="100%" alt="Fatih Dikici — Computer Engineer · .NET Backend Developer"/>

<br/>

<a href="https://www.linkedin.com/in/fatihdikici/">
  <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/>
</a>
<a href="mailto:fatih.dikici5734@gmail.com">
  <img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"/>
</a>
<a href="https://github.com/FatihDikici">
  <img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub"/>
</a>
<img src="https://img.shields.io/badge/status-open_to_work-3fb950?style=flat-square" alt="Open to work"/>
<img src="https://komarev.com/ghpvc/?username=FatihDikici&style=flat-square&color=6366F1&label=requests" alt="Profile views"/>

</div>

<br/>

> [!NOTE]
> **This profile is a REST API.** I build them for a living, so it seemed only fair that mine
> should be one too. Every section below is an endpoint. Pick a route and send a request.

<br/>

### &nbsp;&nbsp;Available Routes

<table>
<tr><td width="90"><b>METHOD</b></td><td width="230"><b>ENDPOINT</b></td><td><b>DESCRIPTION</b></td></tr>
<tr><td><code>GET</code></td><td><a href="#whoami"><code>/v1/whoami</code></a></td><td>Identity, focus and current state</td></tr>
<tr><td><code>GET</code></td><td><a href="#architecture"><code>/v1/architecture</code></a></td><td>How a request travels through what I build</td></tr>
<tr><td><code>GET</code></td><td><a href="#stack"><code>/v1/stack</code></a></td><td>Languages, frameworks and tooling</td></tr>
<tr><td><code>GET</code></td><td><a href="#projects"><code>/v1/projects</code></a></td><td>Things I have shipped</td></tr>
<tr><td><code>GET</code></td><td><a href="#education"><code>/v1/education</code></a></td><td>Where the fundamentals came from</td></tr>
<tr><td><code>GET</code></td><td><a href="#metrics"><code>/v1/metrics</code></a></td><td>Live GitHub telemetry</td></tr>
<tr><td><code>POST</code></td><td><a href="#contact"><code>/v1/contact</code></a></td><td>Start a conversation</td></tr>
</table>

<br/>

---

<a id="whoami"></a>

## <img src="https://img.shields.io/badge/GET-3fb950?style=flat-square&logoColor=white" alt="GET"/> &nbsp;`/v1/whoami`

```http
HTTP/1.1 200 OK
Content-Type: application/json
X-Response-Time: 12ms
```

```json
{
  "name": "Fatih Dikici",
  "title": "Computer Engineer · .NET Backend Developer",
  "location": { "country": "Turkey", "remote": true },

  "currently_building": [
    "ASP.NET Core Web APIs",
    "RESTful services designed to outlive their first release",
    "Backends that stay readable at 3 a.m."
  ],

  "principles": [
    "Clean Architecture",
    "CQRS",
    "SOLID",
    "Separation of Concerns"
  ],

  "also_fluent_in": {
    "mobile": ["Swift", "UIKit", "VIPER", "Firebase"],
    "web": ["JavaScript", "HTML5", "CSS3"]
  },

  "philosophy": "A feature ships once. The code that carries it gets read a hundred times.",
  "status": "open_to_opportunities"
}
```

<br/>

---

<a id="architecture"></a>

## <img src="https://img.shields.io/badge/GET-3fb950?style=flat-square&logoColor=white" alt="GET"/> &nbsp;`/v1/architecture`

<div align="center">
  <img src="assets/pipeline.svg" width="100%" alt="Request lifecycle through Clean Architecture: client, API, application, domain, infrastructure, database"/>
</div>

> Most profiles list *Clean Architecture* as a badge. This is what it actually means when a
> request hits one of my APIs — the call moves inward through the layers, the domain stays
> ignorant of everything around it, and a `200 OK` finds its way back out.

<br/>

---

<a id="stack"></a>

## <img src="https://img.shields.io/badge/GET-3fb950?style=flat-square&logoColor=white" alt="GET"/> &nbsp;`/v1/stack`

<table>
<tr>
<td width="176" valign="middle"><br/>&nbsp;<b>Core</b><br/><br/></td>
<td valign="middle"><br/>
<img src="https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=csharp&logoColor=white"/>
<img src="https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white"/>
<img src="https://img.shields.io/badge/ASP.NET_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white"/>
<img src="https://img.shields.io/badge/Web_API-0078D4?style=flat-square&logo=dotnet&logoColor=white"/>
<img src="https://img.shields.io/badge/REST-009688?style=flat-square&logo=fastapi&logoColor=white"/>
<br/><br/></td>
</tr>
<tr>
<td valign="middle">&nbsp;<b>Persistence</b></td>
<td valign="middle">
<img src="https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white"/>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/EF_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white"/>
<br/><br/></td>
</tr>
<tr>
<td valign="middle">&nbsp;<b>Design</b></td>
<td valign="middle">
<img src="https://img.shields.io/badge/Clean_Architecture-6366F1?style=flat-square"/>
<img src="https://img.shields.io/badge/CQRS-6366F1?style=flat-square"/>
<img src="https://img.shields.io/badge/SOLID-6366F1?style=flat-square"/>
<img src="https://img.shields.io/badge/Dependency_Injection-6366F1?style=flat-square"/>
<br/><br/></td>
</tr>
<tr>
<td valign="middle">&nbsp;<b>Security</b></td>
<td valign="middle">
<img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white"/>
<img src="https://img.shields.io/badge/Role_Based_Authorization-34495E?style=flat-square&logo=auth0&logoColor=white"/>
<br/><br/></td>
</tr>
<tr>
<td valign="middle">&nbsp;<b>Mobile</b></td>
<td valign="middle">
<img src="https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white"/>
<img src="https://img.shields.io/badge/UIKit-2396F3?style=flat-square&logo=apple&logoColor=white"/>
<img src="https://img.shields.io/badge/VIPER-000000?style=flat-square&logo=apple&logoColor=white"/>
<img src="https://img.shields.io/badge/Firebase-DD2C00?style=flat-square&logo=firebase&logoColor=white"/>
<img src="https://img.shields.io/badge/Alamofire-EF4035?style=flat-square&logo=swift&logoColor=white"/>
<br/><br/></td>
</tr>
<tr>
<td valign="middle">&nbsp;<b>Web</b></td>
<td valign="middle">
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black"/>
<img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white"/>
<img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white"/>
<br/><br/></td>
</tr>
<tr>
<td valign="middle">&nbsp;<b>Toolchain</b></td>
<td valign="middle">
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white"/>
<img src="https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white"/>
<img src="https://img.shields.io/badge/Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black"/>
<img src="https://img.shields.io/badge/Visual_Studio-5C2D91?style=flat-square&logo=visualstudio&logoColor=white"/>
<br/><br/></td>
</tr>
</table>

<br/>

---

<a id="projects"></a>

## <img src="https://img.shields.io/badge/GET-3fb950?style=flat-square&logoColor=white" alt="GET"/> &nbsp;`/v1/projects`

<table>
<tr>
<td width="50%" valign="top">

#### 🏥 &nbsp;Hospital Appointment Automation

Appointment management platform where patients, doctors and administrators each see a
different system through the same API — access is decided by role, not by screen.

<sub>
<img src="https://img.shields.io/badge/ASP.NET_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white"/>
<img src="https://img.shields.io/badge/EF_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white"/>
<img src="https://img.shields.io/badge/MSSQL-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white"/>
<img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white"/>
<img src="https://img.shields.io/badge/Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black"/>
</sub>

`Clean Architecture` `Role-Based Auth` `RESTful API`

</td>
<td width="50%" valign="top">

#### 🏦 &nbsp;Banking Mobile Application

iOS banking client built on VIPER, handling IBAN transfers, balances and transaction
history — the kind of domain where a rounding error is not a cosmetic bug.

<sub>
<img src="https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white"/>
<img src="https://img.shields.io/badge/UIKit-2396F3?style=flat-square&logo=apple&logoColor=white"/>
<img src="https://img.shields.io/badge/Firebase-DD2C00?style=flat-square&logo=firebase&logoColor=white"/>
<img src="https://img.shields.io/badge/Alamofire-EF4035?style=flat-square&logo=swift&logoColor=white"/>
</sub>

`VIPER` `Firestore` `Firebase Auth`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🎬 &nbsp;AI Movie & TV Recommender

iOS app that turns viewing taste into recommendations, with Gemini doing the reasoning
and a VIPER module keeping the app from becoming a prompt wrapper.

<sub>
<img src="https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white"/>
<img src="https://img.shields.io/badge/UIKit-2396F3?style=flat-square&logo=apple&logoColor=white"/>
<img src="https://img.shields.io/badge/Firebase-DD2C00?style=flat-square&logo=firebase&logoColor=white"/>
<img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white"/>
</sub>

`VIPER` `Kingfisher` `Alamofire`

</td>
<td width="50%" valign="top">

#### 🧠 &nbsp;Stress Management Platform

Web application supporting emotional relaxation and stress tracking, backed by a
PostgreSQL API where the data is personal enough to take authorization seriously.

<sub>
<img src="https://img.shields.io/badge/ASP.NET_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white"/>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white"/>
</sub>

`Clean Architecture` `Role-Based Auth`

</td>
</tr>
</table>

<br/>

---

<a id="education"></a>

## <img src="https://img.shields.io/badge/GET-3fb950?style=flat-square&logoColor=white" alt="GET"/> &nbsp;`/v1/education`

<table>
<tr>
<td width="56" align="center" valign="top"><br/><b>🎓</b></td>
<td valign="top"><br/>

**Sakarya University** &nbsp;·&nbsp; <sub>`2021 — 2025`</sub>
<br/>
<sub>Bachelor's Degree — Computer Engineering</sub>

</td>
</tr>
<tr>
<td align="center" valign="top"><br/><b>📘</b></td>
<td valign="top"><br/>

**Doğuş University** &nbsp;·&nbsp; <sub>`2019 — 2021`</sub>
<br/>
<sub>Associate Degree — Computer Programming</sub>
<br/><br/>

</td>
</tr>
</table>

<br/>

---

<a id="metrics"></a>

## <img src="https://img.shields.io/badge/GET-3fb950?style=flat-square&logoColor=white" alt="GET"/> &nbsp;`/v1/metrics`

<div align="center">

<img height="160" src="https://github-readme-stats-rickstaa.vercel.app/api?username=FatihDikici&show_icons=true&hide_border=true&title_color=6366f1&icon_color=6366f1&text_color=8b949e&bg_color=0d1117&include_all_commits=true&rank_icon=github" alt="GitHub stats"/>
<img height="160" src="https://github-readme-stats-rickstaa.vercel.app/api/top-langs?username=FatihDikici&layout=compact&hide_border=true&title_color=6366f1&text_color=8b949e&bg_color=0d1117&langs_count=8" alt="Top languages"/>

<br/><br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=FatihDikici&bg_color=0d1117&color=8b949e&line=6366f1&point=ffffff&area=true&area_color=6366f1&hide_border=true&custom_title=Commit%20Throughput" width="98%" alt="Contribution activity"/>

</div>

<br/>

---

<a id="contact"></a>

## <img src="https://img.shields.io/badge/POST-d29922?style=flat-square&logoColor=white" alt="POST"/> &nbsp;`/v1/contact`

```bash
curl -X POST https://api.fatihdikici.dev/v1/contact \
  -H "Content-Type: application/json" \
  -d '{ "from": "you", "subject": "Lets build something" }'
```

```http
HTTP/1.1 202 Accepted
Location: mailto:fatih.dikici5734@gmail.com
```

<div align="center">
<br/>

I read every one of these. Backend roles, collaborations, or an interesting problem — all welcome.

<br/>

<a href="https://www.linkedin.com/in/fatihdikici/">
  <img src="https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
</a>
<a href="mailto:fatih.dikici5734@gmail.com">
  <img src="https://img.shields.io/badge/Send_an_Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
</a>

</div>

<br/>

---

<details>
<summary>&nbsp;<code>GET /v1/free-time</code></summary>

<br/>

```http
HTTP/1.1 404 Not Found
Content-Type: application/json
Retry-After: "after the next deploy"
```

```json
{
  "error": "not_found",
  "message": "No free time at this resource. It was last seen refactoring something that already worked."
}
```

</details>

<br/>

<div align="center">
<sub>Built by hand — every SVG on this page is authored in this repo, not generated by a service.</sub>
</div>
