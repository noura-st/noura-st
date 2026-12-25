# Nur Satılmış

Computer Engineering student. I work on machine learning, computer vision, speech and
language, and Linux servers — usually not as four separate things.

**Open to:** a **long-term internship** for the spring semester of the 2026-2027
academic year (one full spring term).

---

## Featured projects

**[Disleksi Okuma Analizi](https://github.com/noura-st/disleksi-okuma-analizi)** · Python · Flutter
A child with dyslexia reads a sentence aloud; the system transcribes it, aligns the
transcript against the expected text, classifies the reading error and recommends an
exercise. I compared five speech-to-text engines on 466 recordings to pick the
backbone - Whisper-medium won on character error rate (0.152), which is the metric
that matters when you are classifying letter-level mistakes. Error detection is
Levenshtein alignment rather than a trained classifier, so the output is a sentence
a parent can act on, not a probability.
`Whisper` · `Google STT` · `wav2vec2` · `FastAPI` · `Flutter` · Turkish NLP

**[Melanoma Detection](https://github.com/noura-st/melanoma-detection)** · Python
Melanoma vs. benign classification on HAM10000. A from-scratch CNN compared against
eight classical ML pipelines. The point the README argues: the model with 91%
accuracy was missing 69% of melanomas - on imbalanced data, accuracy is the wrong
metric.
`TensorFlow/Keras` · `scikit-learn` · `Flask` · imbalanced data · ROC/AUC

**[TLS Traffic Classification](https://github.com/noura-st/tls-traffic-classification)** · Python
Encrypted traffic classified from flow statistics alone, without decrypting anything.
A 1D-CNN against logistic regression and random forest on CIC-Darknet2020 (158k
flows), separating both application family and whether traffic went through Tor/VPN.
Most of the work was data discipline rather than modelling: dropping Flow ID, IP and
port columns the model was memorising, removing 24.6% duplicate flows, splitting by
group so one conversation never lands on both sides, and running port and feature
ablations to see what actually carries signal.
`PyTorch` · `1D-CNN` · `CIC-Darknet2020` · data leakage · ablation

**[KalkanFW](https://github.com/noura-st/KalkanFW)** · OPNsense · Python
A feasibility study for turning an old x86/mini PC into a three-zone firewall
(WAN/LAN/DMZ), built as a 1 vCPU / 1 GB OPNsense 26.7 VM. Rules cover DNAT, a
DMZ→LAN block, management only from the LAN and connection-rate limits; 7/7 security
tests passed and a 1-hour iperf3 run with four parallel flows did not crash it (max
343 pf states, ~159 Mbit/s on a single stream). A test caught a real rule gap - a
DMZ→WAN web rule with target "any" also opened DMZ→LAN:80 - and the report keeps the
before/after. Under saturation the logs show bufferbloat without AQM (RTT up to 50 s,
72k retransmits), so the recommendation is fq_codel and 2 cores / 2 GB for production.
`OPNsense` · `FreeBSD` · `pf` · `WAN/LAN/DMZ` · `iperf3` · `nmap` · `Kali`

**[Karbon Ayak İzi Dashboard](https://github.com/noura-st/karbon-dashboard)** · Python
A carbon-footprint web application that refuses to give one number. Every result
carries its formula, the source of the emission factor and a range derived from the
factor's min/max - the same 300 kWh is not one value. FastAPI + SQLite, layered so
the calculation engine runs without a server. 61 tests; no CDN and no chart library,
charts are generated as server-side SVG.
`FastAPI` · `SQLite` · `pytest` · explainability

**[Pondora](https://github.com/noura-st/pondora)** · Android · Kotlin
An app for practising social-anxiety exposure. The user completes a graded daily
task and rates their anxiety before and after, on a 1-10 scale. The app plots the
two lines against each other - turning "it wasn't as bad as I feared" into numbers.
`MVVM` · `Room` · `Retrofit` · `Coroutines/Flow` · `WorkManager` · `Lottie`

**[LLM Verification](https://github.com/noura-st/llm-verification)** · Python
Six AI experiments on one question: when a language model writes the algorithm, how
do you know it is right? Dynamic A\*, weighted CSP, alpha-beta, first-order logic,
STRIPS planning and POMDP - each with the broken implementation, the fix, and the
measurement. Every table regenerates from the code.
`A*` · `CSP` · `minimax` · `FOL` · `POMDP`

---

## More repositories

**[Pentest Scope & Lab Safety](https://github.com/noura-st/pentest-scope-lab-safety)** · Documentation
Authorisation form, asset inventory, test-boundary matrix and rollback plan for an
isolated penetration-testing lab, validated by a tabletop exercise that surfaced five
document gaps and closed four of them the same day.

**[Film & Kitap Öneri Sistemi](https://github.com/noura-st/Film-Kitap-Oneri-Sistemi)** · C#
Windows Forms over SQL Server; recommends films and books from your own ratings. I
reopened it a year later, found the passwords were stored in plain text and the
project no longer compiled, and rewrote both - PBKDF2 hashing, one connection string,
transactional saves, 13 tests.

**[NourArt](https://github.com/noura-st/NourArt)** · HTML/CSS
A Turkish art-learning site: landing page, course catalogue, a step-by-step drawing
tutorial, login and register screens. Zero JavaScript - the auto-scrolling slider,
the dropdown and the hover effects are pure CSS. A later version put the registration
form on PHP and MySQL.

---

## Experience

**Internship — servers and CI/CD**
Linux server work: Docker and docker-compose to bring up an application together with
its PostgreSQL database, Portainer for container, volume and network management, nginx
reverse proxy in front of services, Jenkins build and deployment pipelines, Zabbix and
Grafana for monitoring and log visualisation. This is where I learned the difference
between "it works on my machine" and "it works on the server".

---

## Tools

| Area | What I use |
|---|---|
| Data / ML | Python, pandas, scikit-learn, TensorFlow/Keras, PyTorch, matplotlib |
| Speech / NLP | Whisper, Google STT, wav2vec2, Levenshtein alignment, Turkish text |
| Web / Backend | FastAPI, Flask, PHP, HTML/CSS, MySQL, PostgreSQL, SQL Server |
| Mobile | Kotlin, Android SDK, Jetpack (Navigation, Room, Lifecycle), Retrofit |
| Systems | Linux, OPNsense, pf, Docker, docker-compose, nginx, Jenkins, Portainer, Zabbix, Grafana, Git |

Interested in: applied AI, computer vision, Linux systems administration, network security, backend.

---

## Contact

- **LinkedIn:** [nur-satılmış](https://www.linkedin.com/in/nur-sat%C4%B1lm%C4%B1%C5%9F-972a80298)

Happy to talk about internships, projects, or anything above.
