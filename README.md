<img src="assets/header.svg" width="100%" alt="Layan Aljoudi: software engineering, business analysis and AI products. A tangled line, the rough idea, straightens through requirements, build and test into a working app." />

I turn rough ideas into working products: I talk to users, write the requirements, then build and test the app. I graduated in Software Engineering from Umm Al-Qura University in 2026 with First-Class Honors.

Before that, I was a Business Analyst & QA co-op trainee at **Solutions by stc**. I was the sole business analyst on an internal AI chatbot that reviews and compares documents, from requirements through proof of concept and first trial.

**Open to** graduate roles in technical business analysis, AI solutions and product-focused software engineering, in Saudi Arabia or with relocation. [Message me on LinkedIn](https://www.linkedin.com/in/layan-aljoudi/)

### What are you hiring for?

Pick a role to see the work that fits it.

<details>
<summary><b>Business analyst</b></summary>
<br>

- Sole business analyst on Solutions by stc's internal AI chatbot, from requirements to first trial.
- Wrote and maintained the BRD with 20+ user stories and acceptance criteria, and modeled the processes in BPMN and UML.
- Planned 8 sprints for a 4-member Scrum team and presented live demos to stakeholders and management.
- Surveyed and interviewed blind users to shape the requirements for [Hudai](https://github.com/laljoudi/Hudai).

</details>

<details>
<summary><b>AI solutions</b></summary>
<br>

- [ReqPrint](https://github.com/laljoudi/ReqPrint): every AI answer has to match a strict JSON schema, so the output stays dependable.
- [Hudai](https://github.com/laljoudi/Hudai): YOLOv8 runs on the phone itself, so the app works offline.

</details>

<details>
<summary><b>Software engineer</b></summary>
<br>

- Built ReqPrint alone: React front end, FastAPI back end, Jira sign-in with OAuth 2.0, unit tests and Docker. [Try it live](https://reqprint.onrender.com).
- Built Hudai's main camera screen in Flutter and connected the camera, the AI model and the GPS features in it.

</details>

<details>
<summary><b>QA and testing</b></summary>
<br>

- Owned QA for each iteration at Solutions by stc: test strategy, test cases, test data, defect logs and test reports.
- Ran integration, performance and usability testing on Hudai.

</details>

## Featured projects

<a href="https://github.com/laljoudi/ReqPrint"><img src="assets/reqprint.svg" width="100%" alt="ReqPrint: from project idea to Jira plan" /></a>

Describe a project and answer a short AI interview. ReqPrint writes the requirements document, reviews it as a business analyst, developer and tester would, then creates the epic, stories and dated sprints in your Jira.

**Solo project** · Python, FastAPI, React, Groq, Jira API, OAuth 2.0, Docker<br>
[Try the live demo](https://reqprint.onrender.com) · [See the code](https://github.com/laljoudi/ReqPrint)

<details>
<summary><b>See how it works</b></summary>
<br>

Click a blue step to open the app or the code.

```mermaid
flowchart LR
    A["Describe your idea"] --> B["Answer up to 8 questions"]
    B --> C["Requirements document"]
    C --> D["AI review: analyst, developer, tester"]
    D --> E["Word file"]
    D --> F["Jira epic, stories and sprints"]
    click A "https://reqprint.onrender.com" "Open the live demo"
    click F "https://github.com/laljoudi/ReqPrint/blob/main/jira_push.py" "See the Jira code"
    style A fill:#0969da,color:#fff
    style F fill:#0969da,color:#fff
```

The AI only puts the stories in order. The number of sprints is calculated from the team's weekly capacity, not guessed.

</details>

<br>

<a href="https://github.com/laljoudi/Hudai"><img src="assets/hudai.svg" width="100%" alt="Hudai: spoken Arabic guidance for blind pilgrims at Arafat" /></a>

An offline mobile app that recognizes landmarks, people and crowds through the phone camera and describes them aloud in Arabic. I built the on-device AI pipeline, the GPS arrival detection and the main camera screen, and interviewed blind users to shape the requirements. It was selected for the university's 2026 career and innovation forum.

**Graduation project, team of 4, assistant team lead** · Flutter, YOLOv8, TensorFlow Lite<br>
[Watch the demo](https://drive.google.com/file/d/1aXpJb1kghID7utGyoreYm64Tqz0K6K8w/view?usp=share_link) · [See the code](https://github.com/laljoudi/Hudai)

<details>
<summary><b>See how it works</b></summary>
<br>

1. The camera frame is checked first. If the lens is covered, the app says so.
2. YOLOv8 looks for Jabal Arafah, other mountains, people, crowds and markers, twice per second to save battery.
3. The most urgent message plays first, so a crowd warning comes before directions.
4. GPS confirms when the pilgrim enters the Arafat area.

</details>

### More work

- **[Student Health Data Pipeline](https://github.com/laljoudi/StudentHealthAndDataProcessing)**: takes 1,000 student records from SQL and document storage through PySpark streaming to a Streamlit dashboard.
- **[Focusy](https://github.com/laljoudi/Focusy-App)**: a Flutter to-do list and focus timer, built by a team of three. I built the to-do list and login screens.

## Skills

<img src="assets/stack.svg" width="100%" alt="Python, JavaScript, React, FastAPI, Flutter, TensorFlow, Docker, GitHub Actions, AWS, Jira and Figma" />

| Area | What I work with |
| :-- | :-- |
| **Business analysis** | Requirements elicitation, BRD and SRS, user stories, BPMN, UML |
| **AI** | LLM integration (Groq, Gemini API), prompt engineering, computer vision, YOLOv8 |
| **Development** | Python, JavaScript, Dart, SQL, FastAPI, React, Flutter, REST APIs, OAuth 2.0 |
| **Delivery** | Docker, GitHub Actions, AWS (ECS, ECR, Polly), Render |
| **Testing and process** | Unit, integration and user acceptance testing, Agile (Scrum) |
