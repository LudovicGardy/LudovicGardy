# Ludovic Gardy | Senior Data Scientist & MLOps Engineer

**Freelance · PhD in signal processing and machine learning · Sotis AI.**
I take models from the first question to production, and I build them so that the people who use them adopt them and the teams who inherit them can maintain them.

Ten years of data science, five of them spent industrializing models for large groups, SMEs and startups. I come from research: during my PhD (CNRS · ENAC · Toulouse University Hospital) I invented Halyzia (formerly Ladybird), a deep learning detector of rare epileptic biomarkers in intracerebral EEG, 30 times faster than conventional methods, clinically validated on more than 50 patients by 5 neurologists, then transferred to a MedTech startup.

Since 2023 I work through my own company. Highlights: two and a half years at an agri-food group deploying predictive models and constrained-optimization recommendations across 8 industrial sites (Databricks, MLflow, Azure DevOps), with the gain measured by a controlled field experiment; a legal RAG assistant over tens of thousands of documents; and in 2026, a series of web apps I design, build, secure and host myself, shown below.

**What I bring to a team**

- **Research rigor, production habits.** Measurement defined before the model, results reported with their uncertainty, then pipelines, CI/CD and monitoring.
- **Statistics at senior level.** Inference, experimental design, Bayesian modelling, meta-analysis, published in peer-reviewed journals.
- **LLM systems with guardrails.** Hybrid retrieval, cited answers, measured abstention, capped costs.
- **Tools that get adopted.** Built alongside neurologists and plant operators, not just delivered to them.

