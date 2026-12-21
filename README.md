# MathSpark (ماث سبارك) — Playful Level-by-Level AI Math Adventure for Kids

🌐 **Live App**: https://daoudz.github.io/MathSpark/

**MathSpark** is a colorful, tactile, single-file bilingual (**English & Arabic RTL**) web application that helps children (ages 5–12) learn calculations and mathematical thinking **level by level**. Kids progress through **6 themed worlds and 18 structured levels** using interactive visual manipulatives alongside **Pip the Owl (بيب)**, a friendly AI math coach that runs on **local micro models**, **in-browser WebGPU/Chrome AI**, **online cloud AI models**, or a **built-in zero-setup offline tutor**.

---

## Key Highlights

- **Bilingual English & Arabic (`🌐 عربي / EN`)**: Instant 1-click language switch with full **Right-to-Left (RTL)** layout, LTR-isolated equations & number lines, Arabic-Indic digit (`٠-٩`) keyboard input support, Arabic speech read-aloud (`ar-SA`), and native Arabic hints, stories, and AI system prompts.
- **Zero-Dependency, Single-File Web App**: Pure HTML, Vanilla CSS, and JavaScript — works offline straight from `index.html` or hosted on GitHub Pages / any static host.
- **6 Worlds · 18 Progressive Levels**: Covers counting, making tens, place value, subtraction, number lines, multiplication arrays, equal-sharing division, remainders, fractions, number patterns, order of operations (PEMDAS Jr.), word stories, and adaptive review.
- **Hands-On Visual Manipulatives**: Every level renders tailored interactive visuals (tap-to-count icons, ten-frames, animated SVG number lines, tens rods & ones cubes, colorful dot arrays, fair-sharing baskets, and SVG fraction pizzas).
- **Flexible AI Tutor ("Pip the Owl" / "بيب")**:
  - Works out of the box with a **Built-in Offline Pedagogical Engine** (in both English and Arabic).
  - Connects to **local micro models** (Ollama, LM Studio, llama.cpp, Chrome Built-in Gemini Nano, or in-browser WebGPU via WebLLM).
  - Connects to **online cloud models** (Google Gemini, OpenAI, Anthropic Claude, OpenRouter, Groq, or any OpenAI-compatible endpoint).
  - Automatically falls back to the offline tutor if a local/online endpoint is unreachable so a child's learning session is never interrupted.
- **Adaptive Weakness Tracking & Parent Corner**: Tracks accuracy across every math branch, highlights skills that need extra practice, awards 9 motivational badges, and includes a 1-click **Unlock All 18** toggle for parents and teachers.
- **Privacy-First**: All progress and optional API keys stay strictly inside the browser's `localStorage` — there is no backend server, no tracking, and no accounts required.

---

## Curriculum: 6 Worlds & 18 Levels

| World | Level | Title | Skills & Concepts | Example | Interactive Visual |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **1 · Addition Meadow** 🌱 | 1 | Counting Friends | Addition within 10 | `3 + 4 = ?` | Tap-to-count icons |
| | 2 | Making Tens | Bridge-to-10 addition up to 20 | `8 + 5 = ?` | Dual Ten-Frames |
| | 3 | Two-Digit Hoppers | Two-digit addition with tens & ones | `24 + 15 = ?` | Place-value rods & cubes |
| **2 · Subtraction Island** 🏝️ | 4 | Take-Away Garden | Subtraction within 10 | `9 − 4 = ?` | Interactive cross-out icons |
| | 5 | Number Line Hopper | Counting back up to 20 | `15 − 6 = ?` | Animated SVG Number Line |
| | 6 | Island Subtractors | Two-digit subtraction | `43 − 18 = ?` | Place-value rods & cubes |
| **3 · Multiplication Mountain** ⛰️ | 7 | Skip-Count Steps | Friendly ×2, ×5, ×10 facts | `4 × 5 = ?` | Colorful Dot Array |
| | 8 | Array Builders | Rows & columns for ×3, ×4, ×6 | `3 × 6 = ?` | Colorful Dot Array |
| | 9 | Mountain Masters | Distributive split tricks for ×7, ×8, ×9, ×12 | `7 × 8 = ?` | Distributive Split Card |
| **4 · Division Lagoon** 🐬 | 10 | Fair Sharing | Equal-group division | `12 ÷ 3 = ?` | Equal-Sharing Baskets |
| | 11 | Fact Family Swimmers | Connecting multiplication & division | `36 ÷ 6 = ?` | Fact Family Clue Card |
| | 12 | Remainder Reef | Division with remainders (`Q R r`) | `17 ÷ 5 = 3 R 2` | Baskets + Leftover Tray |
| **5 · Fraction & Pattern Castle** 🏰 | 13 | Pizza Slices | Adding like-denominator fractions | `2/6 + 3/6 = ?` | Color-coded SVG Pizza |
| | 14 | Mystery Boxes | Missing addends & number sequences | `? + 7 = 15` | Pattern & Mystery Tiles |
| | 15 | Order of Operations | Parentheses & PEMDAS Jr. | `(3 + 2) × 4 = ?` | Step-Highlight Badges |
| **6 · Brainy Boss Galaxy** 🚀 | 16 | Mixed Calculation Spark | Switching fluently across `+`, `−`, `×`, `÷` | Mixed | Adaptive visual per problem |
| | 17 | Story Problem Quests | Real-world kid stories (cupcakes, rockets, dinos) | Word stories | Story + Visual helper |
| | 18 | Grand Math Champion | Adaptive boss finale targeting weaker branches | Adaptive | Adaptive visual per problem |

