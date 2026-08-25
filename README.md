<div align="center">

# 🌐 NewGenAI — Next-Gen Autonomous Intelligence & Research Engine

<p align="center">
  <strong>A futuristic AI chatbot crafted with Obsidian Glassmorphism UI, RGB Flowing Animations, Live Code Execution Canvas, and Groq 120B / Gemini Web Grounding.</strong>
</p>

[![Vite](https://img.shields.io/badge/Vite-6.0+-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![JavaScript](https://img.shields.io/badge/Vanilla_JS-ESNext-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![CSS3](https://img.shields.io/badge/CSS3-Obsidian_Glass-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![Groq](https://img.shields.io/badge/Groq-120B_Inference-F55036?style=for-the-badge&logo=groq&logoColor=white)](https://groq.com/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

[Live Demo](http://localhost:5173/) • [Key Features](#-key-features) • [Quick Start](#-quick-start) • [Configuration](#-configuration) • [Project Structure](#-project-structure)

</div>

---

## 🌟 Overview

**NewGenAI** is a state-of-the-art web application designed with an **Obsidian Glassmorphism** aesthetic, deep ambient cosmic glows, real-time typewriter response streaming, flowing RGB loading animations, a split-screen **Live Code Canvas Sandbox**, and multi-provider intelligence powered by **Groq 120B** (`openai/gpt-oss-120b`, `qwen/qwen3.6-27b`) and **Google Gemini 1.5/2.0**.

---

## ✨ Key Features

### 1. 🎨 Obsidian Glassmorphism Aesthetic
- **Frosted Glass Tokens**: Ultra-modern `backdrop-filter: blur(20px)`, dark slate hues (`#07080c`, `#0e111a`), and subtle white border highlights (`rgba(255, 255, 255, 0.1)`).
- **RGB Flowing Animations**: Rainbow flowing gradient wave bars, pulsing star avatars, shimmering status text, and glowing neon cursors while generating responses.
- **Minimalist Plain UI**: Uncluttered hero view without distracting suggestion boxes for pure focus.

### 2. ⚡ Multi-Provider Supercharged Intelligence
- **Groq 120B & 27B LLM Engine**: Blazing fast 500+ tokens/second inference powered by `openai/gpt-oss-120b` and `qwen/qwen3.6-27b`.
- **Google Gemini Integration**: Support for `gemini-1.5-pro` and `gemini-1.5-flash` with Google Search retrieval tools.
- **Deep Reasoning Stream**: Live reasoning tokens stream directly into an interactive, expandable **Thinking Accordion**.
- **Universal Multi-Language Code Engine**: Complete, un-truncated, production-ready code in **Python, C++, C, Java, Rust, Go, JavaScript, TypeScript, HTML/CSS, C#, Swift, Kotlin, PHP, Ruby, SQL, Bash, Solidity, Assembly**, etc.

### 3. 🌐 Live Web Search Grounding
- **Real-Time Knowledge Indexing**: Connects to public knowledge bases to fetch authentic extracts, summaries, and verified facts for any question in the world.
- **Clickable Web Source Citations**: Direct links to source records across Wikipedia, MDN Web Docs, arXiv, GitHub, and W3C.

### 4. 💻 Split-Screen Live Code Execution Canvas
- **Sandboxed Execution Pane**: Run HTML, CSS, JavaScript, and SVG in real-time inside an isolated iframe.
- **1-Click "Run Live"**: Click the preview icon on any code block in the chat to immediately load and execute it inside the canvas.
- **Virtual Console**: Built-in console log capture and inspector tab.

### 5. 🎙️ Audio & Voice Capabilities
- **Web Audio API Synthesizer**: Custom retro-futuristic chime audio effects for sending, receiving, and clicking.
- **Speech-to-Text (STT)**: Dictate prompts using the Web Speech Recognition API with pulsating microphone rings.
- **Text-to-Speech (TTS)**: Listen to generated answers read aloud.

### 6. 📐 Math & Syntax Highlighting
- **KaTeX Mathematical Rendering**: Formatted LaTeX equations ($E=mc^2$, integral calculus, matrices, physics equations).
- **Highlight.js**: Atom One Dark syntax highlighting with 1-click clipboard copy.

### 7. 📁 Full Conversation Management
- **Local Persistence**: Unlimited chat sessions saved to `localStorage`.
- **Organization**: Pin favorite conversations, search chat history, rename, or delete.
- **Multi-Format Export**: Export discussions as formatted **Markdown (`.md`)**, structured **JSON (`.json`)**, or copy to clipboard.

---

## 🚀 Quick Start

### Prerequisites
- [Node.js](https://nodejs.org/) (version 18.0 or higher)
- [npm](https://www.npmjs.com/) or [pnpm](https://pnpm.io/)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/your-username/newgenai-chatbot.git
cd newgenai-chatbot

# 2. Install dependencies
npm install

# 3. Create .env file with your API key
cp .env.example .env
```

### Environment Configuration

Create a `.env` file in the root directory:

```env
# Groq API Key (Recommended for ultra-fast 120B inference)
VITE_AI_API_KEY=gsk_your_groq_api_key_here

# Or Google Gemini API Key
VITE_GEMINI_API_KEY=AIzaSy_your_gemini_api_key_here
```

> 💡 *Note: You can also enter or change your API key directly inside the in-app Settings modal at any time.*

### Running the Application

```bash
# Start local development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

Open **[http://localhost:5173/](http://localhost:5173/)** in your browser.

---

## 📂 Project Structure

```
ai-chatbot/
├── index.html                # Main application HTML shell
├── package.json              # Project dependencies and build scripts
├── vite.config.js            # Vite bundler configuration
├── .env                      # Environment variables (API keys)
├── src/
│   ├── js/
│   │   ├── main.js           # Application entry point & bootstrapping
│   │   ├── api.js            # Universal API client (Groq, Gemini, Web Grounding)
│   │   ├── state.js          # App state manager & LocalStorage persistence
│   │   ├── ui.js             # UI Controller, event listeners, streaming handlers
│   │   ├── markdown.js       # Marked parser, KaTeX math processor & hljs
│   │   └── audio.js          # Web Audio synthesizer FX, STT & TTS
│   └── styles/
│       ├── index.css         # CSS design tokens, reset & typography
│       ├── glassmorphism.css # Frosted glass styles, ambient glows, buttons
│       ├── sidebar.css       # Collapsible sidebar, history list, search
│       ├── chat.css          # Chat viewport, RGB animations, thinking accordion
│       ├── input.css         # Floating capsule input bar & attachments
│       ├── canvas.css        # Live code execution split pane & console
│       └── modal.css         # Settings, export, and shortcut modal dialogs
└── dist/                     # Optimized production bundle
```

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| <kbd>Ctrl</kbd> + <kbd>K</kbd> | Start New Research Chat |
| <kbd>Ctrl</kbd> + <kbd>[</kbd> | Toggle Sidebar (Expand / Collapse) |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>C</kbd> | Toggle Live Code Canvas |
| <kbd>Enter</kbd> | Send Prompt |
| <kbd>Shift</kbd> + <kbd>Enter</kbd> | Insert New Line in Textarea |
| <kbd>/</kbd> | Focus Prompt Input Bar |
| <kbd>Escape</kbd> | Close Modal / Canvas |

---

## 🚢 Deployment

You can deploy NewGenAI directly to any static hosting platform:

### Deploy to Vercel
```bash
npx vercel
```

### Deploy to Netlify
```bash
npx netlify deploy --prod --dir=dist
```

### Deploy to GitHub Pages
1. Build the production files: `npm run build`
2. Push the contents of the `dist/` directory to the `gh-pages` branch.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for more information.

<div align="center">
  <sub>Built with ❤️ using Obsidian Glassmorphism & High-Performance AI</sub>
</div>
