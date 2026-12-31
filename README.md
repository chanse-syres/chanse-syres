<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=1e5c35&height=160&section=header&text=Chanse%20Syres&fontSize=52&fontColor=ffffff&fontAlignY=42&desc=AI%20Agent%20Evaluation%20Engineer%2FSoftware%20Engineer%20%E2%80%A2%20University%20of%20Texas%E2%80%94Austin%2FOregon%20State%20University&descSize=14&descAlignY=68&descColor=a8d5b5" />


<a href="https://chansesyres.com"><img height="23" alt="Portfolio" src="https://img.shields.io/badge/Portfolio-chansesyres.com-1e5c35?style=for-the-badge&logo=safari&logoColor=white" /></a> <a href="https://linkedin.com/in/chanse-syres-691236225"><img height="23" alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Chanse%20Syres-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white" /></a> <a href="mailto:syresc@oregonstate.edu"><img height="23" alt="Email" src="https://img.shields.io/badge/Email-syresc@oregonstate.edu-d14836?style=for-the-badge&logo=gmail&logoColor=white" /></a> <a href="mailto:syresc@utexas.edu"><img height="23" alt="Email" src="https://img.shields.io/badge/Email-syresc@utexas.edu-d14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</div>

---

## 👋 About Me

I'm Chanse, a software engineer in Bend, Oregon. I build full-stack applications and benchmarks for AI coding agents. I maintain [Campus Sports HQ](https://www.campussportshq.com/), a site for tracking college recruiting, transfers and roster changes.

At **Handshake AI**, I contributed to **about 91 benchmark tasks** in summer 2026. I built Docker environments, wrote Python reference solutions and used pytest for regression tests. I reviewed agent patches and CI logs to trace failures back to the code, the tests or the environment.

One Git task taught me to check *when* a test runs. A rebase could hide an invalid change, so I added a check that ran before the rebase. The revised grader rejected all 35 faulty variants and accepted three independent correct solutions.

I later developed **two ML infrastructure benchmarks**. Both passed technical review and were merged.

- **Model export.** I replayed 16,634 requests on CPU to check whether an exported model preserved the original recommendations. PyTorch, ONNX Runtime and an independent NumPy implementation agreed on all 5.1 million integer outputs.
- **Text recognition.** Should a failed OCR job retry on the same worker or start fresh? I tested both the decision and the estimated chance of success. A program could pick the right action every time and still get the probabilities wrong.

My path into software engineering included blue-collar work and an A.A. in Physics at Central Oregon Community College. I earned my B.S. in Computer Science at **Oregon State University** (3.84 GPA) and I'm pursuing an M.S. in Computer Science at **UT Austin**, focused on AI and machine learning.

I'm looking for **full-time roles in backend engineering, full-stack development or AI evaluation**. I prefer remote work and am open to relocating.

---

## 🛠️ Tech Stack

**Languages**

