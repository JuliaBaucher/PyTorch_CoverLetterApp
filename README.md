# CoverLetterAI

CoverLetterAI is a standalone local AI prototype that generates professional cover letters from a job description.

It uses:

- your fixed CV
- multiple previous cover letters as style examples
- a local instruction-tuned language model
- CPU-only inference
- Hugging Face Transformers with PyTorch backend
- FastAPI
- a simple web UI

Its stored at \\wsl$\Ubuntu\home\juliabaucher\CoverLetterAI
---

# 1. What this project is

CoverLetterAI is a local prompt-based AI assistant.

It generates one output type only:

- professional cover letters adapted to a job description

The system runs in one phase only:

## Runtime phase

You provide:

- job description
- language: English or French

The system uses internally:

- your CV from data/raw/cv.txt
- all cover letter examples from data/raw/cover_letters/
- a structured prompt template
- Qwen2.5-1.5B-Instruct running locally on CPU

Then it generates:

- a complete structured cover letter

Important:

At runtime, you do not need to paste your CV or old cover letters into the UI.

The system loads them automatically from local files.

---

# 2. High-level architecture

Runtime flow:

    data/raw/cv.txt
    data/raw/cover_letters/*.txt
            |
            v
    inference/generate_cover_letter.py
            |
            v
    Prompt construction
            |
            v
    Qwen2.5-1.5B-Instruct
    Hugging Face Transformers + PyTorch CPU
            |
            v
    FastAPI POST /generate
            |
            v
    Web UI
            |
            v
    Generated cover letter

Key principle:

    No training.
    No dataset building.
    No LoRA.
    No cloud API.
    No vector database.

The prompt is the personalization layer.

---

# 3. What is realistic on a CPU-only laptop

This is a strong local prototype.

It is realistic for:

- generating professional cover letter drafts
- adapting a letter to a job description
- using your real CV as factual grounding
- reusing your old cover letters as tone and style examples
- running locally without cloud APIs
- keeping your personal data on your machine

It is not realistic for:

- perfect factual accuracy
- guaranteed zero hallucination
- production-level quality control
- instant generation
- complex reasoning over very long documents
- replacing human review

Expected latency:

    5 to 20 seconds per generation

This depends on:

- CPU performance
- CV length
- number of cover letter examples
- prompt size
- output length

The first request is slower because the model is loaded into memory.

Important mental model:

    This system is a local writing assistant.

It is not:

    A perfect factual database.

Always review the generated letter before sending it.

---

# 4. Main technologies

## PyTorch

PyTorch is the deep learning framework used under the hood to run the model.

In this project:

- PyTorch runs on CPU only
- no CUDA is required
- no GPU is required

## Hugging Face Transformers

Transformers provides:

- the model loader
- the tokenizer
- the text generation pipeline

This project uses:

    Qwen/Qwen2.5-1.5B-Instruct

## Qwen2.5-1.5B-Instruct

Qwen2.5-1.5B-Instruct is an instruction-tuned language model.

Instruction-tuned means the model is already trained to follow user instructions.

That is why this project does not need fine-tuning.

## FastAPI

FastAPI is the local backend.

It exposes:

    POST /generate

The web UI sends the job description and language to this endpoint.

## Uvicorn

Uvicorn runs the FastAPI application locally.

## Jinja2

Jinja2 serves the HTML page used by the local web UI.

---

# 5. Full component breakdown

## Component 1 — Raw data

Files:

    data/raw/cv.txt
    data/raw/cover_letters/*.txt

Role:

These files are the source of truth and style reference.

The CV contains:

- your experience
- your skills
- your education
- your achievements
- your professional facts

The cover letters contain:

- your preferred tone
- your writing style
- examples of structure
- examples of phrasing

Unlike the old LoRA prototype, these files are used directly at runtime.

They are not converted into training data.

---

## Component 2 — Prompt builder

File:

    inference/generate_cover_letter.py

Role:

The prompt builder:

- loads data/raw/cv.txt
- loads all .txt files from data/raw/cover_letters/
- concatenates the cover letters into one examples block
- injects the CV and examples into a structured prompt
- enforces the requested language
- tells the model not to invent experience

This replaces:

- scripts/build_dataset.py
- training datasets
- LoRA adapters
- vector databases
- RAG frameworks

---

## Component 3 — Local model inference

File:

    inference/generate_cover_letter.py

Model:

    Qwen/Qwen2.5-1.5B-Instruct

Role:

The model receives the full prompt and generates the cover letter.

The model runs locally through:

- Transformers
- PyTorch
- CPU

---

## Component 4 — API backend

File:

    app/main.py

Endpoint:

    POST /generate

Request:

    {
      "job_description": "string",
      "language": "en"
    }

or:

    {
      "job_description": "string",
      "language": "fr"
    }

Response:

    {
      "generated_text": "string",
      "model_type": "qwen_local_cpu",
      "note": "Local instruction model, CPU-only"
    }

---

## Component 5 — Web UI

File:

    app/templates/index.html

Inputs:

- job description textarea
- language selector
- generate button

Output:

- generated cover letter

The UI is intentionally simple.

It is designed for local usage and quick testing.

---

# 6. Why CV and cover letters are separated from code

Your CV and cover letters are data.

The Python files are logic.

They should stay separate.

## CV

File:

    data/raw/cv.txt

Purpose:

- factual source of truth
- professional experience
- skills
- education
- achievements

You edit this file when your profile changes.

## Cover letters

Folder:

    data/raw/cover_letters/

Purpose:

- writing tone
- structure
- style examples

You can add more examples by creating more .txt files.

Example:

    cl1.txt
    cl2.txt
    cl3.txt
    cl4.txt

The system automatically loads all .txt files.

## Python logic

Files:

    inference/generate_cover_letter.py
    app/main.py

Purpose:

- load files
- build the prompt
- run the model
- serve the API
- display the web UI

You do not need to edit Python code every time your CV or cover letters change.

You only update the text files.

---

# 7. What happened to scripts/build_dataset.py?

In the old LoRA prototype, scripts/build_dataset.py was needed because the model was trained.

Old flow:

    CV + cover letter
        |
        v
    scripts/build_dataset.py
        |
        v
    JSONL training dataset
        |
        v
    LoRA training

In this project:

    scripts/build_dataset.py is not needed.

Reason:

- no training
- no fine-tuning
- no dataset creation
- no adapter
- CV and examples are injected directly into the prompt

This is simpler and more reliable for a cover letter prototype.

---

# 8. What training data format means, and why it is not used here

In a training-based system, the dataset is often saved as JSONL.

JSONL means JSON Lines.

Each line is one training example.

Example:

    {
      "instruction": "Generate a cover letter for this job description.",
      "input": "Job description + CV",
      "output": "Expected cover letter"
    }

The model learns:

    When I see this type of instruction, I should generate this type of answer.

This project does not use this format because the model is not trained.

Instead, it builds one large prompt at runtime:

    Instructions
    + CV
    + previous cover letters
    + job description
    + requested language

Then the model generates the answer directly.

---

# 9. What would happen during training, conceptually

Training is not used in this project.

But conceptually, training would involve:

1. collecting examples
2. converting them to JSONL
3. tokenizing the text
4. loading a base model
5. updating model weights or adapter weights
6. saving the trained model or adapter
7. loading it again at runtime

This project avoids that because:

- small personal datasets are unstable
- CPU training is slow
- LoRA adds complexity
- Qwen2.5-Instruct already follows instructions well
- prompt injection is enough for this prototype

---

# 10. Prompt engineering vs fine-tuning vs RAG

## Prompt engineering

Used in this project.

Data is inserted into the prompt at runtime.

Advantages:

- simple
- no training
- easy to update CV
- easy to add cover letters
- better factual control than small LoRA training
- fully local

Disadvantages:

- prompt can become long
- generation speed depends on prompt size
- no perfect guarantee against hallucination

## Fine-tuning

Not used.

Data is learned into model weights or adapter weights.

Advantages:

- can personalize model behavior
- runtime prompt can be shorter

Disadvantages:

- requires dataset
- requires training
- harder to update facts
- may hallucinate
- CPU training is slow

## RAG

Not used.

RAG means Retrieval-Augmented Generation.

Data is stored externally and retrieved when needed.

Advantages:

- strong factual grounding
- easy to update documents
- transparent sources

Disadvantages:

- more complex
- requires retrieval logic
- often requires embeddings or vector search

## Comparison

| Aspect | Prompt injection | Fine-tuning | RAG |
|---|---|---|---|
| Used here | Yes | No | No |
| Training required | No | Yes | No |
| Easy to update CV | Yes | No | Yes |
| Complexity | Low | Medium | High |
| Factual control | Medium | Low | High |
| CPU-friendly | Yes | Partly | Yes |
| Best for this prototype | Yes | No | No |

---

# 11. Model

Recommended model:

    Qwen/Qwen2.5-1.5B-Instruct

Why:

- instruction-tuned
- better writing quality than tiny GPT-2
- works on CPU with 32 GB RAM
- suitable for prompt-based generation
- good enough for a local prototype

The model is downloaded once during first use.

It is cached locally in:

    model/

---

# 12. Folder structure

Project folder:

    ~/CoverLetterAI/

Folder structure:

    ~/CoverLetterAI/
    ├── data/
    │   └── raw/
    │       ├── cv.txt
    │       └── cover_letters/
    │           ├── cl1.txt
    │           ├── cl2.txt
    │           └── ...
    ├── inference/
    │   └── generate_cover_letter.py
    ├── app/
    │   ├── main.py
    │   └── templates/
    │       └── index.html
    ├── model/
    ├── requirements.txt
    └── README.md

---

# 13. Installation

Create project folder:

    mkdir -p ~/CoverLetterAI
    cd ~/CoverLetterAI

Create virtual environment:

    python3 -m venv .venv
    source .venv/bin/activate

Upgrade pip:

    pip install --upgrade pip

Install dependencies:

    pip install torch --index-url https://download.pytorch.org/whl/cpu
    pip install transformers accelerate fastapi uvicorn jinja2

Optional requirements file:

    pip freeze > requirements.txt

Verify installation:

    python - <<'EOF'
    import torch
    import transformers
    import fastapi

    print("Torch version:", torch.__version__)
    print("CUDA available:", torch.cuda.is_available())
    print("Transformers version:", transformers.__version__)
    print("FastAPI OK")
    EOF

Expected:

    CUDA available: False

---

# 14. Data setup

Create the CV file:

    mkdir -p data/raw/cover_letters

    cat > data/raw/cv.txt <<'EOF'
    PASTE YOUR CV HERE
    EOF

Create 8 cover letter example files:

    cat > data/raw/cover_letters/cl1.txt <<'EOF'
    PASTE COVER LETTER EXAMPLE 1 HERE
    EOF

    cat > data/raw/cover_letters/cl2.txt <<'EOF'
    PASTE COVER LETTER EXAMPLE 2 HERE
    EOF

    cat > data/raw/cover_letters/cl3.txt <<'EOF'
    PASTE COVER LETTER EXAMPLE 3 HERE
    EOF

    cat > data/raw/cover_letters/cl4.txt <<'EOF'
    PASTE COVER LETTER EXAMPLE 4 HERE
    EOF

    cat > data/raw/cover_letters/cl5.txt <<'EOF'
    PASTE COVER LETTER EXAMPLE 5 HERE
    EOF

    cat > data/raw/cover_letters/cl6.txt <<'EOF'
    PASTE COVER LETTER EXAMPLE 6 HERE
    EOF

    cat > data/raw/cover_letters/cl7.txt <<'EOF'
    PASTE COVER LETTER EXAMPLE 7 HERE
    EOF

    cat > data/raw/cover_letters/cl8.txt <<'EOF'
    PASTE COVER LETTER EXAMPLE 8 HERE
    EOF

The system loads all .txt files from:

    data/raw/cover_letters/

---

# 15. Main commands

## Run from terminal

    cd ~/CoverLetterAI
    source .venv/bin/activate
    python inference/generate_cover_letter.py

## Start web app

    cd ~/CoverLetterAI
    source .venv/bin/activate
    uvicorn app.main:app --host 127.0.0.1 --port 8080

Open:

    http://127.0.0.1:8080

---

# 16. Runtime API

Endpoint:

    POST /generate

Request format:

    {
      "job_description": "string",
      "language": "en | fr"
    }

Response format:

    {
      "generated_text": "string",
      "model_type": "qwen_local_cpu",
      "note": "Local instruction model, CPU-only"
    }

---

# 17. Web UI

The web UI is served by FastAPI.

File:

    app/templates/index.html

Inputs:

- job description
- language selector:
    - English
    - French

Button:

- Generate cover letter

Output:

- generated cover letter

The UI sends a request to:

    POST /generate

Then displays the response.

---

# 18. Changing CV or cover letters

If you edit:

    data/raw/cv.txt

or add/edit files in:

    data/raw/cover_letters/

You do not need to rebuild a dataset.

You do not need to retrain.

You only restart the app if it is already running:

    CTRL+C

Then:

    source .venv/bin/activate
    uvicorn app.main:app --host 127.0.0.1 --port 8080

Why?

Because the system reads the CV and cover letters at runtime.

---

# 19. Can you use more than one CV or cover letter?

The current design uses:

- one CV file
- multiple cover letter files

Recommended:

    data/raw/cv.txt
    data/raw/cover_letters/cl1.txt
    data/raw/cover_letters/cl2.txt
    data/raw/cover_letters/cl3.txt

You can add more cover letters.

Benefits:

- better tone matching
- more examples of structure
- better adaptation to different job types

Be careful:

Too many long examples can slow down generation.

A good starting point is:

    3 to 8 cover letters

---

# 20. Security, maintainability, and performance

## Security

This project runs locally.

Advantages:

- no cloud API
- no external generation service
- CV stays on your machine
- cover letters stay on your machine

Important:

The model itself is downloaded from Hugging Face during first use.

After that, inference runs locally.

## Maintainability

This design is easy to maintain.

To update your profile:

    edit data/raw/cv.txt

To update your writing style:

    edit or add files in data/raw/cover_letters/

No retraining is required.

## Performance

CPU inference is slower than GPU inference.

Expected behavior:

- first request is slower
- later requests are faster
- longer prompts are slower
- longer output is slower

To improve speed:

- shorten CV
- reduce number of cover letters
- reduce max_new_tokens

---

# 21. Troubleshooting

## Problem: ModuleNotFoundError

Cause:

The virtual environment is not activated or dependencies are missing.

Fix:

    cd ~/CoverLetterAI
    source .venv/bin/activate
    pip install torch --index-url https://download.pytorch.org/whl/cpu
    pip install transformers accelerate fastapi uvicorn jinja2

---

## Problem: CUDA appears enabled

This project is CPU-only.

The code explicitly sends the model to CPU.

Verify:

    python - <<'EOF'
    import torch
    print(torch.cuda.is_available())
    EOF

Expected:

    False

If it prints True, the project can still run because inference is forced to CPU.

---

## Problem: Model download is slow

Cause:

The model is downloaded on first launch.

Fix:

Wait for the first download to finish.

The model is cached locally in:

    model/

Next runs should be faster.

---

## Problem: CV file missing

Error may mention:

    data/raw/cv.txt

Fix:

    mkdir -p data/raw/cover_letters

    cat > data/raw/cv.txt <<'EOF'
    PASTE YOUR CV HERE
    EOF

---

## Problem: Cover letter examples missing

Error may mention:

    data/raw/cover_letters/

or:

    No .txt cover letter examples found

Fix:

    mkdir -p data/raw/cover_letters

    cat > data/raw/cover_letters/cl1.txt <<'EOF'
    PASTE COVER LETTER EXAMPLE HERE
    EOF

---

## Problem: Generation is slow

This is normal on CPU.

Possible fixes:

- reduce number of cover letters
- shorten long examples
- shorten CV
- reduce max_new_tokens
- close other heavy applications

In:

    inference/generate_cover_letter.py

Reduce:

    max_new_tokens=700

For example:

    max_new_tokens=500

---

## Problem: Output is too long

Edit:

    inference/generate_cover_letter.py

Change:

    max_new_tokens=700

To:

    max_new_tokens=500

or:

    max_new_tokens=400

---

## Problem: Output is too short

Edit:

    inference/generate_cover_letter.py

Increase:

    max_new_tokens=700

For example:

    max_new_tokens=900

---

## Problem: Output repeats itself

Possible fixes:

In:

    inference/generate_cover_letter.py

Increase:

    repetition_penalty=1.08

For example:

    repetition_penalty=1.15

Or reduce:

    max_new_tokens=700

---

## Problem: Output is not in the right language

The app only supports:

    en
    fr

The prompt explicitly asks the model to write fully in the selected language.

If language errors continue:

- shorten the examples
- use French examples for French output
- use English examples for English output
- remove mixed-language examples

---

## Problem: French output is weak

Possible fixes:

- add French cover letter examples
- ensure the CV contains French role descriptions if generating in French
- keep the job description in French
- reduce mixed English/French examples

---

## Problem: Hallucinated experience

The prompt tells the model not to invent experience, but no local LLM can guarantee perfect factual accuracy.

Possible fixes:

- make CV more structured
- use clear dates and roles
- remove confusing examples
- remove old roles you do not want emphasized
- add a clear "Do not claim" section in the CV
- manually review before sending

Recommended CV structure:

    Professional summary
    Experience
    Key achievements
    Skills
    Education
    Languages
    Projects

---

## Problem: UI returns Internal Server Error

Check the terminal running Uvicorn.

Common causes:

- CV file missing
- cover letter folder missing
- no .txt examples found
- model still downloading
- Python environment not activated
- dependency missing

Fix:

    cd ~/CoverLetterAI
    source .venv/bin/activate
    uvicorn app.main:app --host 127.0.0.1 --port 8080

---

## Problem: Address already in use

Cause:

Port 8080 is already used.

Fix option 1:

    uvicorn app.main:app --host 127.0.0.1 --port 8081

Then open:

    http://127.0.0.1:8081

Fix option 2:

Find and stop the process using port 8080.

---

# 22. Limitations

This prototype has important limitations.

- no production-grade evaluation
- no guaranteed factual accuracy
- no automatic claim verification
- no document export yet
- no DOCX or PDF export yet
- no advanced UI editing
- long prompts can be slow
- model may still hallucinate
- model may mix languages
- output should always be reviewed manually

This is normal for a local CPU-only prototype.

---

# 23. What this prototype is good for

This prototype is good for:

- generating first drafts
- testing local AI on CPU
- building a practical local AI assistant
- avoiding cloud APIs
- using a stronger instruction model instead of tiny GPT-2
- producing better cover letters without training
- keeping architecture simple

It is not good for:

- automatic final application submission
- guaranteed perfect facts
- production deployment
- enterprise-grade compliance
- replacing human review

---

# 24. Recommended next improvements

Best improvements while keeping the same local CPU-only spirit:

1. Add a validation pass

Check whether each claim in the generated cover letter exists in the CV.

2. Add DOCX export

Allow downloading the generated cover letter as a Word document.

3. Add PDF export

Useful for final applications.

4. Add short / medium / detailed modes

Let the user control output length.

5. Add tone selector

Examples:

- formal
- warm
- executive
- concise
- technical

6. Add company name extraction

Detect company name from the job description.

7. Add role title extraction

Detect target role from the job description.

8. Add editable output area

Let the user edit directly in the browser.

9. Add example manager

Let the user select which cover letters to use as style examples.

10. Add CV quality checker

Warn when the CV is too long, unclear, or missing sections.

---

# 25. Quick start summary

From project folder:

    cd ~/CoverLetterAI
    source .venv/bin/activate

Start web app:

    uvicorn app.main:app --host 127.0.0.1 --port 8080

Open:

    http://127.0.0.1:8080

Use the UI:

1. Paste job description
2. Select English or French
3. Click Generate cover letter
4. Review and edit the generated text

---

# 26. Final reminder

This system is a local CPU-only cover letter prototype.

It shows how to build a practical AI assistant with:

- PyTorch
- Hugging Face Transformers
- instruction-tuned local model
- prompt engineering
- FastAPI
- simple web UI

It intentionally avoids:

- LoRA
- training
- dataset building
- RAG
- vector databases
- cloud APIs

The most important improvement lever is the quality of your CV and examples.

Better CV structure and better cover letter examples will improve results more than changing the UI.
