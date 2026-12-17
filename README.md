<img src="https://capsule-render.vercel.app/api?type=waving&color=0:F76B8A,50:BB86FC,100:6EE7B7&height=200&section=header&text=Ishani%20Ghosh&fontSize=55&fontColor=ffffff&animation=fadeIn&fontAlignY=35&desc=AI%20Systems%20%E2%80%A2%20Embedded%20ML%20%E2%80%A2%20Computer%20Architecture&descAlignY=57&descSize=17" width="100%"/>

<div align="center">

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=19&duration=3000&pause=1000&color=F76B8A&center=true&vCenter=true&width=650&lines=Building+AI+systems+that+actually+work.;Exploring+the+hardware+behind+intelligence.;From+RAG+pipelines+to+RISC-V+processors.;Learning+how+software+meets+silicon." />
</a>

<br/>

<a href="https://www.linkedin.com/in/ishani-ghosh-275ab331b/">
  <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>
<a href="mailto:ishanighosh60b@gmail.com">
  <img src="https://img.shields.io/badge/Gmail-F76B8A?style=for-the-badge&logo=gmail&logoColor=white"/>
</a>
<a href="https://github.com/ishani2025">
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
</a>

<br/><br/>

<img src="https://komarev.com/ghpvc/?username=ishani2025&label=Profile%20Views&color=F76B8A&style=flat-square"/>

</div>

<br/>

## 🌷 A little about me

I'm **Ishani**, a third-year Computer Science undergraduate at **VIT Chennai**, interested in how intelligent systems work, from the applications we interact with to the hardware executing them.

I started with machine learning and backend development, moved into building multi-agent AI systems, and eventually found myself curious about what happens underneath all those layers of abstraction.

That curiosity has taken me into embedded systems, digital logic, RISC-V architecture and hardware security.

These days, I'm just as excited about designing a circuit that remembers a tamper event as I am about building an AI agent that can diagnose a software failure.

- 🎓 **Studying** — B.Tech Computer Science and Engineering, VIT Chennai '28
- 💼 **Previously** — Software Development Intern @ Opteamix
- 👩🏻‍💻 **Leading** — Projects @ CodeChef VITC Chapter
- 🔬 **Currently building** — A pipelined RV32I processor in Verilog
- 🌱 **Learning** — RTL design, computer architecture and embedded ML
- 🧠 **Curious about** — AI compilers, hardware accelerators and semiconductor design
- 📍 **Based in** — Bangalore, India

<br/>

## 🧭 Where my interests are taking me

```mermaid
flowchart LR
    A["Machine Learning<br/>Computer Vision"]
    B["AI Systems<br/>RAG · Agents"]
    C["Embedded ML<br/>ESP32 · Edge AI"]
    D["Digital Design<br/>HDL · RISC-V"]
    E["AI Hardware<br/>Compilers · Accelerators"]

    A --> B --> C --> D -.-> E

    style A fill:#302438,stroke:#F76B8A,color:#FFFFFF,stroke-width:2px
    style B fill:#302438,stroke:#F76B8A,color:#FFFFFF,stroke-width:2px
    style C fill:#292442,stroke:#BB86FC,color:#FFFFFF,stroke-width:2px
    style D fill:#1C3535,stroke:#6EE7B7,color:#FFFFFF,stroke-width:2px
    style E fill:#20232A,stroke:#6EE7B7,color:#FFFFFF,stroke-width:2px,stroke-dasharray:5 5
```

<div align="center">

**Past explorations → Current work → Future interests**

</div>

<br/>

## ⚡ Hardware & Embedded Systems

### 🔐 Secure Boot Gatekeeper
> Hardware Root of Trust · Digital Logic

<img src="https://img.shields.io/badge/HDL-F76B8A?style=flat-square"/>
<img src="https://img.shields.io/badge/Digital_Logic-BB86FC?style=flat-square"/>
<img src="https://img.shields.io/badge/Hardware_Security-238B78?style=flat-square"/>

Designed a gate-level hardware security circuit that verifies a boot measurement against a trusted reference before allowing execution.

- Built a bitwise XOR comparator with an OR-reduction tree.
- Implemented a sticky lockout register using a D flip-flop and feedback logic.
- Ensured that a detected mismatch remains latched until an explicit reset.

```mermaid
flowchart LR
    A[Boot Measurement] --> C[XOR Comparator]
    B[Trusted Reference] --> C
    C --> D[OR Reduction]
    D --> E[Sticky Lockout]
    E --> F[Boot Enable Logic]
    D --> F
    G[Reset] --> E

    style C fill:#302438,stroke:#F76B8A,color:#fff
    style D fill:#292442,stroke:#BB86FC,color:#fff
    style E fill:#302438,stroke:#F76B8A,color:#fff
    style F fill:#1C3535,stroke:#6EE7B7,color:#fff
```

