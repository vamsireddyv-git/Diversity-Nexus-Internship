# Week 9 Day 1 — GenAI Concept Worksheet
**21 Dec 2026 · Generative AI, LLMs, tokens, context window, model families**
*AI & ML Internship — Vennapusa Vamsi*

## This week at a glance
- **Mon 21 Dec:** GenAI, LLMs, tokens, context window → *this worksheet*
- **Tue 22 Dec:** Transformers & attention → concept diagram
- **Wed 23 Dec:** Prompt structure → rewrite 15 weak prompts
- **Thu 24 Dec:** Few-shot, structured output, validation → JSON prompt set
- **Fri 25 Dec:** AI-assisted coding/research, responsible use → productivity report

---

## 1. Generative AI — in my words
Traditional ML mostly **predicts a label or a number** from data (spam / not spam, house price). Generative AI **creates new content** — text, code, images, audio — that looks like it came from the data it learned from. It doesn't just classify; it produces.

## 2. LLM — in my words
A Large Language Model is a GenAI model trained on huge amounts of text to predict the next token, again and again. That one simple job, done at very large scale, is why it can write, summarise, translate and code. It is not looking up answers from a database — it is generating the most likely continuation.

## 3. Tokens
A token is the small piece of text the model actually reads — roughly ¾ of an English word on average. "Unbelievable" might split into `un + believ + able`. Why it matters: cost, speed and limits are all counted in tokens, not words. Code and Telugu text usually use more tokens per word than plain English.

**Quick check:** 1,000 tokens ≈ 750 English words.

## 4. Context window
The context window is how many tokens the model can "see" at one time — my prompt + the conversation so far + its own reply. Anything outside that window is forgotten, even in the same chat. Bigger window ≠ smarter; it just means more can be kept in view. Putting the important instruction near the end, and summarising long chats, helps.

## 5. Model families (high level)
- **GPT family (OpenAI)** — general text/code, strong reasoning models.
- **Claude family (Anthropic)** — long documents, coding, careful writing.
- **Gemini family (Google)** — multimodal (text + image + audio), large context.
- **Llama family (Meta)** — open-weight, can run/self-host, good for learning and privacy.
- **Mistral / Qwen / DeepSeek** — open or efficient models, popular for local and cost-sensitive use.

Choosing rule: closed models for best quality with no setup; open models when I need control, privacy, or offline use.

## 6. Common errors — and the fix
1. **Hallucination:** model states a false fact confidently. → Verify facts, ask for sources, never trust numbers/dates blindly.
2. **Treating it like a calculator/database:** → Use tools/code for exact calculation and live data.
3. **Vague prompt, vague answer:** → Give role, context, task, constraints, output format (that's Day 3).
4. **Context overflow:** long chat, model "forgets" the start. → Summarise and restart with the summary.
5. **Copy-pasting private data:** API keys, passwords, personal data into a public chatbot. → Never. Redact first.

---

## Hands-on: 10 tasks — Traditional ML vs GenAI

| # | Task | Better fit | Why |
|---|------|-----------|-----|
| 1 | Predict house price from area, rooms, location | **Traditional ML** | Fixed numeric output, structured data, needs accuracy not creativity |
| 2 | Classify email as spam / not spam | **Traditional ML** | Fixed labels, fast, cheap, measurable accuracy |
| 3 | Write a leave email from bullet points | **GenAI** | Open-ended new text, tone matters |
| 4 | Predict if a student will pass (marks, attendance) | **Traditional ML** | Structured features, yes/no prediction |
| 5 | Summarise a 20-page PDF into 10 lines | **GenAI** | Language understanding + generation |
| 6 | Detect fraud in card transactions in real time | **Traditional ML** | Milliseconds, fixed scoring, auditable |
| 7 | Generate code for a login form from a description | **GenAI** | Creates new code from intent (then I must test it) |
| 8 | Forecast tomorrow's temperature | **Traditional ML** | Numeric time-series prediction |
| 9 | Chatbot answering college FAQs in Telugu + English | **GenAI** | Free-form language, both languages, varied questions |
| 10 | Recommend movies from watch history | **Traditional ML** (mainly) | Ranking from structured behaviour data; GenAI can only explain *why* |

**My one-line rule:** If the output is a fixed label/number and accuracy must be measured → traditional ML. If the output is new language/content and there's no single correct answer → GenAI. Many real products use both: ML decides, GenAI explains.