Want to work together? Reach me on [LinkedIn](https://www.linkedin.com/in/ludovic-gardy/) or through [sotisai.com](https://www.sotisai.com).

## Projects

### 🚀 Production apps (2026)

Designed, built and deployed end to end: Django, PostgreSQL, Docker, GitHub Actions, hosted on my own servers. The source code is private; live demos are linked where they are public.

<table width="100%">
  <thead>
    <tr>
      <th width="25%">Project</th>
      <th width="75%">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><img src="images/apps/rag.jpg" alt="Document copilot (RAG)" style="width:100%;height:auto;display:block;"></td>
      <td><strong><a href="https://rag.sotisai.com">Document Copilot: a RAG assistant that cites its sources</a></strong><br>Built in response to a hospital's specifications: it answers questions on validated procedures citing document, page and section, and it abstains when the corpus does not hold the answer. Hybrid retrieval (BM25 and embeddings), reranking, confidence score, document versions tracked. Measured guardrails: 18 out-of-corpus traps out of 19 rejected, no legitimate question lost (31 out of 32).<br><br>
      🌐 Live demo: <a href="https://rag.sotisai.com">rag.sotisai.com</a></td>
    </tr>
    <tr>
      <td><img src="images/apps/mlstudio.jpg" alt="Sotis ML Studio" style="width:100%;height:auto;display:block;"></td>
      <td><strong><a href="https://mlstudio.sotisai.com">Sotis ML Studio: no-code machine learning, with its uncertainty</a></strong><br>From a dataset to a usable model without writing code: import, preparation, exploration, training, prediction. Prediction intervals (conformalized quantile regression, Bayesian models with PyMC), risk scoring, anomaly detection, SHAP explanations and a what-if simulator. 31 reference sessions checked against a known ground truth and retrained end to end by CI. scikit-learn, CatBoost, LightGBM, Optuna, DuckDB, Plotly.<br><br>
      🌐 Live app: <a href="https://mlstudio.sotisai.com">mlstudio.sotisai.com</a></td>
    </tr>
    <tr>
      <td><img src="images/apps/missions.jpg" alt="Sotis Missions" style="width:100%;height:auto;display:block;"></td>
      <td><strong><a href="https://jobdar.sotisai.com">Sotis Missions: AI-scored freelance mission watch</a></strong><br>Hundreds of offers come in, a handful deserve attention. It collects freelance missions and tech jobs from about ten sources (robots.txt and rate limits respected), applies a free prefilter, then an LLM reads each offer against the CV and criteria written in plain language, scores it out of 100 and explains the score (Claude Haiku for triage, Sonnet for scoring, prompt caching). LLM spend is capped per account and overall. Kanban follow-up with reminders, invitation-only accounts.<br><br>
      🌐 App: <a href="https://jobdar.sotisai.com">jobdar.sotisai.com</a> (on invitation)</td>
    </tr>
    <tr>
      <td><img src="images/apps/mri_viewer.jpg" alt="3D MRI viewer" style="width:100%;height:auto;display:block;"></td>
      <td><strong><a href="https://www.sotisai.com/medicalimg/">3D MRI Viewer: medical imaging in the browser</a></strong><br>A NIfTI viewer (MRI, brain atlases) that renders everything client side: the volume loads once, then zoom, windowing and colormaps respond instantly. Three synchronized slices, histogram equalization and CLAHE, RAS reorientation and automatic registration to MNI152 space. 12 atlases and a real MRI in free demo, no sign-up. FastAPI service (NiBabel, NumPy, SciPy) and Canvas rendering. Heir of the desktop viewer I built at CNRS in 2019 (<a href="https://github.com/LudovicGardy/ladybird_MRI">ladybird_MRI</a>).<br><br>
      🌐 Live demo: <a href="https://www.sotisai.com/medicalimg/">sotisai.com/medicalimg</a></td>
    </tr>
    <tr>
      <td><img src="images/apps/dirigeant.jpg" alt="Sotis Dirigeant" style="width:100%;height:auto;display:block;"></td>
      <td><strong>Sotis Dirigeant: SASU or EURL, how much to pay yourself</strong><br>A simulator for French company owners: it searches the salary and dividends split that leaves the most net income, in both legal forms, and says which one wins, with the curve of net income and the thresholds that break it. Multi-year trajectories, social rights valued in euros, an AI assistant that knows the simulation, PDF export. Every rate shows its year and its official source.<br><br>
      🔒 Not public yet</td>
    </tr>
    <tr>
      <td><img src="images/apps/dataskills.jpg" alt="Sotis DataSkills" style="width:100%;height:auto;display:block;"></td>
      <td><strong>Sotis DataSkills: the data scientist's everyday tools, step by step</strong><br>A course on the terminal, SQL, Git and Python: four modules, 35 chapters with exercises, solutions and quizzes, and a final project that goes from an empty folder to a repository published on GitHub. A sandbox runs Bash, SQL and Python directly in the browser through WebAssembly (just-bash, SQLite, Pyodide), with nothing executed server side.<br><br>
      🔒 Not public yet</td>
    </tr>
    <tr>
      <td><img src="images/apps/sttbench.jpg" alt="Speech-to-text bench" style="width:100%;height:auto;display:block;"></td>
      <td><strong>Speech-to-text Bench: comparing speech recognition engines</strong><br>First milestone of a transcription tool: it transcribes audio (microphone, file or sample) with the chosen engine, model and quantization, and compares engines on speed, word error rate and domain terms recovered. Local engines (transcribe.cpp with Parakeet, Whisper, Canary, Qwen3-ASR; faster-whisper; mlx-whisper) and APIs (OpenAI, Mistral Voxtral). Runs in Docker on CPU or natively on Mac (Metal, MLX).<br><br>
      🧪 MVP, in progress</td>
    </tr>
  </tbody>
</table>

### 🧠 Research software: signal processing & deep learning (Ladybird / Halyzia)

<table width="100%">
  <thead>
    <tr>
      <th width="25%">Project</th>
      <th width="75%">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><img src="images/section1/image2.1.jpg" alt="ladybird_CNN" style="width:100%;height:auto;object-fit:fill; display:block;"></td>
      <td><strong><a href="https://github.com/LudovicGardy/ladybird_CNN">Ladybird CNN</a></strong><br>This project showcases the algorithm used in the Ladybird software to detect pathological anomalies in epilepsy, with a series of real-world examples. The CNN was trained to recognize these signals on scalograms obtained from intracerebral EEG of epileptic patients. Part of the code is no longer public since the method was transferred to the startup Avrio MedTech; contact me for more information.</td>
    </tr>
    <tr>
      <td><img src="images/section1/image3.jpg" alt="ladybird_performance_steps" style="width:100%;height:auto;object-fit:fill; display:block;"></td>
      <td><strong><a href="https://github.com/LudovicGardy/ladybird_performance_steps">Ladybird Performance Metrics</a></strong><br>This work assesses the performance of the Ladybird method (CNN model & homemade algorithm), focusing on metrics like Sensitivity, Precision, and F-measure. Comparisons are made across anomaly levels (0, 5, 10, 15 dB) against other detectors on gold standard data.</td>
    </tr>
    <tr>
      <td><img src="images/section1/image1.png" alt="ladybird_CNN_weights" style="width:100%;height:auto;object-fit:cover;display:block;"></td>
      <td><strong><a href="https://github.com/LudovicGardy/ladybird_CNN_weights">Ladybird CNN Class Weights</a></strong><br>This project presents a separate study from the Ladybird software, focusing on the results of varying class weights (FR vs non-FR) during CNN training. Note: FR = Fast Ripple, a pathological brain oscillation in epilepsy.</td>
    </tr>
    <tr>
      <td><img src="images/section1/image6.png" alt="ladybird_converter_BIDS" style="width:100%;height:auto;object-fit:fill; display:block;"></td>
      <td><strong><a href="https://github.com/LudovicGardy/ladybird_converter_BIDS">Ladybird BIDS Converter</a></strong><br>Data engineering tool that converts EEG data into a <a href="https://bids.neuroimaging.io/">BIDS-like</a> structure to standardize the format and nomenclature of clinical EEG data from Neuralynx and Micromed systems.</td>
    </tr>
    <tr>
      <td><img src="images/section1/image4.png" alt="convolutional_kernel_density_estimation" style="width:100%;height:auto;object-fit:fill; display:block;"></td>
      <td><strong><a href="https://github.com/LudovicGardy/convolutional_kernel_density_estimation">Convolutional Kernel Density Estimation</a></strong><br>A method designed for robust data visualization and analysis, using an innovative technique specifically developed for anomaly detection in time series. Baptised "Convolutional Kernel Density Estimation" (CKDE), this approach enhances the detection and analysis of anomalies.</td>
    </tr>
    <tr>
      <td><img src="images/section1/image5.png" alt="colormaps_ReBaD" style="width:100%;height:auto;object-fit:fill; display:block;"></td>
      <td><strong><a href="https://github.com/LudovicGardy/colormaps_ReBaD">Colormaps ReBaD</a></strong><br>This project provides insightful data visualization tools, focusing on effective colormaps for detecting anomalies in high-frequency electrical signals, such as pathological anomalies in EEG data. Baptised "Referential Based Delineated" (ReBaD), this technique enhances the clarity and accuracy of anomaly detection.</td>
    </tr>
  </tbody>
</table>

### 📊 Inferential Statistics

<table width="100%">
  <thead>
    <tr>
      <th width="25%">Project</th>
      <th width="75%">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><img src="images/section3/image1.jpg" alt="epicea_epilepsy" style="width:100%;height:auto;"></td>
      <td><strong><a href="https://github.com/LudovicGardy/epicea_epilepsy">Epicea Epilepsy</a></strong><br>This project compares the clinical, MRI, and EEG features of new-onset status epilepticus and non-inaugural status epilepticus to understand their distinctions and outcomes over one year.</td>
    </tr>
    <tr>
      <td><img src="images/section3/image2.jpg" alt="meta_analysis_alzheimer" style="width:100%;height:auto;object-fit:fill; display:block;"></td>
      <td><strong><a href="https://github.com/LudovicGardy/meta_analysis_alzheimer">Alzheimer Meta-Analysis</a></strong><br>This program allows users to reproduce the meta-analysis results from [L. Gardy et al., 2021] and [S. Joubert et al., 2021], published in Neuropsychology Review, or to perform new meta-analyses on other data using the same process and code.</td>
    </tr>
  </tbody>
</table>

<details>
<summary><strong>🗄️ Earlier side projects (Streamlit)</strong></summary>
<br>

- [Game of Life](https://github.com/LudovicGardy/game_of_life): Conway's cellular automaton.
- [Multi-output models](https://github.com/LudovicGardy/app_multi_output_models): a Streamlit tool to explore regression with several target columns.
- [SCI Strategy](https://github.com/LudovicGardy/app_immo_sci_vs_perso): personal purchase versus holding and SCI, for a real estate investment.
- [Asset Management](https://github.com/LudovicGardy/app_asset_management): tracking savings and investments.
- [Sotis Immobilier](https://github.com/LudovicGardy/app_sotisimmo) and its [ETL](https://github.com/LudovicGardy/app_sotisimmo_ETL): French real estate prices from public data.
- [Business Status](https://github.com/LudovicGardy/app_business_status): first version of the SASU or EURL comparison, now Sotis Dirigeant.
- [Team Picker](https://github.com/LudovicGardy/app_teampicker) and [Let's Dine](https://github.com/LudovicGardy/app_lets_have_dinner): small everyday apps.

</details>

## GitHub Contributions

<table>
  <tr>
    <td>
      <a href="https://github.com/anuraghazra/github-readme-stats"><img src="https://github-readme-stats.vercel.app/api?username=LudovicGardy&hide_border=true&show_icons=true" alt="LudovicGardy GitHub Stats" /></a>
    </td>
    <td>
      <a href="https://github.com/anuraghazra/github-readme-stats"><img src="https://github-readme-stats.vercel.app/api/top-langs/?username=LudovicGardy&hide_border=true&langs_count=8&layout=compact" alt="Top Languages" /></a>
    </td>
  </tr>
  <tr>
    <td colspan=2 align="center">
      <a href="https://github.com/DenverCoder1/github-readme-streak-stats"><img src="https://streak-stats.demolab.com?user=LudovicGardy&hide_border=true&background=f6f8fa&currStreakLabel=000000&date_format=j%20M%5B%20Y%5D" alt="LudovicGardy GitHub Streak Stats" /></a>
    </td>
  </tr>
</table>

## Find me

- LinkedIn: [Ludovic Gardy](https://www.linkedin.com/in/ludovic-gardy/)
- Website: [Sotis AI](https://www.sotisai.com), with 31 documented projects in the [portfolio](https://www.sotisai.com/portfolio/)
- PhD thesis: [theses.fr](https://theses.fr/2021TOU30190)
- Publications: [ORCID](https://orcid.org/0000-0002-2977-8831)

<h6 align="left"><img src="https://komarev.com/ghpvc/?username=LudovicGardy&label=COUNTER&color=0e75b6&style=flat" alt="profile views" /></h6>