---

### 🧬 [AcousticML](https://github.com/ishani2025/AccousticML)
> Embedded Machine Learning for Acoustofluidic Cell Sorting

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white"/>
<img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white"/>
<img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white"/>

Led the software side of an interdisciplinary CS + EE project combining machine learning, computer vision and embedded hardware.

- Developed a CNN-based image classification pipeline.
- Built computer vision tools for tracking cell movement.
- Integrated host-side software with ESP32 hardware over USB serial.
- Worked on connecting vision-based measurements with a physical experimental setup.

---

### 🖥️ RV32I Pipelined Processor

<img src="https://img.shields.io/badge/In_Progress-F76B8A?style=flat-square"/>
<img src="https://img.shields.io/badge/Verilog-BB86FC?style=flat-square"/>
<img src="https://img.shields.io/badge/RISC--V-283272?style=flat-square&logo=riscv&logoColor=white"/>
<img src="https://img.shields.io/badge/RTL_Design-238B78?style=flat-square"/>

Building a pipelined RISC-V processor in Verilog to understand how instructions move through a processor at the register-transfer level.

My current focus is datapath design, control logic and pipeline stages.

```mermaid
flowchart LR
    A["IF<br/>Fetch"] --> B["ID<br/>Decode"]
    B --> C["EX<br/>Execute"]
    C --> D["MEM<br/>Memory"]
    D --> E["WB<br/>Write Back"]

    style A fill:#302438,stroke:#F76B8A,color:#fff
    style B fill:#302438,stroke:#F76B8A,color:#fff
    style C fill:#292442,stroke:#BB86FC,color:#fff
    style D fill:#292442,stroke:#BB86FC,color:#fff
    style E fill:#1C3535,stroke:#6EE7B7,color:#fff
```

<div align="center">
<sub>Conceptual five-stage pipeline</sub>
</div>

<br/>

## 🤖 AI Systems & Software Projects

<table>
<tr>
<td width="50%" valign="top">

### 🛡️ [SoCx](https://github.com/ishani2025/SoCx)

**AI-powered Security Operations Center**

A multi-agent system for investigating and responding to security incidents.

Built the Knowledge, Policy and Risk nodes of the supervisor's investigation graph in React.

`React` `Agentic AI` `MITRE ATT&CK`

👥 Team Project

</td>
<td width="50%" valign="top">

### 🔍 [LogSentinel](https://github.com/ishani2025/LogSentinel)

**Automated Root-Cause Analysis**

A multi-agent RAG pipeline for troubleshooting Java and Python logs using locally hosted LLMs.

Includes historical resolution retrieval and a custom prompt evaluation harness.

`FastAPI` `FAISS` `Ollama` `Streamlit`

</td>
</tr>

<tr>
<td width="50%" valign="top">

### ♻️ [AuditOS](https://github.com/ishani2025/auditos-project)

**Mobile Evidence Verification**

An Android application for verifying recycling compliance through camera evidence, perceptual hashing and randomized liveness checks.

`Kotlin` `Flask` `OpenCV` `SQLite`

🥈 **2nd Place — CodeChef VITC Internal Quest**

</td>
<td width="50%" valign="top">

### 🩺 [AcuteAssist](https://github.com/ishani2025/AcuteAssist)

**Clinical Decision-Support Assistant**

Exploring context filtering, locally hosted language models and structured JSON outputs for healthcare applications.

`Android` `Python` `Ollama`

🚧 In Development

</td>
</tr>

<tr>
<td width="50%" valign="top">

### 🎮 [GitBit](https://github.com/ishani2025/GitBit)

**Learn Git Through Gameplay**

A gamified environment that visualizes Git operations like branching, merging, forking and pull requests through interactive 3D experiences.

`React` `Unity` `FastAPI`

🚧 In Development

</td>
<td width="50%" valign="top">

### 📦 [Lost & Found](https://github.com/ishani2025/LOSTANDFOUND)

**Image-Based Object Matching**

A lost-and-found platform that uses computer vision to match reported objects with uploaded images.

Includes Google authentication and database-backed item management.

`OpenCV` `SQLAlchemy` `Google OAuth`

</td>
</tr>
</table>

<div align="center">

