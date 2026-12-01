# 🚀 Codos — Online Judge Platform

[![Live Demo](https://img.shields.io/badge/Live%20Demo-codos.netlify.app-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)](https://codos.netlify.app)

🔗 **Live Demo:** [https://codos.netlify.app](https://codos.netlify.app)

## 📖 Description
Codos is a full-stack online code execution and judging platform, inspired by platforms like LeetCode. Users can read problem descriptions, write code in an integrated browser editor, and submit their solutions. The backend securely compiles and executes the code against predefined hidden test cases and returns the verdict (e.g., **Accepted**, **Wrong Answer**, **Execution Error**).

## 💡 The Problem It Solves
Building a reliable code execution engine requires safely handling untrusted user code. Codos solves the challenge of remote code execution by using a containerized environment to compile and run C++ and Python scripts dynamically. It automates grading for algorithmic problems, making it a great tool for competitive programming practice and algorithmic education.

## ✨ Features
- **Multi-Language Support:** Compiles and executes C++ and Python 3.
- **Automated Grading:** Evaluates submissions against multiple hidden test cases.
- **Secure Authentication:** Registration and login using bcrypt for password hashing and JWT for session management.
- **Problem Sandbox:** Clean, interactive UI for reading problems and writing code side by side.
- **Persistent Storage:** MongoDB stores user profiles, problems, and test cases.

## 🔄 How It Works
1. User picks a problem and writes code in the browser editor.
2. Frontend sends the code to the backend via Axios (with JWT token).
3. Backend writes the code to a file and runs it as a child process inside the Docker container.
4. Output is compared with hidden test cases.
5. Verdict is sent back and shown in the UI.

## 🛠️ Tech Stack & Services Used

| Layer | Technologies | Hosted On |
|-------|--------------|-----------|
| **Frontend** | React.js (Vite), React Router DOM, Axios | Netlify |
| **Backend & Execution Engine** | Node.js, Express.js, Docker (Node 20, GCC/g++, Python 3), Child Processes | Render (Web Service) |
| **Database** | MongoDB Atlas, Mongoose ODM | MongoDB Atlas |

## ⚙️ Run Locally

```bash
# Clone the repository
git clone https://github.com/sneha-goyal7/Codos.git
cd Codos

# Backend
cd backend
npm install
npm start

# Frontend (new terminal)
cd frontend
npm install
npm run dev
```

Create a `.env` file in the backend folder:

```env
MONGO_URI=your_mongodb_atlas_connection_string
JWT_SECRET=your_secret_key
PORT=5000
```

> Note: Folder names and env variable names above are examples — change them to match your project.

## 👩‍💻 Author
**Sneha Goyal** — [GitHub](https://github.com/sneha-goyal7)
