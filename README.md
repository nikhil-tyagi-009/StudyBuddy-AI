# StudyBuddy AI 📚🤖

> **Status:** 🚧 Currently in Development

**StudyBuddy AI** is a Retrieval-Augmented Generation (RAG) powered study assistant that helps students learn faster from their own PDF notes, textbooks, and lecture slides. Instead of generic answers, it retrieves exact context from uploaded documents using Vector Databases to provide accurate, grounded responses and revision material.

---

## 🎯 Problem Statement
General-purpose AI chatbots often give overly broad answers or hallucinate information when asked about specific college syllabus topics. Students need an assistant that strictly answers from their own course notes and saves time during exam preparation.

## 💡 Solution & Core Features
- **PDF Knowledge Base:** Upload lecture notes or syllabus PDFs, automatically split into text chunks and converted into vector embeddings.
- **Semantic Search & RAG Q&A:** Uses Vector Database similarity search to retrieve the most relevant paragraphs and passes them to an LLM for accurate, context-aware answers.
- **Smart Summarization:** Quickly summarizes lengthy chapters or complex topics into easy-to-read bullet points.
- **Automated Quiz Generation:** Generates MCQs and short-answer questions directly from the uploaded material for active recall and exam prep.

---

## 🛠️ Tech Stack
- **Frontend:** React.js, Tailwind CSS
- **Backend:** Node.js, Express.js (RESTful APIs)
- **Generative AI & RAG:** LLM APIs, Prompt Engineering, Embeddings, Vector Database (ChromaDB / Pinecone)
- **Database:** MongoDB *(for user history & metadata)*
- **Tools:** Git, GitHub, Postman, VS Code

---

## 🔮 Planned Enhancements
- **Source Citations:** Display exact page numbers and highlighted snippets from the PDF for every answer.
- **Flashcards Mode:** Convert key definitions into swipeable digital flashcards.
- **Multi-Document Chat:** Query across multiple subjects/PDFs simultaneously.

---

## 📄 License
This project is licensed under the **MIT License**.

---

*Developed as a GenAI & full-stack portfolio project exploring RAG architecture, vector embeddings, and semantic search.*
