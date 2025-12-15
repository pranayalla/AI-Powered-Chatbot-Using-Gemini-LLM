<div align="center">

<!-- Animated Header -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=200&section=header&text=Nunito%20AI&fontSize=80&fontAlignY=35&animation=twinkling&fontColor=fff" />

<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=22&duration=3000&pause=1000&color=6366F1&center=true&vCenter=true&multiline=true&width=600&height=100&lines=🧠+AI-Powered+Vision+Chatbot;📸+See%2C+Understand%2C+Respond;🚀+Built+with+React+%26+Gemini+API" alt="Typing SVG" />
</p>

<!-- Badges -->
<p align="center">
  <img src="https://img.shields.io/badge/React-18.3.1-61DAFB?style=for-the-badge&logo=react&logoColor=white" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-5.5.3-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Vite-5.4.11-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Gemini_API-FF6F00?style=for-the-badge&logo=google&logoColor=white" alt="Gemini" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Active_Development-success?style=flat-square" alt="Status" />
</p>

<h3>✨ A smart chatbot that sees, understands, and responds to images like a human would ✨</h3>

<p>
  <strong>Transforming human-AI interaction through image recognition & conversational intelligence</strong>
</p>

</div>

---

## 🎯 What is Nunito?

**Nunito** is a cutting-edge conversational AI chatbot that seamlessly blends **computer vision** with **natural language processing**. Upload an image, snap a photo, or ask a question — Nunito analyzes visual content and delivers intelligent, context-aware responses powered by Google's **Gemini API**.

> 💡 **Vision meets conversation** — Experience the future of AI interaction today!

<div align="center">

```mermaid
graph LR
    A[👤 User] -->|Upload Image| B[📸 Nunito]
    A -->|Ask Question| B
    B -->|Gemini API| C[🧠 AI Processing]
    C -->|Vision Analysis| D[🔍 Image Understanding]
    C -->|NLP| E[💬 Contextual Response]
    D --> F[✨ Smart Reply]
    E --> F
    F --> A
    
    style A fill:#6366f1,stroke:#4f46e5,stroke-width:2px,color:#fff
    style B fill:#8b5cf6,stroke:#7c3aed,stroke-width:2px,color:#fff
    style C fill:#ec4899,stroke:#db2777,stroke-width:2px,color:#fff
    style F fill:#10b981,stroke:#059669,stroke-width:2px,color:#fff
```

</div>

---

## ✨ Core Features

<table>
<tr>
<td width="50%">

### 🔍 **Image Intelligence**
- 📤 **Upload or Capture** — Real-time image processing
- 🎯 **Smart Recognition** — Accurate object & scene detection
- 🧩 **Context Awareness** — Understands image relationships
- ⚡ **Instant Analysis** — Lightning-fast responses

</td>
<td width="50%">

### 💬 **Conversational AI**
- 🤖 **Gemini-Powered** — Advanced language understanding
- 🎨 **Natural Dialogue** — Human-like conversations
- 🔄 **Multi-Modal** — Text, image, and voice support
- 📝 **Markdown Support** — Rich formatted responses

</td>
</tr>
<tr>
<td width="50%">

### ⚡ **Modern UI/UX**
- 🎨 **Beautiful Design** — Sleek, responsive interface
- 🌙 **Dark Mode** — Easy on the eyes
- 📱 **Mobile Ready** — Works on all devices
- ✨ **Smooth Animations** — Framer Motion powered

</td>
<td width="50%">

### 🛠️ **Developer Friendly**
- 📦 **Easy Setup** — Get started in minutes
- 🔧 **TypeScript** — Type-safe development
- 🚀 **Fast Build** — Vite-powered tooling
- 📚 **Clean Code** — Well-documented & maintainable

</td>
</tr>
</table>

---

## 📸 Live Screenshots

<div align="center">

<table>
<tr>
<td align="center">
  <img src="assets/uitext.png" width="350" alt="Text Chat Interface" />
  <br />
  <sub><b>💬 Text Chat Interface</b></sub>
</td>
<td align="center">
  <img src="assets/uispeech.png" width="350" alt="Voice Input" />
  <br />
  <sub><b>🎤 Voice Input Feature</b></sub>
</td>
</tr>
<tr>
<td align="center" colspan="2">
  <img src="assets/uiimage.png" width="700" alt="Image Analysis" />
  <br />
  <sub><b>🖼️ Image Analysis & Recognition</b></sub>
