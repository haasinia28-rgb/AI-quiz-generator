# AI-quiz-generator
AI Quiz Generator Using Gemini AI

📌 Project Overview

The AI Quiz Generator is an Artificial Intelligence-based application that automatically generates multiple-choice questions (MCQs) based on the topic, number of questions, and difficulty level provided by the user.

This project uses Google's Gemini AI model and Prompt Engineering techniques to generate relevant questions, four answer options, correct answers, and explanations.

The main objective is to make quiz creation faster, easier, and more effective for students, teachers, and learners.

🎯 Objectives

- To automatically generate quiz questions using AI.
- To generate questions based on user-selected topics.
- To support different difficulty levels.
- To provide four multiple-choice options for each question.
- To identify the correct answer.
- To provide short explanations for better understanding.

✨ Features

- 📚 Topic-Based Questions: Generate questions on any selected topic.
- 🔢 Custom Question Count: Users can choose how many questions to generate.
- 🎚️ Difficulty Levels: Easy, Medium, and Hard.
- 🤖 AI-Powered Generation: Uses Google Gemini AI.
- 📝 Multiple Choice Questions: Four options for every question.
- ✅ Correct Answers: Automatically identifies the correct answer.
- 💡 Explanations: Provides a short explanation for each answer.
- 📄 Structured Output: Generates questions in JSON format.

🛠️ Technologies Used

Technology| Purpose
Python| Programming Language
Google Gemini AI| AI Question Generation
Prompt Engineering| Designing effective AI prompts
Google Colab| Development Environment
JSON| Structured Question Output
API Key| Connecting to Gemini AI

⚙️ System Workflow

1. User enters the topic.
2. User selects the number of questions.
3. User selects the difficulty level.
4. Python collects the user inputs.
5. A structured prompt is created.
6. The prompt is sent to Gemini AI using the API.
7. Gemini generates multiple-choice questions.
8. Questions are returned in JSON format.
9. The generated questions and answers are displayed to the user.

🧠 Prompt Engineering

Prompt Engineering is an important part of this project.

A structured prompt is designed to instruct Gemini AI to act as an expert quiz generator.

The prompt includes:

- Role: Expert Quiz Generator.
- Topic: User-provided subject.
- Number of Questions: User-selected count.
- Difficulty: Easy, Medium, or Hard.
- Question Format: Multiple-choice questions.
- Options: Four options for each question.
- Correct Answer: One correct answer.
- Explanation: Short explanation for every answer.
- Output Format: JSON.

Sample Prompt

You are an expert quiz generator.

Generate multiple-choice questions based on the
following user inputs.

Topic: Python Programming
Number of Questions: 5
Difficulty Level: Medium

Instructions:
1. Generate exactly 5 questions.
2. Each question must contain four options.
3. Only one option should be correct.
4. Provide the correct answer.
5. Include a short explanation.
6. Return the output in JSON format.
7. Ensure the questions match the selected
   difficulty level.

📂 Sample JSON Output

{
  "questions": [
    {
      "question": "Which keyword is used to define a function in Python?",
      "options": {
        "A": "function",
        "B": "def",
        "C": "define",
        "D": "fun"
      },
      "correct_answer": "B",
      "explanation": "The def keyword is used to define a function in Python."
    }
  ]
}

🚀 Installation and Execution

Step 1: Clone the Repository

git clone YOUR_GITHUB_REPOSITORY_URL

Step 2: Install Required Library

pip install google-genai

Step 3: Configure API Key

Get your Gemini API key from Google AI Studio.

Set your API key securely as an environment variable:

import os

os.environ["GEMINI_API_KEY"] = "YOUR_API_KEY"

Important: Never upload your actual API key to GitHub.

Step 4: Run the Project

Open the project in Google Colab or your preferred Python environment and execute the Python code.

Step 5: Generate Your Quiz

Enter the following details:

- Topic: Python Programming
- Number of Questions: 5
- Difficulty Level: Medium

The AI will automatically generate the quiz questions with options, correct answers, and explanations.


📈 Expected Outcome

The system successfully generates topic-based multiple-choice questions according to the user's requirements.

It reduces the manual effort involved in creating quizzes and provides learners with an easy way to practise different subjects.

🔮 Future Enhancements

- Add an interactive quiz interface.
- Implement automatic score calculation.
- Add a timer for each quiz.
- Support multiple subjects and languages.
- Store previous quiz results.
- Add difficulty-based performance analysis.

🏁 Conclusion

The AI Quiz Generator demonstrates how Artificial Intelligence and Prompt Engineering can be used to automate educational tasks.

By integrating Python with Google Gemini AI, the project generates structured multiple-choice questions with correct answers and explanations.

This project provides a simple and effective approach to AI-powered learning and assessment.

👩‍💻 Developed By

Haasini Anandkumar

Project Domain: Artificial Intelligence

Technologies: Python | Gemini AI | Prompt Engineering | JSON | Google Colab

---

⭐ If you find this project useful, don't forget to star the repository!