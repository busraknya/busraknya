# Hi, I'm Büşra

I'm a Computer Engineer. I like to understand a problem first and then build the solution.
On the way, I research and learn the tools and methods I need, and I put them into practice in real projects.

## Selected projects

### [TaskFlow – blueprint](https://github.com/busraknya/taskflow-blueprint)
`Next.js` `NestJS` `PostgreSQL` `Redis` `Kotlin` `FastAPI` `scikit-learn` `Docker`

- **Problem:** Small teams lose track of who is doing what, and which tasks will be late.
- **Approach:** I wrote the requirements and the design before the code. Each team gets its own
  delay-risk model, and a model is shown only if it passes a quality gate.
- **Result:** On 9,202 public Jira issues, the model beat the baselines in 5 projects
  (for example PR-AUC 0.88 vs 0.80), but the gain was not statistically confirmed, so the gate
  rejected it. Load test: 20,000 tasks, 50 users, p95 under 50 ms. The code is private; this repo
  shows how I work.

### [MoodVerse – AI mood journal](https://github.com/busraknya/Compose-MoodVerse-Architecture)
`Kotlin` `Jetpack Compose` `TensorFlow Lite` `Room` `Hilt`

- **Problem:** Mood data is private. It should not leave the phone.
- **Approach:** A TensorFlow Lite model analyzes entries on the device, fully offline.
  Entries are stored with Room, and charts show mood over time.
- **Result:** I designed and built it on my own, and it is sold on CodeCanyon.

### [AI Screenshot Organizer](https://github.com/busraknya/ai-screenshot-organizer)
`React` `TypeScript` `FastAPI` `PyTorch` · [live demo](https://ai-screenshot-organizer-gamma.vercel.app/)

*Built during my AI internship at TNC Group.*

- **Problem:** Screenshots pile up, and finding one again is hard.
- **Approach:** I trained an image model (MobileNetV2, transfer learning) on 4,500 images
  in 9 classes. You upload a batch, filter by category and download a ZIP.
- **Result:** About 57% validation accuracy, and about 66% when the classes are grouped into
  broader folders. This is a baseline; OCR is the next step.

### [Supply Chain Delivery Analysis](https://github.com/busraknya/supply-chain-delivery-analysis)
`KNIME` `Excel` `Data cleaning`

- **Problem:** Many orders arrive late. How many, and why?
- **Approach:** A reusable KNIME workflow on 180,519 order items. I removed 7,754 cancelled and
  suspected fraud orders: they were never delivered but counted as "on time".
- **Result:** 57.3% of orders are late (54.8% before cleaning). The main reason is the shipping
  mode, not the region. The workflow writes a monthly Excel report.

### [Resolve – service request time prediction](https://github.com/busraknya/resolve-ml)
`Python` `pandas` `scikit-learn` `Streamlit`

*Built during my AI internship at TNC Group.*

- **Problem:** How many days does a city service request take to close?
- **Approach:** 1,000 closed requests from the City of Melbourne Open Data API. I compared a
  baseline, linear regression, random forest and a log-transformed linear regression.
- **Result:** MAE 9.62 days vs 14.50 for the baseline. R² is still low, so the features explain
  only part of it. The model runs in a small Streamlit app.

### [Memory Collection Web App](https://github.com/busraknya/personal-memory-web-app)
`React` `TypeScript` `Vite` `Firebase` `Cloudinary`

- **Problem:** Guests at a special day needed an easy way to leave a message, a photo or a voice note.
- **Approach:** Firebase for data and login, Cloudinary for media. PDF and ZIP exports are made
  in the browser.
- **Result:** Real people used it.