---

## Child-Friendly Features

- **Two Input Modes**: Switch seamlessly between **Bubbles** (4 large multiple-choice cards for younger learners) and **Keypad** (tactile on-screen number pad + keyboard support, including Quotient/Remainder and Numerator/Denominator inputs).
- **Audio & Accessibility**:
  - Synthesized Web Audio API chimes for taps, correct answers, gentle retries, and level completion (mute toggle in the top bar).
  - **Read-Aloud Voice** (`🗣️`) powered by the browser's Web Speech API (`speechSynthesis`) so early readers can hear problems and Pip's hints spoken aloud.
  - **Day & Starlight Night Mode** (`🌙` / `☀️`) for comfortable low-light practice.
- **Encouraging Feedback Loop**: Wrong answers trigger a gentle shake, never shame the child, and prompt Pip to offer a bite-sized clue immediately so they can try again and succeed.
- **One-Click Free Explore**: Parents or teachers can toggle **🔓 Unlock All 18** on the Worlds Map (or in the Progress tab) to let a child jump straight to any grade-appropriate topic.

---

## Quick Start

### Option 1: Open Directly in Your Browser
1. Clone or download this repository:
   ```bash
   git clone https://github.com/daoudz/MathSpark.git
   cd MathSpark
   ```
2. Double-click `index.html` to open it in Chrome, Edge, Safari, or Firefox.

### Option 2: Run a Local Static Server
Serving over `http://localhost` is recommended when using **WebGPU micro models (WebLLM)** or **Chrome Built-in AI**:

```bash
# Using Python 3
python3 -m http.server 8000
```
Then open `http://localhost:8000` in your browser.

### Option 3: Host on GitHub Pages
1. Go to your repository **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then click **Save**.
3. Your live MathSpark URL will be published at `https://<your-username>.github.io/MathSpark/`.

---

## Connecting Pip the AI Math Coach

