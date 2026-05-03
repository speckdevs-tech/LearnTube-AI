# 🎥 LearnTube AI — Netflix for Learning

> Transform any YouTube video into structured learning with AI-powered notes and Q&A.

---

## 🚀 Live Demo

🔗 *Coming Soon / Add your deployed link here*

---

## 📌 Problem

Students spend hours watching YouTube videos without structure, notes, or clarity.
There is no easy way to extract key insights or interact with the content.

---

## 💡 Solution

**LearnTube AI** converts any YouTube video into a structured learning experience by:

* 📄 Generating instant notes
* 🧠 Extracting key concepts
* 💬 Allowing users to ask questions based on video content

---

## ✨ Features

* 🎬 **YouTube Video Player**
  Watch videos directly inside the app

* 📝 **AI Notes Generator**
  Get concise summaries and bullet points

* 💬 **Ask Video (AI Chat)**
  Ask questions and get answers based on the video

* ⚡ **Fast & Clean UI**
  Built for smooth demo experience

---

## 🧱 Tech Stack

* **Frontend:** Next.js
* **Styling:** Tailwind CSS
* **AI:** OpenAI API / Google Gemini
* **Video:** YouTube IFrame API
* **Transcript:** YouTube Transcript API

---

## ⚙️ How It Works

1. Paste a YouTube link
2. App extracts video transcript
3. AI processes the content
4. Output:

   * 📄 Notes
   * 💬 Answers to questions
   * 🎬 Embedded video

---

## 🧠 AI Capabilities

* Summarization
* Context-aware Q&A
* Content understanding

---

## 📁 Project Structure

```
/app
  page.tsx              # Home page
  /watch/[id]/page.tsx # Video + AI features

/components
  VideoPlayer.tsx
  Notes.tsx
  AskBox.tsx

/app/api
  /summarize
  /ask

/lib
  getTranscript.ts
  openai.ts
```

---

## 🧪 Demo Flow

1. Enter YouTube URL
2. Click “Generate Learning”
3. View:

   * 🎬 Video
   * 📝 Notes
   * 💬 Ask AI

---

## 🏆 Why This Project?

* Solves real learning inefficiency
* Enhances passive video watching
* Demonstrates practical AI integration

---

## ⚡ Future Improvements

* 🧠 Quiz generation
* 📊 Learning progress tracking
* 📚 Multi-video playlists
* 📄 Export notes as PDF

---

## 🛠️ Setup & Installation

```bash
git clone https://github.com/your-username/learntube-ai.git
cd learntube-ai
npm install
npm run dev
```

---

## 🔑 Environment Variables

Create a `.env.local` file:

```
OPENAI_API_KEY=your_api_key
```

---

## 📸 Screenshots

*Add screenshots here for better presentation*

---

## 🎯 Hackathon Focus

This project was built as a **Minimum Viable Product (MVP)** with focus on:

* Clean UI
* Fast performance
* Strong demo experience

---

## 👨‍💻 Author

**Mohit Kumar**
Built with ❤️ for Hackathon

---

## ⭐ Show Your Support

If you like this project, give it a ⭐ on GitHub!
