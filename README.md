# AI Exam Companion

A comprehensive, AI-powered exam preparation platform designed to help students master their subjects through personalized practice, realistic mock tests, and intelligent analytics.

## 🚀 Features

- **AI-Powered Practice**: Generate unlimited, personalized practice questions tailored to your specific topics and difficulty levels using Google Gemini AI.
- **Realistic Mock Tests**: Simulate full-length exams to build stamina and test endurance under timed conditions.
- **Smart Analytics**: Visualize your progress with detailed charts and insights. Track your proficiency over time and identify weak areas.
- **Personalized Dashboard**: A central hub to view your recent activity, upcoming tests, and overall performance at a glance.
- **AI Chatbot Tutor**: Get instant explanations, clear doubts, and receive study tips from an integrated AI assistant.
- **Secure Authentication**: Robust user management and consistent data syncing across devices using Firebase.

## 🛠️ Tech Stack

- **Frontend**: React, Vite
- **Styling**: Tailwind CSS
- **AI Integration**: Google Gemini API (Gemini 2.5 Flash model)
- **Backend & Auth**: Firebase (Authentication, Firestore)
- **Routing**: React Router DOM
- **Visualization**: Recharts
- **Icons**: Lucide React

## 📦 Installation & Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd ai_exam
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure Environment Variables**
   Create a `.env` file in the root directory and add your Firebase and Gemini API credentials:

   ```env
   # Firebase Configuration
   VITE_FIREBASE_API_KEY=your_firebase_api_key
   VITE_FIREBASE_AUTH_DOMAIN=your_project_id.firebaseapp.com
   VITE_FIREBASE_PROJECT_ID=your_project_id
   VITE_FIREBASE_STORAGE_BUCKET=your_project_id.appspot.com
   VITE_FIREBASE_MESSAGING_SENDER_ID=your_messaging_sender_id
   VITE_FIREBASE_APP_ID=your_app_id

   # Google Gemini API Configuration
   VITE_GEMINI_API_KEY=your_general_gemini_api_key
   
   # Optional: Specific keys for different features (falls back to VITE_GEMINI_API_KEY if not set)
   VITE_GEMINI_CHATBOT_KEY=your_chatbot_specific_key
   VITE_GEMINI_PRACTICE_KEY=your_practice_specific_key
   VITE_GEMINI_MOCK_KEY=your_mock_test_specific_key
   ```

4. **Run the development server**
   ```bash
   npm run dev
   ```

## 📱 Usage

- **Sign Up/Login**: Create an account to save your progress.
- **Practice Mode**: Choose a subject and difficulty to start practicing.
- **Mock Tests**: Take full-length tests to assess your readiness.
- **Analytics**: Visit the analytics page to see your performance breakdown.
- **Chatbot**: Use the floating chat icon to ask questions anytime.

## 📄 License

This project is for educational purposes.
