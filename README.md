# 🌿 Vriksha Gyan: Digital AYUSH Platform

<div align="center">
  <h3>Bridging 5,000 Years of Ayurvedic Wisdom with Modern Web Technology</h3>
  <p>A comprehensive Next.js digital health platform connecting users with personalized wellness routines, verified AYUSH practitioners, and immersive Augmented Reality botanical experiences.</p>
</div>

<br />

<div align="center">
  <img src="https://img.shields.io/badge/Next.js-14-black?style=for-the-badge&logo=next.js" alt="Next.js" />
  <img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase" />
  <img src="https://img.shields.io/badge/Gemini_AI-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Gemini AI" />
</div>

## 📑 Table of Contents
- [About the Project](#-about-the-project)
- [Key Features](#-key-features)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
- [Environment Variables](#-environment-variables)
- [Project Architecture](#-project-architecture)
- [Data Sources & Authenticity](#-data-sources--authenticity)
- [License](#-license)

## 📖 About the Project

**Vriksha Gyan** (Sanskrit for "Tree Wisdom") is an innovative web application designed to make traditional Indian medicine accessible, personalized, and interactive for the modern user. Traditional health solutions often offer generalized tips that ignore an individual's unique body constitution (dosha) and seasonal context. 

We solve this by combining **Generative AI**, **WebAR**, and **verified medical databases** to create a single, trusted portal for holistic health. Whether you are discovering your Ayurvedic dosha, speaking to our AI expert Dr. Vaidya, or interacting with 3D models of medicinal plants, Vriksha Gyan personalizes your wellness journey.

## ✨ Key Features

### 🧘‍♀️ AI-Powered Dosha Diagnostics
- Evaluates user constitution (Vata, Pitta, Kapha) based on classical Ayurvedic principles.
- Generates custom herbal kits and wellness recommendations.
- Saves shareable wellness profiles securely via Firebase.

### 📅 Dynamic Seasonal Calendar (Ritucharya)
- Dynamically maps the Gregorian calendar to the 6 Ayurvedic seasons (Vasant, Grishma, Varsha, Sharad, Hemant, Shishir).
- Provides climate-smart clothing recommendations, daily routines, and dietary adjustments.

### 🌿 Immersive 3D Plant Gallery (WebAR)
- Explores sacred medicinal plants (Tulsi, Ashwagandha, Neem) through Augmented Reality.
- Users can scan QR codes to render interactive 3D models directly in their mobile browsers, no app download required.

### 🤖 "Dr. Vaidya" AI Ayurvedic Concierge
- Powered by Google Gemini 2.5 Flash, providing verified preparation techniques, dosages, and safety contraindications.
- Generates personalized, highly-structured 3-day wellness retreat itineraries factoring in the user's dosha and current localized weather.

### 👨‍⚕️ Verified AYUSH Practitioner Directory
- Searchable database of certified Ayurvedic, Yoga, Unani, Siddha, and Homeopathy doctors.
- Fosters clinical safety by bridging users with real, verified practitioners (no fake ratings).

### 🎮 Gamified Learning
- Interactive trivia game educating users on plant benefits with live global leaderboards.

## 🛠️ Tech Stack

**Frontend Architecture:**
* **Next.js 14** (App Router)
* **TypeScript**
* **React**
* **Tailwind CSS** (Styling)
* **Framer Motion** (Smooth 60fps micro-animations)
* **Lucide React** (Icons)

**Backend & Data Layer:**
* **Firebase Realtime Database** (User persistence, scores, leaderboards)
* **Firebase Authentication**

**AI & APIs:**
* **Google Gemini 2.5 Flash API** (Chatbot, complex JSON itinerary generation)
* **WebAR / MyWebAR** (3D rendering)
* **Foursquare Places API** (Optional location integration)

## 🚀 Getting Started

Follow these instructions to set up the project locally.

### Prerequisites
- Node.js (v18 or higher)
- npm or yarn

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/vriksha-gyan.git
   cd vriksha-gyan
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Run the development server:
   ```bash
   npm run dev
   ```

4. Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## 🔑 Environment Variables

To run this project, you will need to add the following environment variables to your `.env.local` file:

```env
# Google Gemini API
NEXT_PUBLIC_GEMINI_API_KEY=your_gemini_api_key

# Firebase Configuration
NEXT_PUBLIC_FIREBASE_API_KEY=your_firebase_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
NEXT_PUBLIC_FIREBASE_DATABASE_URL=https://your_project.firebaseio.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id
```

*(See `.env.local.example` for a complete list)*

## 📁 Project Architecture

```text
vriksha-gyan/
├── app/
│   ├── components/         # Reusable UI components & Features
│   │   ├── WellnessQuiz.tsx
│   │   ├── FinalChatbot.tsx
│   │   ├── SeasonalCalendar.tsx
│   │   ├── PlantQRGallery.tsx
│   │   └── ...
│   ├── lib/                # API wrappers (Gemini, Firebase)
│   ├── data/               # Static data (Quizzes, Doctors JSON, Seasons)
│   └── globals.css         # Global Tailwind styles
├── public/
│   ├── plants/             # Plant images & assets
│   ├── qr-code-*.jpeg      # AR QR codes
│   └── data/               # Public datasets
└── README.md
```

## 📊 Data Sources & Authenticity

* **AYUSH Doctors:** Sourced from Ministry of AYUSH verified practitioners.
* **Plant Data:** Curated from traditional Ayurvedic texts and modern clinical research.
* **Dosha Analysis:** Based on classical Ayurvedic principles (Charaka Samhita).

## 📝 License

This project is built for educational and wellness purposes.

## 👥 Contact

For questions or feedback about **Vriksha Gyan**, please reach out to the development team through the platform.

---
<div align="center">
  <b>Built with 🌿 for promoting traditional Ayurvedic wisdom in the digital age.</b>
</div>
