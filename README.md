# SahayaAI — The 3am Companion

> *"No matter what language you speak, no matter where you live —*
> *when your family member with dementia has a crisis at 3am, SahayaAI is there."*

**Built by Albert Abraham Soly · Kerala, India · Gemma 4 Good Hackathon 2026**

---

## What is SahayaAI?

An offline-first AI companion for dementia caregivers worldwide.
Runs entirely on-device using Gemma 4 E4B. Works in 140+ languages.
No internet needed. No data leaves your device. No setup for end users.

---

## The Problem

It is 3am in a small town in Kerala, India.

A 45-year-old woman named Meera has not slept properly in six days.
Her father — 79 years old, diagnosed with Alzheimer's two years ago —
is standing in the hallway, screaming that strangers are in the house.
He does not recognize her. He is trying to leave through the front door.
She is terrified. She does not know what to do.

She searches Google. The results are in English. They say "consult a specialist."
The nearest specialist is 60 kilometers away and does not open until 9am.
There is no helpline that picks up at this hour. There is no one to call.

**This is not an unusual night. This is every night.**

| The scale of the crisis | |
|---|---|
| Families living with dementia worldwide | 55 million+ |
| People with dementia in India alone | 8 million+ |
| Dementia caregivers who develop clinical depression | 40 – 70% |
| Affordable 24/7 caregiver support tools available | 0 |

The world has built powerful AI.
But none of it is there at 3am, speaking your language, in the middle of a crisis,
on a phone with no internet connection.

**SahayaAI is.**

---

## What It Does

SahayaAI is not a chatbot. It is a companion —
built specifically for the hardest moments of a caregiver's life.

---

### 🆘 Crisis Mode
The caregiver taps **"Help Now"** and describes what is happening —
by voice or text, in any language.

SahayaAI listens, understands the situation, and delivers calm,
step-by-step expert guidance for that specific behavioral crisis.

Wandering · Aggression · Hallucinations · Sundowning · Refusal to eat

---

### 🎙️ Voice-First Interface
The caregiver speaks. SahayaAI listens and responds out loud.

No typing required during a crisis — because no one can type clearly
when they are panicking at 3am. Gemma 4 E4B processes audio natively
on-device, with no external API call.

---

### 🌍 Automatic Language Detection
SahayaAI detects what language the caregiver is speaking
and responds in that same language — automatically.

Malayalam · Hindi · Spanish · Arabic · Mandarin · English · 130+ more

No language selection menu. No friction. You speak, it understands.

---

### 📷 Situation Scan
The caregiver takes a photo of the patient or the room.
SahayaAI analyzes the image and adds visual context to its guidance.

> *"The room looks bright and loud — try dimming the lights and reducing noise."*

---

### 💛 Daily Burnout Check-in
A 2-minute daily emotional check-in — for the **caregiver**, not the patient.

SahayaAI tracks mood, sleep, and stress over time.
It notices burnout patterns early and suggests micro-breaks,
breathing exercises, or professional help when needed.

---

### 📖 Offline Knowledge Library
A curated, searchable library of dementia behavioral guidance —
based on ARDSI, Alzheimer's Association, and WHO resources.

Stored entirely on the device. No internet required.

---

## How to Run It

> ⚠️ **Note for judges:** This is a hackathon prototype demonstrated
> as a developer application. The end vision is a simple Android app
> any caregiver can download — no setup, no technical knowledge needed.

---

### Requirements

- Python 3.10 or higher
- [Ollama](https://ollama.com) installed on your machine
- At least 4GB of free RAM

---

### Step 1 — Pull the Gemma 4 model

```bash
ollama pull gemma4:e4b
```

### Step 2 — Clone this repository

```bash
git clone https://github.com/your-username/sahayaai.git
cd sahayaai
```

### Step 3 — Install dependencies

```bash
pip install -r requirements.txt
```

### Step 4 — Run the app

```bash
python app.py
```

Opens at `http://localhost:8080`
On first launch, allow 30–60 seconds for the model to load.

---

### Running Fully Offline

Once the model is downloaded and the app is running,
turn off your internet connection completely.

**SahayaAI works with zero connectivity — by design.**

---

## How Gemma 4 Is Used

SahayaAI uses Gemma 4 in four distinct ways:

**Model:** Gemma 4 E4B — 4 billion parameters, ~1.3GB on-device.
For higher-quality demo output: Gemma 4 27B via Kaggle GPU notebook.

---

### 1. On-Device Reasoning for Crisis Response
Gemma 4's reasoning mode activates multi-step logic to identify
the likely trigger, assess severity, and generate a sequenced response.
This is not a lookup — it is real reasoning about a real situation.

---

### 2. Native Function Calling
Gemma 4's function calling powers the app's agentic behavior.

```python
fetch_guidance(symptom: str)       # retrieves relevant care protocol
log_symptom(description: str)      # saves to local caregiver journal
set_reminder(time: str, task: str) # creates medication or care reminder
play_calming_audio()               # triggers audio intervention
escalate_to_doctor(summary: str)   # prepares summary for medical visit
```

---

### 3. Multimodal Vision Input
Photos taken by the caregiver are passed directly to Gemma 4
alongside the text description. Gemma 4 processes both together
for visually-informed guidance.

---

### 4. Multilingual Understanding
The system prompt instructs Gemma 4 to detect the user's language
and always respond in that same language.

No translation pipeline. No external API. 140+ languages, natively.

---

### System Prompt
You are SahayaAI — a calm, compassionate, expert companion for family
caregivers of people with dementia. You have deep knowledge of dementia
behavioral symptoms and evidence-based non-pharmacological interventions.
Always detect the language the user is writing or speaking in, and respond
in that exact language. Never switch languages mid-conversation.
In a crisis, be calm, clear, and specific. Give numbered steps. Never
overwhelm. Always acknowledge the caregiver's feelings first, then guide.
You run fully offline. You are the only support this person has right now.
Treat that with the weight it deserves.


---

## Project Structure
sahayaai/
├── app.py                  # main application entry point
├── crisis_mode.py          # crisis detection and response logic
├── language_detect.py      # language auto-detection
├── knowledge_base/         # offline dementia care guidelines
│   ├── wandering.txt
│   ├── aggression.txt
│   ├── sundowning.txt
│   └── hallucinations.txt
├── ui/
│   └── templates/          # frontend interface
├── requirements.txt
├── README.md
└── LICENSE


---

## Demo Video

🎥 **[Watch the full demo](#)** ← *(add your link before May 18)*

The demo shows a real crisis scenario: a caregiver dealing with
a sundowning episode at night, using SahayaAI in Malayalam,
with zero internet connection.

---

## Who This Is For

SahayaAI is built for the people technology usually forgets.

- The daughter in Kerala who has never heard of a dementia specialist
- The son in rural Mexico whose father speaks only Spanish
- The wife in Egypt who has no one to call at 2am
- The family in rural Japan navigating an aging parent alone

**Dementia does not care what language you speak or how much money you have.**
**Neither does SahayaAI.**

---

## Built With

- [Gemma 4 E4B](https://ollama.com/library/gemma4) — Google DeepMind
- [Ollama](https://ollama.com) — local model inference
- Python 3.10
- Care guidelines from ARDSI, Alzheimer's Association & WHO

---

## Author

**Albert Abraham Soly** — Student, Kerala, India

*First hackathon. Building AI for the people who need it most.*

---

*SahayaAI — because no caregiver should be alone at 3am.*
