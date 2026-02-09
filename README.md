# **VozCiudadana: CR Media & Legislative Observatory**

## **About the Project**

**VozCiudadana** is an open-source pipeline designed to monitor, transcribe, and analyze public discourse in Costa Rica. By leveraging state-of-the-art **Automatic Speech Recognition (ASR)** and **Natural Language Processing (NLP)**, we turn thousands of hours of audio from the Legislative Assembly and local radio stations into a searchable, categorized, and transparent database.

The project aims to empower citizens, journalists, and researchers to track political promises, detect hate speech, and analyze vocabulary trends in our national conversation.

---

## **Research Lines & Student Participation**

This project is a bridge between **Data Science, Linguistics, and Political Science.**

### **Track 1: Audio Harvesting (Data Engineering)**

* **Objective:** Build scrapers and stream-recorders for public audio sources.
* **Activities:** * Automating the download of YouTube sessions from the *Asamblea Legislativa*.
* Setting up "Radio Listeners" using Python to capture live streams from news stations (e.g., Radio Columbia, Monumental).
* Implementing audio chunking and normalization.



### **Track 2: Transcription Engine (ASR)**

* **Objective:** Optimize speech-to-text for the Costa Rican "voseo" and political jargon.
* **Activities:** * Deploying **OpenAI Whisper** (large-v3) in local environments.
* **Diarization:** Implementing systems (like *Pyannote*) to identify *who* is speaking (e.g., Deputy A vs. Deputy B).
* Measuring Word Error Rate (WER) in noisy environments.



### **Track 3: Discourse Analysis (NLP)**

* **Objective:** Extract meaning from text.
* **Activities:** * **Named Entity Recognition (NER):** Automatically identifying mentioned laws, institutions, or politicians.
* **Sentiment & Toxicity:** Detecting aggressive language or polarization in debates.
* **Topic Modeling:** Clustering sessions by themes (Economy, Environment, Education).



---

## **System Architecture**

1. **Ingestion:** Python scripts capture live/recorded audio.
2. **Processing:** Audio is cleaned and sent to a Whisper-based worker.
3. **Analysis:** Transcribed text is processed by NLP models (BERT/RoBERTa for Spanish).
4. **Storage:** Transcripts and metadata are saved in a searchable database (ElasticSearch/PostgreSQL).
5. **Frontend:** A public dashboard for data visualization.

---

## **Getting Started**

### **Prerequisites**

* Python 3.9+
* `ffmpeg` installed on your system.
* A GPU is highly recommended for transcription, though the `base` model runs on CPU.

```bash
pip install openai-whisper pyannote.audio spacy pandas
python -m spacy download es_core_news_lg

```

### **Contribution Ideas for Students**

* **"The Scraper":** Write a script to fetch the latest "Control Político" video from YouTube.
* **"The Labeler":** Help annotate 100 sentences of legislative debate for "Hate Speech" to create a gold-standard validation set.
* **"The Visualizer":** Create a Streamlit dashboard that shows a "Word Cloud" of today's legislative session.

---

## **Repository Structure**

```bash
VozCiudadana/
├── ingestion/          # Scrapers for YouTube, Radio Streams, and Podcasts
├── transcription/      # Whisper implementation and Diarization scripts
├── nlp_analysis/       # Sentiment analysis, NER, and Topic Modeling
├── dashboard/          # Streamlit or React code for data visualization
├── data/               # Metadata and small samples (No large audio files!)
└── notebooks/          # Exploratory Data Analysis (EDA) for students

```

---

## **Transparency & Ethics**

* **Public Domain:** This project only processes audio that is already in the public domain or broadcasted openly.
* **Neutrality:** The lab does not take political stances. Our goal is to provide **unbiased data** so that citizens can form their own conclusions.
* **Privacy:** We do not monitor private conversations. All data sources are identified in the `sources.json` file.

---

## **Roadmap**

* [ ] **Q1:** Establish stable scraping of the Legislative Assembly YouTube channel.
* [ ] **Q2:** Reach >90% transcription accuracy for Tico accents using Whisper Fine-tuning.
* [ ] **Q3:** Launch the "Discourse Dashboard" with keyword alerts.
* [ ] **Q4:** Expand to regional community radio stations.

---

### **How to Collaborate**

Check the [Issues](https://www.google.com/search?q=https://github.com/YourLab/VozCiudadana/issues) page for "Good First Issues" or contact the Lab's Data Lead.

---

<!--### **Next Step for you:**

Would you like me to generate a **Python script that uses Whisper** to transcribe a short audio clip and then performs a simple **keyword/sentiment analysis** in Spanish? This could be the first "demo" for your students.-->
