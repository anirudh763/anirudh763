<h1 align="center">Hi 👋, I'm Anirudh Yadav Boosa</h1>

<h3 align="center">Computer Science senior at UNT building fault-tolerant backends, systems software and accessible apps</h3>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;weight=600&amp;size=22&amp;pause=1200&amp;color=58A6FF&amp;center=true&amp;vCenter=true&amp;width=760&amp;lines=Fault-tolerant+distributed+backends;C%2B%2B17+and+C99+systems+programming;AWS+infrastructure+as+code+with+CDK;Accessibility+research+and+tooling" alt="Fault-tolerant distributed backends, C++17 and C99 systems programming, AWS infrastructure as code with CDK, accessibility research and tooling"/>
</p>

<p align="center">
  <a href="https://linkedin.com/in/anirudhyadavboosa"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&amp;logo=linkedin&amp;logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:anirudhyadav2686@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&amp;logo=gmail&amp;logoColor=white" alt="Email"/></a>
  <a href="https://github.com/anirudh763"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="GitHub"/></a>
  <img src="https://img.shields.io/badge/Open_to-Summer_2027_SWE_internships-2ea44f?style=for-the-badge" alt="Open to Summer 2027 software engineering internships"/>
</p>

<p>
  <b>i love code</b>&nbsp; <img src="https://raw.githubusercontent.com/anirudh763/anirudh763/main/assets/code.svg" height="72" alt="Laptop with code being typed"/> &nbsp;<b>unicorns</b>&nbsp; <img src="https://raw.githubusercontent.com/anirudh763/anirudh763/main/assets/unicorn.svg" height="72" alt="Pixel-art unicorn running"/> &nbsp;<b>and anime</b>&nbsp; <img src="https://raw.githubusercontent.com/anirudh763/anirudh763/main/assets/star.svg" height="72" alt="Spinning throwing star"/>
</p>

## 🖐️ About Me

- 🎓 Computer Science senior at the **University of North Texas** (B.S. expected May 2027)
- 🔬 **Undergraduate Research Assistant** at the DiscoverABILITY Lab and **Senior Thesis Researcher** (CSCE 4999)
- 🔭 I build systems that hold up under failure: durable storage, distributed backends and accessible software
- 🛡️ Thesis: ML-based command validation and anomaly detection for MAVLink drone telemetry (ArduPilot, PX4)
- ☁️ Cloud: serverless AWS infrastructure defined as code in CDK (API Gateway, Lambda, DynamoDB) and tested in LocalStack
- 🏆 CRA UR2PhD Research Award, 2026–27 STARS AI Scholar, merged open-source contribution to Apple's pkl-swift
- 🍥 Anime fan: Naruto, Jujutsu Kaisen, Attack on Titan and Chainsaw Man
- 🌱 Open to **Summer 2027 software engineering internships**
- 📫 Reach me at anirudhyadav2686@gmail.com

## 🎯 Engineering Highlights

Measured results from my projects. Each row links to the repository that holds the code and benchmark records.

