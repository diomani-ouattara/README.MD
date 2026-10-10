# Hi, I'm Diomani Ouattara 👋

**Data Scientist** in Edmonton, AB 🇨🇦 · Apziva AI Resident · MIT Professional Education (IDSS)

I build machine learning systems end to end: I frame the business question, audit the data, model it and test it honestly, then deploy and say what to do next. Before data science I spent 12 years in IT management and international logistics in oil & gas. That's why I care about data quality, cost, and whether a model changes what people actually do.

- 🔭 **Now:** Apziva AI Residency — four client projects delivered, each meeting its contracted target
- ☁️ **Just finished:** a 28-day build of a complete ML system on AWS, run for **$0 billed**
- 🌱 **Next:** better features for the taxi-tip model (weather, holidays, airport trips) and infrastructure as code
- 💬 **Open to:** data scientist / ML roles in Edmonton or remote across Canada · English & French

---

## ⭐ Featured work

| Project | What it does | Result |
|---|---|---|
| [**Candidate Ranking & Relevance Feedback**](https://github.com/diomani-ouattara/Portfolio-Data-scientist/blob/main/3-Potential%20Talents%20Ranking.ipynb) · NLP | Ranks job candidates from a keyword search, combining SBERT embeddings with TF-IDF. Re-ranks every time a recruiter stars someone | **~4× recall@10** within four stars, vs ~2× for a control given the same stars · bias audit with a counterfactual test |
| [**MonReader Page-Flip Detection**](https://github.com/diomani-ouattara/Portfolio-Data-scientist/blob/main/4-MonReader_Page_Flip_Detection.ipynb) · Computer vision | A mobile CNN (EfficientNet-B0, PyTorch) tells a scanning app when a page is being flipped | **F1 0.994 on unseen videos** · found leakage in the client's test set · 17 MB model at ~23 FPS on CPU |
| [**AWS in 30 Days**](https://github.com/diomani-ouattara/aws-30-days) · MLOps | Predicts NYC taxi tips from 9.5M trips: S3 → Athena SQL features → SageMaker training → a pipeline that only promotes a model if it clears a bar → batch, endpoint and Lambda serving | **~$87/month → ~$2/month** to run by design · test MAE $1.26, 9¢ better than a one-line rule |
| [**Term Deposit Prediction**](https://github.com/diomani-ouattara/Portfolio-Data-scientist/blob/main/2-Term%20Deposit%20Subscription%20Prediction.ipynb) · Banking | Picks who to call in a campaign where 7% of calls convert | **ROC-AUC 0.949 · 8.9× lift** over the base rate · a segment converting at 2.78× |
| [**Customer Happiness**](https://github.com/diomani-ouattara/Portfolio-Data-scientist/blob/main/1-Predicting%20Customer%20Happiness.ipynb) · Logistics | Predicts unhappy delivery customers from a 6-question survey | Met the 73% target · **halved the survey** with no loss of signal |

📂 Full write-ups, including 21 MIT case studies: **[Portfolio-Data-scientist](https://github.com/diomani-ouattara/Portfolio-Data-scientist)**

## 🧠 How I work

- **Honest numbers first.** I use imbalance-aware metrics instead of headline accuracy, control groups for feedback loops, and validation grouped by video. I also keep a test slice that nothing was tuned on.
- **Cost is part of the model.** Batch scoring beats an always-on endpoint when nobody needs answers at 3 a.m. Partitioned Parquet scans 4.7 MB where CSV scans 314 MB.
- **Bias gets tested, not promised.** Features like network size and location are excluded on evidence and checked with counterfactual tests.

## 🛠️ Toolkit

**Data science** &nbsp;
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-EB4C2C?style=flat-square)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Sentence--Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)

**Cloud & MLOps** &nbsp;
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![S3](https://img.shields.io/badge/S3-569A31?style=flat-square&logo=amazons3&logoColor=white)
![Athena](https://img.shields.io/badge/Athena-8C4FFF?style=flat-square&logo=amazonwebservices&logoColor=white)
![SageMaker](https://img.shields.io/badge/SageMaker-01A88D?style=flat-square&logo=amazonwebservices&logoColor=white)
![Lambda](https://img.shields.io/badge/Lambda-FF9900?style=flat-square&logo=awslambda&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

**Reporting & apps** &nbsp;
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)

## 📬 Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/diomani-ouattara/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:odiomani@yahoo.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/diomani-ouattara/Portfolio-Data-scientist)