</td>
</tr>
</table>

</div>

---

## 🛠️ Tech Stack

<div align="center">

| Layer | Technology | Purpose |
|:------|:-----------|:--------|
| 🎨 **Frontend** | React 18 + TypeScript | Modern UI framework with type safety |
| 🎭 **Styling** | Tailwind CSS | Utility-first responsive design |
| ✨ **Animations** | Framer Motion | Smooth, performant animations |
| 🧠 **AI Engine** | Google Gemini API | Advanced vision & language models |
| 🔄 **State Management** | Zustand | Lightweight state management |
| 🚀 **Build Tool** | Vite | Lightning-fast development & builds |
| 🎨 **Icons** | Lucide React | Beautiful, consistent icons |
| 📝 **Markdown** | React Markdown | Rich text rendering |
| 🌐 **Routing** | React Router v6 | Client-side navigation |

</div>

---

## 🚀 Quick Start

### Prerequisites

- Node.js 16+ and npm/yarn
- A Google Gemini API key ([Get one here](https://makersuite.google.com/app/apikey))

### Installation

```bash
# 1️⃣ Clone the repository
git clone https://github.com/Pranayalla/Nunito.git
cd Nunito

# 2️⃣ Install dependencies
npm install
# or
yarn install

# 3️⃣ Set up environment variables
# Create a .env file in the root directory
echo "VITE_GEMINI_API_KEY=your_api_key_here" > .env

# 4️⃣ Start the development server
npm run dev
# or
yarn dev

# 🎉 Open http://localhost:5173 in your browser
```

### Build for Production

```bash
# Create optimized production build
npm run build

# Preview production build locally
npm run preview
```

---

## 📁 Project Structure

```
Nunito/
├── 📂 src/
│   ├── 📂 components/      # Reusable React components
│   ├── 📂 hooks/           # Custom React hooks
│   ├── 📂 services/        # API integration & services
│   ├── 📂 store/           # Zustand state management
│   ├── 📂 types/           # TypeScript type definitions
│   ├── 📂 utils/           # Helper functions
│   ├── 📄 App.tsx          # Main application component
│   └── 📄 main.tsx         # Application entry point
├── 📂 public/              # Static assets
├── 📂 assets/              # Screenshots & media
├── 📄 package.json         # Dependencies & scripts
├── 📄 vite.config.ts       # Vite configuration
├── 📄 tailwind.config.js   # Tailwind CSS config
└── 📄 tsconfig.json        # TypeScript configuration
```

---

## 🎮 How to Use

1. **💬 Start Chatting** — Type your message in the input field
2. **📸 Upload Image** — Click the image icon to upload or capture a photo
3. **🎤 Voice Input** — Use the microphone for voice-based queries
4. **✨ Get Response** — Nunito analyzes and responds intelligently
5. **🔄 Continue Conversation** — Build context with follow-up questions

---

## 🌟 Key Highlights

<div align="center">

| 🏆 Achievement | 📝 Description |
|:--------------|:---------------|
| 🎓 **AI/ML Specialization** | Built as part of advanced AI program |
| 🌱 **SDG Alignment** | Supports accessibility through AI |
| 🚀 **Production Ready** | Optimized for real-world deployment |
| 📱 **Cross-Platform** | Works seamlessly on all devices |

</div>

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. 🍴 Fork the repository
2. 🌿 Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. 💾 Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. 📤 Push to the branch (`git push origin feature/AmazingFeature`)
5. 🔀 Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Developer

<div align="center">

**ALLA PRANAY**

[![GitHub](https://img.shields.io/badge/GitHub-Pranayalla-181717?style=for-the-badge&logo=github)](https://github.com/Pranayalla)

<br />

*"Machines that see and understand — that's the future we're building with Nunito."*

</div>

---

## 💖 Support

If you find this project helpful, please consider:

- ⭐ **Starring** this repository
- 🐛 **Reporting** bugs and issues
- 💡 **Suggesting** new features
- 🔄 **Sharing** with others

---

<div align="center">

<!-- Animated Footer -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=120&section=footer" />

**Made with ❤️ and AI**

[![Star History](https://img.shields.io/github/stars/Pranayalla/Nunito?style=social)](https://github.com/Pranayalla/AI-Powered-Chatbot-Using-Gemini-LLM/stargazers)

</div>