| Area | What I built and measured | Where |
| --- | --- | --- |
| **Distributed systems** | Lease-based job queue on PostgreSQL (`FOR UPDATE SKIP LOCKED`): 2,000 jobs, 4 workers and 50 random SIGKILLs, with every job completed exactly once | [LeaseQ](https://github.com/anirudh763/leaseq) |
| **Performance** | Partial index cut claim p50 latency at 1 million rows from about 200 ms to about 3 ms; composite index cut an analysis query from 3,207.8 ms to 61.3 ms | [LeaseQ](https://github.com/anirudh763/leaseq) · [Issue Warehouse](https://github.com/anirudh763/a11y-issue-warehouse) |
| **Cloud and infrastructure as code** | Serverless receipt registry (API Gateway, Lambda, DynamoDB) defined in AWS CDK and tested in LocalStack; Docker and GitHub Actions CI/CD | [FlightSeal](https://github.com/anirudh763/flightseal) |
| **Systems programming** | C++17 log sealer at 363,732 records/s; zero-heap-allocation C99 parser at 342 MB/s, both compiled to WebAssembly | [FlightSeal](https://github.com/anirudh763/flightseal) · [Mavframe](https://github.com/anirudh763/mavframe) |
| **Security and reliability** | SHA-256 hash chain with Ed25519-signed receipts; 25 kill -9 crash tests with no acknowledged record lost; libFuzzer with ASan and UBSan in CI | [FlightSeal](https://github.com/anirudh763/flightseal) · [Mavframe](https://github.com/anirudh763/mavframe) |
| **Data engineering and ML** | ETL pipeline and warehouse of 2,643 issues with 19 data-quality checks; TF-IDF and logistic-regression classifier at F1 0.756 with each repository held out | [Issue Warehouse](https://github.com/anirudh763/a11y-issue-warehouse) |
| **Testing** | Playwright end-to-end tests, pytest and axe-core accessibility checks in CI; 262 passing tests in LeaseQ | [LeaseQ](https://github.com/anirudh763/leaseq) · [CueReport](https://github.com/anirudh763/talkback-triage-pilot) |

## 💻 Projects

### 🚀 Featured Projects

| Preview | Project Name | Description | Link |
| :---: | --- | --- | --- |
| <img src="https://raw.githubusercontent.com/anirudh763/flightseal/main/docs/icon-192.png" width="64" alt="flightseal icon"/> | **HashWing / FlightSeal** | Local-first drone flight log & support-bundle integrity verifier (C++17, WebAssembly, OpenSSL SHA-256/Ed25519) | [Live app](https://flightseal.vercel.app)<br>[Source code](https://github.com/anirudh763/flightseal) |
| <img src="https://raw.githubusercontent.com/anirudh763/leaseq/main/docs/assets/pwa-icon-192.png" width="64" alt="leaseq icon"/> | **LeaseQ** | PostgreSQL-backed lease job queue (`FOR UPDATE SKIP LOCKED`) with crash recovery and live simulator | [Live app](https://leaseq.vercel.app)<br>[Source code](https://github.com/anirudh763/leaseq) |
| <img src="https://raw.githubusercontent.com/anirudh763/mavframe/main/docs/icons/icon-192.png" width="64" alt="mavframe icon"/> | **Mavframe** | Zero-allocation C MAVLink frame parser & browser telemetry inspector (WASM) | [Live app](https://mavframe.vercel.app)<br>[Source code](https://github.com/anirudh763/mavframe) |
| <img src="https://raw.githubusercontent.com/anirudh763/a11y-issue-warehouse/main/docs/icon-192.png" width="64" alt="a11y-issue-warehouse icon"/> | **a11y-issue-warehouse** | Reproducible dataset & browser SQL explorer over 2,643 Android accessibility issues | [Live app](https://a11y-issue-warehouse.vercel.app)<br>[Source code](https://github.com/anirudh763/a11y-issue-warehouse) |
| <img src="https://raw.githubusercontent.com/anirudh763/talkback-triage-pilot/main/docs/icon-192.png" width="64" alt="talkback-triage-pilot icon"/> | **CueReport / TalkBack Triage Pilot** | Offline-first Android TalkBack bug-report checker, GitHub Action, and controlled ablation study | [Live app](https://talkback-triage-pilot.vercel.app)<br>[Source code](https://github.com/anirudh763/talkback-triage-pilot) |

### 🔬 Research

| Project | Description | Status |
| --- | --- | --- |
| **Senior Thesis (CSCE 4999)** | ML-based command validation and anomaly detection for MAVLink telemetry in ArduPilot, with a PX4 software-in-the-loop test environment | In progress |
| **DiscoverABILITY Lab study** | Accessibility evaluation of 26 Android apps for blind and low-vision users: 8,286 app reviews and 1,810 accessibility findings | Under review at Springer UAIS |

### 🤝 Open Source

| Project | Description | Link |
| --- | --- | --- |
| **Apple pkl-swift** | Fixed custom TLS certificates being dropped for project-file settings; merged by an Apple maintainer | [PR #138](https://github.com/apple/pkl-swift/pull/138) |

## 🛠️ Tech Stack & Tools

**Languages**

![C++17](https://img.shields.io/badge/C%2B%2B17-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white) ![C99](https://img.shields.io/badge/C99-00599C?style=for-the-badge&logo=c&logoColor=white) ![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge) ![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript&logoColor=F7DF1E) ![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-121011?style=for-the-badge&logo=gnu-bash&logoColor=white)

**Backend & Distributed Systems**

![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white) ![REST APIs](https://img.shields.io/badge/REST_APIs-0A66C2?style=for-the-badge) ![Job Queues](https://img.shields.io/badge/Job_Queues-5C2D91?style=for-the-badge) ![Concurrency](https://img.shields.io/badge/Concurrency-5C2D91?style=for-the-badge) ![Fault Tolerance](https://img.shields.io/badge/Fault_Tolerance-5C2D91?style=for-the-badge) ![Crash Recovery](https://img.shields.io/badge/Crash_Recovery-5C2D91?style=for-the-badge) ![Idempotency](https://img.shields.io/badge/Idempotency-5C2D91?style=for-the-badge)

**Cloud & DevOps** (AWS services defined in CDK and tested in LocalStack)

![AWS CDK](https://img.shields.io/badge/AWS_CDK-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=FF9900) ![AWS Lambda](https://img.shields.io/badge/AWS_Lambda-FF9900?style=for-the-badge&logo=awslambda&logoColor=white) ![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=for-the-badge&logo=amazondynamodb&logoColor=white) ![API Gateway](https://img.shields.io/badge/API_Gateway-FF4F8B?style=for-the-badge&logo=amazonapigateway&logoColor=white) ![LocalStack](https://img.shields.io/badge/LocalStack-4D29B4?style=for-the-badge) ![Docker](https://img.shields.io/badge/Docker-0db7ed?style=for-the-badge&logo=docker&logoColor=white) ![GitHub Actions CI/CD](https://img.shields.io/badge/GitHub_Actions_CI%2FCD-2671E5?style=for-the-badge&logo=githubactions&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05033?style=for-the-badge&logo=git&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black) ![CMake](https://img.shields.io/badge/CMake-008FBA?style=for-the-badge&logo=cmake&logoColor=white)

**Data & ML**

![ETL Pipelines](https://img.shields.io/badge/ETL_Pipelines-0E7C86?style=for-the-badge) ![SQLite](https://img.shields.io/badge/SQLite-07405e?style=for-the-badge&logo=sqlite&logoColor=white) ![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black) ![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white) ![NLTK](https://img.shields.io/badge/NLTK-154F5B?style=for-the-badge) ![Matplotlib](https://img.shields.io/badge/Matplotlib-ffffff?style=for-the-badge&logo=Matplotlib&logoColor=black)

**Systems & Security**

![WebAssembly](https://img.shields.io/badge/WebAssembly-654FF0?style=for-the-badge&logo=webassembly&logoColor=white) ![OpenSSL](https://img.shields.io/badge/OpenSSL-721412?style=for-the-badge&logo=openssl&logoColor=white) ![SHA-256 and Ed25519](https://img.shields.io/badge/SHA--256_and_Ed25519-721412?style=for-the-badge) ![libFuzzer](https://img.shields.io/badge/libFuzzer-262D3A?style=for-the-badge) ![ASan and UBSan](https://img.shields.io/badge/ASan_and_UBSan-262D3A?style=for-the-badge) ![MAVLink](https://img.shields.io/badge/MAVLink-1F6FEB?style=for-the-badge) ![PX4](https://img.shields.io/badge/PX4-1F6FEB?style=for-the-badge) ![ArduPilot](https://img.shields.io/badge/ArduPilot-1F6FEB?style=for-the-badge)

**Testing & Frontend**

![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white) ![axe-core](https://img.shields.io/badge/axe--core-663399?style=for-the-badge) ![React](https://img.shields.io/badge/React-20232a?style=for-the-badge&logo=react&logoColor=61DAFB) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white) ![WCAG Accessibility](https://img.shields.io/badge/WCAG_Accessibility-005A9C?style=for-the-badge)

---

> 💬 Always open to conversations about backend, systems and accessibility engineering, and to Summer 2027 internship opportunities.

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=anirudh763&amp;theme=tokyonight&amp;hide_border=false" alt="GitHub streak stats"/>
</p>

## 📊 GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.shion.dev/api?username=anirudh763&amp;theme=tokyonight&amp;hide_border=false&amp;include_all_commits=false&amp;count_private=false" alt="GitHub stats for anirudh763"/>
  <img src="https://github-readme-stats.shion.dev/api/top-langs/?username=anirudh763&amp;theme=tokyonight&amp;hide_border=false&amp;include_all_commits=false&amp;count_private=false&amp;layout=compact" alt="Most used languages"/>
</p>

<!-- Proudly created with GPRM ( https://gprm.itsvg.in ) -->