Click the **Offline Tutor** / **⚙️ Model** button in the top bar (or inside Pip's panel) to open the **AI Model Hub** and choose any of the 5 supported modes:

### 1. Built-in Offline Tutor (Default)
- Ready instantly with **zero downloads, zero API keys, and zero internet**.
- Generates problem-aware Socratic hints, numbered step-by-step breakdowns, playful analogies, and themed story problems for every level.

### 2. Local Micro Model Server (Ollama / LM Studio / llama.cpp)
Run a fast, private 0.3B–1.5B micro model directly on your laptop or desktop:

- **Ollama** (recommended):
  ```bash
  # Pull a lightweight math-capable micro model
  ollama pull qwen2.5:0.5b
  # Other great micro options: qwen2.5:1.5b, gemma3:1b, llama3.2:1b, smollm2:360m, phi3:mini

  # Start Ollama with browser CORS enabled so the web app can connect
  OLLAMA_ORIGINS="*" ollama serve
  ```
  In MathSpark → **AI Model Hub → Local Server**, select the **Ollama (`:11434`)** preset, click **🔍 Detect Installed Models**, click **🔌 Test Connection**, and click **✅ Save & Activate**.

- **LM Studio**:
  1. Load any small instruct model in LM Studio and start the Local Server (default `http://localhost:1234`) with **Enable CORS** turned on.
  2. Pick the **LM Studio (`:1234`)** preset in MathSpark and click **Detect Installed Models**.

- **llama.cpp server**:
  ```bash
  llama-server -m your-micro-model.gguf --port 8080
  ```
  Pick the **llama.cpp (`:8080`)** preset in MathSpark.

### 3. In-Browser WebGPU Micro Model (WebLLM)
Run a quantized micro model **100% inside the browser GPU** with no local server required:
1. Open MathSpark in a WebGPU-capable browser (Chrome/Edge desktop).
2. Go to **AI Model Hub → WebGPU Micro**.
3. Choose a micro model:
   - `SmolLM2-360M-Instruct-q4f16_1-MLC` (~250 MB · ultra fast)
   - `Qwen2.5-0.5B-Instruct-q4f16_1-MLC` (~380 MB · strong arithmetic)
   - `Llama-3.2-1B-Instruct-q4f16_1-MLC` (~700 MB · friendly conversational tone)
4. Click **⬇️ Load Micro Model in Browser**, wait for the one-time cached download, and click **✅ Save & Activate**.

### 4. Chrome Built-in Micro AI (Gemini Nano)
- Automatically detects Chrome's on-device Prompt API (`LanguageModel` / `window.ai.languageModel`) when available in supported Chrome desktop builds.

### 5. Online Cloud AI Models
Connect directly from the browser using your own API key (stored locally in `localStorage` only):
- **Google Gemini** (`gemini-2.5-flash`, `gemini-2.0-flash`, etc.)
- **OpenAI** (`gpt-4o-mini`, `gpt-4.1-mini`, etc.)
- **Anthropic Claude** (`claude-haiku-4-5-20251001`, etc., using direct browser access header)
- **OpenRouter** (`google/gemini-2.0-flash-001`, etc.)
- **Groq** (`llama-3.1-8b-instant`, etc.)
- **Custom OpenAI-Compatible Endpoint**

### Teaching Controls
Inside the **AI Model Hub**, parents and teachers can also customize Pip's pedagogical behavior for every connected model:
- **Child Age Group**: `Ages 5–6`, `Ages 7–8`, `Ages 9–10`, or `Ages 11–12`
- **Teaching Style**:
  - **Gentle Hints First (Socratic)** — nudges the child to discover the answer
  - **Clear Step-by-Step Coach** — numbered, bite-sized calculation steps
  - **Playful Storyteller** — turns equations into everyday adventures

---

## Progress Tracking & Badges

Open the **🏆 Progress** tab to review:
- **Total Stars** (up to 3 stars per level · 54 stars total), **Problems Solved**, **Accuracy Rate**, and **Best Streak**.
- **Skill Mastery Bars** across all 6 branches (`Addition`, `Subtraction`, `Multiplication`, `Division`, `Fractions`, `Patterns & Logic`), automatically flagging the weakest branch for **🎯 Train Weakest** targeted sessions.
- **9 Unlockable Badges**: *First Spark*, *Hot Streak*, *Meadow Hero*, *Island Explorer*, *Array Architect*, *Fair Sharer*, *Fraction Chef*, *AI Curious*, and *Math Champion*.
- **Parent Controls**: Toggle **Unlock all 18 levels** or **Reset Progress** (preserves saved AI model settings).

---

## Install as an App (PWA) & Tablet Landscape Mode

- **Install from Browser**: Open **⚙️ Settings** in the top bar (or **🏆 Progress → 📲 Install as App**). On Chrome, Edge, and Android tablets, tap **📲 Install App Now** for 1-tap installation with the colorful Pip app icon and offline Service Worker caching. On iPad / iPhone Safari, tap **📲 Install App** for quick Share → **Add to Home Screen** steps.
- **Enhanced Landscape Tablet UI**: Optimized for iPads and Android tablets in landscape (`768px–1366px`) with a viewport-fitted split-screen Play Studio (visuals + controls alongside Pip's live coaching without vertical scrolling), 3-column level rows on the Worlds Map, safe-area inset support, and enlarged touch targets (`touch-action: manipulation`).

---

## Project Structure

```text
MathSpark/
├── index.html             # Complete MathSpark bilingual web app (HTML, CSS, SVG visuals, audio, curriculum & AI connectors)
├── manifest.webmanifest   # Web App Manifest for installing MathSpark as a standalone app
├── sw.js                  # Offline-capable Service Worker for PWA installation
├── icons/                 # Colorful Pip app icons (512, maskable-512, 192, apple-touch-icon 180, favicon 32)
└── README.md              # Documentation, curriculum guide, and local/online AI setup instructions
```

---

## Browser Compatibility

- Works on modern **Chrome, Edge, Safari, and Firefox** across desktop, tablets (iPad), and mobile screens.
- WebGPU micro models require a WebGPU-enabled browser; Voice Read-Aloud uses standard Web Speech API (`speechSynthesis`) when supported by the OS/browser.