[**Explore all my repositories →**](https://github.com/ishani2025?tab=repositories)

</div>

<br/>

## 🛠️ My Technical Toolbox

<div align="center">

### Programming Languages

<img src="https://skillicons.dev/icons?i=c,cpp,python,kotlin,js&theme=dark"/>

### AI & Machine Learning

<img src="https://skillicons.dev/icons?i=tensorflow,opencv&theme=dark"/>

<br/><br/>

<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white"/>
<img src="https://img.shields.io/badge/LangGraph-292442?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Ollama-181717?style=for-the-badge&logo=ollama&logoColor=white"/>
<img src="https://img.shields.io/badge/FAISS-0081CB?style=for-the-badge"/>
<img src="https://img.shields.io/badge/CrewAI-F76B8A?style=for-the-badge"/>
<img src="https://img.shields.io/badge/ChromaDB-6954A5?style=for-the-badge"/>

### Hardware & Embedded Systems

<img src="https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white"/>
<img src="https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white"/>
<img src="https://img.shields.io/badge/HDL-F76B8A?style=for-the-badge"/>
<img src="https://img.shields.io/badge/RISC--V-283272?style=for-the-badge&logo=riscv&logoColor=white"/>
<img src="https://img.shields.io/badge/Verilog_(Learning)-8B5CF6?style=for-the-badge"/>
<img src="https://img.shields.io/badge/UART-238B78?style=for-the-badge"/>

### Frontend & Backend

<img src="https://skillicons.dev/icons?i=react,fastapi,flask,nodejs,androidstudio&theme=dark"/>

### Databases

<img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb,sqlite&theme=dark"/>

### Tools & Infrastructure

<img src="https://skillicons.dev/icons?i=linux,docker,git,github,githubactions,vscode,vercel&theme=dark"/>

</div>

<br/>

## 💼 Experience & Leadership

### Software Development Intern · Opteamix
`June 2026`

- Built a context-aware error log analysis tool using retrieval-augmented generation.
- Developed analyzer and validator agents for root-cause investigation.
- Deployed locally hosted LLMs to process sensitive logs without external API dependencies.
- Set up Docker-based deployment and GitHub Actions CI/CD workflows.

### Project Lead · CodeChef VITC Chapter
`July 2025 — Present`

- Promoted from Core Member to Project Lead.
- Built CTF challenges and event platforms for 250–300 participants.
- Developed interactive games for the annual club expo.

### Building Agents with Agentic AI · IBM
`July 2026`

- Explored LangChain, LangGraph, AutoGen, MCP and agent-to-agent protocols.
- Built workflows using RAG, tool calling, ReAct and multi-agent orchestration.

<br/>

## 📡 Currently Exploring

| Area | What I'm interested in |
|:-----|:----------------------|
| 🖥️ Computer Architecture | RISC-V, pipelining, datapath and control design |
| 🔐 Hardware Security | Root of trust, secure boot and digital logic |
| ⚡ Embedded Intelligence | Edge inference and resource-constrained ML |
| 🧠 AI Infrastructure | Local inference, retrieval and agent reliability |
| 🔧 Compilers | How high-level programs translate into machine instructions |
| 💎 Semiconductor Systems | AI accelerators and hardware-software co-design |

<br/>

## 📊 GitHub Activity

<div align="center">

<img width="49%" src="https://github-readme-stats.vercel.app/api?username=ishani2025&show_icons=true&hide_border=true&bg_color=0D1117&title_color=F76B8A&icon_color=BB86FC&text_color=C9D1D9&rank_icon=github"/>
<img width="49%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=ishani2025&layout=compact&hide_border=true&bg_color=0D1117&title_color=F76B8A&text_color=C9D1D9&langs_count=8"/>

<br/><br/>

<img width="70%" src="https://streak-stats.demolab.com?user=ishani2025&theme=transparent&hide_border=true&ring=F76B8A&fire=F76B8A&currStreakLabel=BB86FC&sideLabels=BB86FC&dates=8B949E&currStreakNum=C9D1D9&sideNums=C9D1D9"/>

<br/><br/>

<img width="98%" src="https://github-readme-activity-graph.vercel.app/graph?username=ishani2025&bg_color=0D1117&color=F76B8A&line=BB86FC&point=6EE7B7&area_color=BB86FC&area=true&hide_border=true&custom_title=Contribution%20Activity"/>

</div>

<br/>

---

<div align="center">

### 🌸 Let's build something interesting.

I'm always happy to talk about AI systems, embedded projects, computer architecture, or the journey from software to silicon.

<a href="mailto:ishanighosh60b@gmail.com">
  <img src="https://img.shields.io/badge/Say_Hello-F76B8A?style=for-the-badge&logo=gmail&logoColor=white"/>
</a>
<a href="https://www.linkedin.com/in/ishani-ghosh-275ab331b/">
  <img src="https://img.shields.io/badge/Connect-8B5CF6?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>

<br/><br/>

<i>Somewhere between training a model and designing the hardware it runs on.</i>

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:F76B8A,50:BB86FC,100:6EE7B7&height=120&section=footer" width="100%"/>
