
# SigmaGPT - AI Chatbot

SigmaGPT is a chatbot application that I built using React.js and Google's Gemini API. It allows users to ask questions and get AI-generated responses through a simple chat interface.

## Features

- Chat with an AI-powered chatbot.
- Get responses using Google Gemini API.
- Simple and interactive user interface.
- Backend and frontend are managed separately.
- Easy to run on a local machine.

## Technologies Used

- React.js
- JavaScript
- HTML
- CSS
- Node.js
- Express.js
- Google Gemini API
- MongoDB Atlas

## Project Structure

```text
SigmaGPT-React/
│
├── frontend/
│
├── backend/
│
└── README.md
```

## Getting Started

Follow these steps to run SigmaGPT on your local machine.

### 1. Clone the Repository

```bash
git clone https://github.com/shravanidahule-debug/SigmaGPT-React.git
```

### 2. Install Backend Dependencies

Open a terminal and run:

```bash
cd backend
npm install
```

### 3. Install Frontend Dependencies

Open another terminal and run:

```bash
cd frontend
npm install
```

## Running the Project

The frontend and backend need to run in separate terminals.

**Start the Backend:**

```bash
cd backend
nodemon server.js
```

**Start the Frontend:**

```bash
cd frontend
npm run dev
```

Once both servers are running, open the local URL shown in the frontend terminal.

## Environment Variables

Create a `.env` file inside the backend folder and add the required API key and database connection details.

Example:

```env
GEMINI_API_KEY=your_gemini_api_key
MONGODB_URI=your_mongodb_connection_string
```

Replace these values with your own credentials. Do not upload your `.env` file or actual API keys to GitHub.

## About the Project

I built this project to explore AI integration with React and learn how to connect a frontend application with a backend and external APIs.

## Developer

**Shravani Dahule**

GitHub: https://github.com/shravanidahule-debug
