# Nur Satılmış

Computer Engineering student. I work on Android apps, machine learning, speech and
language, and Linux servers — usually not as four separate things.

**Open to:** a **long-term internship** for the spring semester of the 2026–2027
academic year (one full spring term). 

---

## Featured projects

**[Disleksi Okuma Analizi](https://github.com/noura-st/disleksi-okuma-analizi)** · Python · Flutter
A child with dyslexia reads a sentence aloud; the system transcribes it, aligns the
transcript against the expected text, classifies the reading error and recommends an
exercise. I compared five speech-to-text engines on 466 recordings to pick the
backbone — Whisper-medium won on character error rate (0.152), which is the metric
that matters when you are classifying letter-level mistakes. Error detection is
Levenshtein alignment rather than a trained classifier, so the output is a sentence
a parent can act on, not a probability.
`Whisper` · `Google STT` · `wav2vec2` · `FastAPI` · `Flutter` · Turkish NLP

**[Pondora](https://github.com/noura-st/pondora)** · Android · Kotlin
An app for practising social-anxiety exposure. The user completes a graded daily
task and rates their anxiety before and after, on a 1–10 scale. The app plots the
two lines against each other — turning "it wasn't as bad as I feared" into numbers.
`MVVM` · `Room` · `Retrofit` · `Coroutines/Flow` · `WorkManager` · `Lottie`

**[Melanoma Detection](https://github.com/noura-st/melanoma-detection)** · Python
Melanoma vs. benign classification on HAM10000. A from-scratch CNN compared against
eight classical ML pipelines. The point the README argues: the model with 91%
accuracy was missing 69% of melanomas — on imbalanced data, accuracy is the wrong
metric.
`TensorFlow/Keras` · `scikit-learn` · `Flask` · imbalanced data · ROC/AUC

**[LLM Verification](https://github.com/noura-st/llm-verification)** · Python
Six AI experiments on one question: when a language model writes the algorithm, how
do you know it is right? Dynamic A\*, weighted CSP, alpha-beta, first-order logic,
STRIPS planning and POMDP — each with the broken implementation, the fix, and the
measurement. Every table regenerates from the code.
`A*` · `CSP` · `minimax` · `FOL` · `POMDP`

**[Film & Kitap Öneri Sistemi](https://github.com/noura-st/Film-Kitap-Oneri-Sistemi)** · C#
Windows Forms over SQL Server; recommends films and books from your own ratings.
I reopened it a year later, found the passwords were stored in plain text and the
project no longer compiled, and rewrote both — PBKDF2 hashing, one connection string,
transactional saves, 13 tests.

**[NourArt](https://github.com/noura-st/NourArt)** · HTML/CSS
A Turkish art-learning site: landing page, course catalogue, a step-by-step drawing
tutorial, login and register screens. Zero JavaScript — the auto-scrolling slider,
the dropdown and the hover effects are pure CSS. A later version put the registration
form on PHP and MySQL.

---

## Experience

**Summer internship — servers and CI/CD (30 days)**
Linux server administration, container-based deployment and CI/CD setup. Daily work
was bringing up Docker containers, managing them through Portainer, putting services
behind nginx, and maintaining Jenkins pipelines. This is where I first learned the
difference between "it works on my machine" and "it works on the server".

---

## Tools

| Area | What I use |
|---|---|
| Mobile | Kotlin, Android SDK, Jetpack (Navigation, Room, Lifecycle), Retrofit |
| Data / ML | Python, pandas, scikit-learn, TensorFlow/Keras, matplotlib |
| Speech / NLP | Whisper, Google STT, wav2vec2, Levenshtein alignment, Turkish text |
| Systems | Linux, Docker, nginx, Jenkins, Portainer, Git |
| Other | C#, .NET Framework, SQL Server, HTML/CSS |

Interested in: applied AI, Linux systems administration, backend.

---

## Contact

- **LinkedIn:** [nur-satılmış](https://www.linkedin.com/in/nur-sat%C4%B1lm%C4%B1%C5%9F-972a80298)

Happy to talk about internships, projects, or anything above.
