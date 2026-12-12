<div align="center">
 
# 🤖 OpenAI Responses API Notebooks
 
### Learn the OpenAI Python SDK step by step: your first call, instructions, multi-turn memory and live streaming, in four short Jupyter notebooks.
 
![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-Responses%20API-412991?logo=openai&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner-2E8B57)
 
</div>
 
---
 
## 📑 Table of Contents
 
- [✨ What You'll Learn](#-what-youll-learn)
- [📂 Project Structure](#-project-structure)
- [📓 The Notebooks](#-the-notebooks)
- [🚀 Getting Started (Step by Step)](#-getting-started-step-by-step)
- [🔑 Keeping Your API Key Safe](#-keeping-your-api-key-safe)
- [🧠 Key Concepts](#-key-concepts)
- [🧯 Troubleshooting](#-troubleshooting)
- [⚠️ Notes and Limitations](#️-notes-and-limitations)
- [🗺️ Ideas for Next Steps](#️-ideas-for-next-steps)
- [📄 License](#-license)
 
---
 
## ✨ What You'll Learn
 
| | Skill | Notebook |
|---|---|---|
| 🔐 | Check that your API key is set up | `KEYCHECK.ipynb` |
| 👋 | Create a client and make your first request | `OPENAI_LLM_1.ipynb` |
| 🎭 | Give the model a role with `instructions` | `OPENAI_LLM_2.ipynb` |
| 💬 | Hold a multi-turn conversation with `previous_response_id` | `OPENAI_LLM_3.ipynb` |
| ⚡ | Stream a reply word by word | `OPENAI_LLM_4.ipynb` |
 
---
 
## 📂 Project Structure
 
```text
openai-responses-notebooks/
├── KEYCHECK.ipynb        # 🔐 Check that your API key is available
├── OPENAI_LLM_1.ipynb    # 👋 First request
├── OPENAI_LLM_2.ipynb    # 🎭 Instructions (role / persona)
├── OPENAI_LLM_3.ipynb    # 💬 Multi-turn conversation
├── OPENAI_LLM_4.ipynb    # ⚡ Streaming
├── requirements.txt      # 📋 Dependencies
├── .gitignore            # 🚫 Keeps keys and private files out of GitHub
└── README.md
```
 
The notebooks already contain their saved outputs, so you can read the results on GitHub without running anything.
 
---
 
## 📓 The Notebooks
 
### 🔐 `KEYCHECK.ipynb`: Is my key available?
 
Reads the `OPENAI_API_KEY` environment variable to confirm it exists. See [Keeping Your API Key Safe](#-keeping-your-api-key-safe) before running it, because the original version prints the key.
 
---
 
### 👋 `OPENAI_LLM_1.ipynb`: Your first request
 
```python
from openai import OpenAI
client = OpenAI()
 
response = client.responses.create(
    model="gpt-6-astra",
    input="Who are you?"
)
print(response.output_text)
```
 
| Cell | What it shows |
|---|---|
| 1 | `client = OpenAI` (without brackets) prints the **class**, not a working client. It's a handy reminder that you need `OpenAI()` with brackets. |
| 2 | Creates a real client, sends one question, and prints the reply with `response.output_text`. |
 
---
 
### 🎭 `OPENAI_LLM_2.ipynb`: Give the model a role
 
```python
response = client.responses.create(
    model="gpt-6.1-sol",
    instructions="you are a experienced java developer",
    input="tell me 3 java project ideas"
)
```
 
`instructions` sets the model's role and behaviour, while `input` is the actual question. The result is three Java project ideas at beginner, intermediate and advanced level.
 
---
 
### 💬 `OPENAI_LLM_3.ipynb`: Multi-turn conversation
 
```python
first = client.responses.create(
    model="gpt-6.1-sol",
    input="Tomorrow i have a interview for python developer role"
)
 
second = client.responses.create(
    model="gpt-6.1-sol",
    previous_response_id=first.id,
    input="Suggest some important topics"
)
```
 
The second question says only "Suggest some important topics", yet the model knows it's about a Python interview. Passing `previous_response_id` links the two requests, so you don't have to resend the whole conversation.
 
---
 
### ⚡ `OPENAI_LLM_4.ipynb`: Streaming
 
```python
response = client.responses.create(
    model="gpt-6.1-sol",
    input="explain MCP servers step by step",
    stream=True
)
 
for event in response:
    if event.type == "response.output_text.delta":
        print(event.delta, end="", flush=True)
```
 
With `stream=True` the reply arrives in small pieces (events). The loop prints each text piece as soon as it arrives, so long answers appear live instead of after a long wait.
 
---
 
## 🚀 Getting Started (Step by Step)
 
### ✅ Prerequisites
 
- **Python 3.10 or newer** (the notebooks were run on Python 3.13)
- **pip**
- An **OpenAI API key** from [platform.openai.com](https://platform.openai.com/api-keys). API use may require billing to be set up on your account.
 
---
 
### Step 1 · Get the project
 
```bash
git clone <your-repository-url>
cd openai-responses-notebooks
```
 
Or download the ZIP and extract it.
 
---
 
### Step 2 · Create a virtual environment
 
**Windows (PowerShell)**
 
```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```
 
**macOS / Linux**
 
```bash
python3 -m venv .venv
source .venv/bin/activate
```
 
✅ You should see `(.venv)` at the start of your prompt.
 
---
 
### Step 3 · Install dependencies
 
```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
pip install jupyter
```
 
> `requirements.txt` contains the `openai` package. You also need Jupyter (or the VS Code Jupyter extension) to open and run the notebooks.
 
---
 
### Step 4 · Set your API key 🔑
 
The `OpenAI()` client reads the key from the **`OPENAI_API_KEY` environment variable** automatically, so it never needs to appear in your code.
 
**Windows (PowerShell), current terminal only**
 
```powershell
$env:OPENAI_API_KEY = "your_api_key_here"
```
 
**Windows, permanent** (then **restart your terminal and your notebook app**)
 
```powershell
setx OPENAI_API_KEY "your_api_key_here"
```
 
**macOS / Linux**
 
```bash
export OPENAI_API_KEY="your_api_key_here"
```
 
---
 
### Step 5 · Open the notebooks 📓
 
```bash
jupyter notebook
```
 
Open the notebooks in this order and run each cell with **Shift + Enter**:
 
1. `KEYCHECK.ipynb`
2. `OPENAI_LLM_1.ipynb`
3. `OPENAI_LLM_2.ipynb`
4. `OPENAI_LLM_3.ipynb`
5. `OPENAI_LLM_4.ipynb`
 
> If a notebook asks for a kernel, choose the Python environment where you installed the requirements.
 
---
 
## 🔑 Keeping Your API Key Safe
 
Your API key is like a password: anyone who has it can use your account and run up charges.
 
- ❌ **Don't print the key.** The original `KEYCHECK.ipynb` runs `print(key)`. If you run that and save the notebook, the key is stored in the notebook's output, and uploading it to GitHub leaks it.
- ✅ **Use this safe check instead:**
 
  ```python
  import os
 
  if os.getenv("OPENAI_API_KEY"):
      print("OPENAI_API_KEY is set")
  else:
      print("OPENAI_API_KEY is missing")
  ```
 
- ❌ Never write the key directly in a notebook or a `.py` file.
- ✅ Add a `.gitignore` containing:
 
  ```text
  .venv/
  __pycache__/
  .ipynb_checkpoints/
  .env
  ```
 
- 🔄 If a key was ever shown or uploaded, **delete it and create a new one** in your OpenAI account.
 
---
 
## 🧠 Key Concepts
 
| Concept | Meaning |
|---|---|
| **Client** | `OpenAI()`, the object you use to talk to the API. |
| **Model** | The AI model that answers, set with `model="..."`. |
| **`input`** | Your question or message. |
| **`instructions`** | Standing guidance for the model, such as a role or style. |
| **`response.output_text`** | The reply as plain text. |
| **`previous_response_id`** | Connects a new request to an earlier one for multi-turn chat. |
| **Streaming** | Receive the reply in pieces as it is generated (`stream=True`). |
 
---
 
## 🧯 Troubleshooting
 
| Problem | Fix |
|---|---|
| `OpenAIError: The api_key client option must be set` | Set `OPENAI_API_KEY` (Step 4), then **restart Jupyter** so it sees the new variable. |
| `KeyError: 'OPENAI_API_KEY'` in KEYCHECK | The variable isn't set in the environment that started Jupyter. Restart the terminal and Jupyter after `setx`. |
| `ModuleNotFoundError: No module named 'openai'` | Activate your virtual environment, run `pip install -r requirements.txt`, and choose that environment as the notebook kernel. |
| `401 Incorrect API key` | Copy a fresh key and check for extra spaces or quotes. |
| `model_not_found` or "model does not exist" | The model name in the notebook isn't available to your account. Replace it with a model you can use (see your OpenAI dashboard). |
| `429` rate limit or quota error | Wait a moment, or check your usage and billing settings. |
| Notebook output looks different from the saved output | Replies from AI models vary each run, so that's normal. |
 
---
 
## ⚠️ Notes and Limitations
 
- 🤖 The notebooks use the model names `gpt-6-astra` and `gpt-6.1-sol`. Model names change over time, so use whichever model your account offers.
- 💸 Every request uses your API credit. These examples are small, but keep an eye on usage.
- 💬 `previous_response_id` relies on OpenAI storing the earlier response, so it may not suit privacy-sensitive data.
- 🎓 These are learning notebooks, not a production application. They don't include error handling or retries.
 
---
 
## 🗺️ Ideas for Next Steps
 
- [ ] Build a small chatbot with Streamlit using the same Responses API calls
- [ ] Add **tool calling** so the model can run your own Python functions
- [ ] Return structured **JSON** output
- [ ] Send **images** along with text
- [ ] Add **error handling** and automatic retries
- [ ] Track token usage and cost per request
 
---
 
## 📄 License
 
No license is currently specified. Add a `LICENSE` file (for example MIT) before sharing or redistributing the project.
 
---
 
<div align="center">
 
**Built for learning 🎓 · Powered by the OpenAI Python SDK 🐍 · Start small, stream big ⚡**
 
⭐ If this project helped you, consider giving it a star!
 
</div>
 