![Python](https://img.shields.io/badge/Python-3776ab?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-f7df1e?style=flat-square&logo=javascript&logoColor=black)
![Kotlin](https://img.shields.io/badge/Kotlin-7f52ff?style=flat-square&logo=kotlin&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479a1?style=flat-square&logo=postgresql&logoColor=white)
![C](https://img.shields.io/badge/C-a8b9cc?style=flat-square&logo=c&logoColor=black)
![PHP](https://img.shields.io/badge/PHP-777bb4?style=flat-square&logo=php&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4eaa25?style=flat-square&logo=gnubash&logoColor=white)

**Frontend & Mobile**

![React](https://img.shields.io/badge/React-61dafb?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285f4?style=flat-square&logo=jetpackcompose&logoColor=white)

**Backend & Databases**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169e1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47a248?style=flat-square&logo=mongodb&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479a1?style=flat-square&logo=mysql&logoColor=white)
![Symfony](https://img.shields.io/badge/Symfony-000000?style=flat-square&logo=symfony&logoColor=white)

**Cloud, DevOps & Testing**

![AWS](https://img.shields.io/badge/AWS%20EC2%2FS3-ff9900?style=flat-square&logo=amazonaws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ed?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-fcc624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-f05032?style=flat-square&logo=git&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0a9edc?style=flat-square&logo=pytest&logoColor=white)
![mypy](https://img.shields.io/badge/mypy-2a6db5?style=flat-square&logo=python&logoColor=white)

---

## 🚀 Featured Projects

### 📱 [Treasure Hunt — Android GPS App](https://github.com/chanse-syres/mobile_treasure_hunt)
> **Kotlin · Jetpack Compose · MVVM · StateFlow · Android SDK**

GPS-based treasure hunt app with real geofence verification using the haversine formula (accurate to <10m). Built with MVVM and StateFlow for reactive, lifecycle-safe UI. Handles runtime permission denial and GPS signal loss.

---

### 🌐 [Full-Stack Portfolio Website](https://github.com/chanse-syres/portfolio-backend-public)
> **React · Node.js · Express · MongoDB · Cloudflare · Render**

Deployed React application with Node/Express REST APIs, MongoDB Atlas persistence, a contact form, and Stripe Checkout. Automated deployments run through Render and Cloudflare.

**Running live at [chansesyres.com](https://chansesyres.com).**

---

### 🔌 [Raw-Socket Traceroute Tool](https://github.com/chanse-syres/traceroute)
> **Python · Raw Sockets · ICMP · RFC-792 · TCP/IP**

Built from scratch using raw sockets; manually constructs RFC-792 ICMP Echo Request packets, computes checksums bit-by-bit, parses TTL-exceeded replies, and reconstructs full hop-by-hop network paths. Zero external dependencies.

---

### 🗄️ [Military Munitions Database](https://github.com/chanse-syres/MilitaryMunitionsdb)
> **Node.js · Express · MySQL · Relational Schema Design**

Full-stack CRUD application with a normalized MySQL schema (6 entities, junction tables, cascading foreign keys). Server-rendered views and async AJAX workflows without page reloads.

---

### ⚙️ [Multi-Robot Coordination (C / POSIX Threads)](https://github.com/chanse-syres/multi_robots)
> **C · POSIX Threads · Concurrent Programming**

Low-level systems project using POSIX threading, mutexes, and shared memory to coordinate concurrent robot processes. Demonstrates OS-level concurrency concepts.

---

## 📊 GitHub Stats

<div align="center">

<img height="160" src="https://ghstats.dev/api/card?username=chanse-syres&theme=light&hide_border=true&title_color=1e5c35&icon_color=1e5c35&text=2d3142&bg=f7f8fb&hide=week,trend,avg,active_day,contributions,repos,followers" />
&nbsp;&nbsp;
<img height="160" src="https://github-readme-stats-fast.vercel.app/api/top-langs/?username=chanse-syres&layout=compact&theme=default&hide_border=true&title_color=1e5c35&text_color=2d3142&bg_color=f7f8fb&langs_count=8" />

Note: My current workflow uses private branch pipelines, so my shipped work (PRs and Contributions) is not showing in GitHub’s public contribution graph.
</div>

---

## 📬 Let's Connect

I'm actively looking for **full-time software engineering and AI-evaluation roles.** If you're hiring or want to discuss a project, reach out:

- 🌐 **Portfolio:** [chansesyres.com](https://chansesyres.com)
- 💼 **LinkedIn:** [linkedin.com/in/chanse-syres-691236225](https://linkedin.com/in/chanse-syres-691236225)
- 📧 **Email:** syresc@oregonstate.edu

## 📄 Resume

Click any page to download the four-page PDF.

<a href="https://raw.githubusercontent.com/chanse-syres/chanse-syres/main/assets/Chanse_Syres_Resume_2026-12.pdf">
  <img width="847" alt="Chanse Syres software engineer resume, page 1" src="./assets/Chanse_Syres_Resume_2026-12-page-1.png" />
</a>
<a href="https://raw.githubusercontent.com/chanse-syres/chanse-syres/main/assets/Chanse_Syres_Resume_2026-12.pdf">
  <img width="847" alt="Chanse Syres software engineer resume, page 2" src="./assets/Chanse_Syres_Resume_2026-12-page-2.png" />
</a>
<a href="https://raw.githubusercontent.com/chanse-syres/chanse-syres/main/assets/Chanse_Syres_Resume_2026-12.pdf">
  <img width="847" alt="Chanse Syres software engineer resume, page 3" src="./assets/Chanse_Syres_Resume_2026-12-page-3.png" />
</a>
<a href="https://raw.githubusercontent.com/chanse-syres/chanse-syres/main/assets/Chanse_Syres_Resume_2026-12.pdf">
  <img width="847" alt="Chanse Syres software engineer resume, page 4" src="./assets/Chanse_Syres_Resume_2026-12-page-4.png" />
</a>

[Download the résumé (PDF)](https://raw.githubusercontent.com/chanse-syres/chanse-syres/main/assets/Chanse_Syres_Resume_2026-12.pdf)

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=1e5c35&height=100&section=footer" />

</div>

<img width="1060" height="838" alt="Screenshot 2026-04-18 174026" src="https://github.com/user-attachments/assets/ddf00dd3-8633-4f8e-9b95-cff5ae907bb8" />
<img width="1060" height="517" alt="Screenshot 2026-04-18 174122" src="https://github.com/user-attachments/assets/d765fcc8-5a54-4ba2-bcf0-41592a84abe2" />
<img width="994" height="821" alt="image" src="https://github.com/user-attachments/assets/69db7c95-c35e-4df4-a423-178598ce6d11" />
<img width="2040" height="1440" alt="1776571623-d565bb49-1bab-4a6f-b0c2-e61e216fdf37" src="https://github.com/user-attachments/assets/a94a878a-8628-4df0-af95-d468b125de4a" />
