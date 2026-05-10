# Prept AI - Full-Stack AI Interview Platform

## Overview
Prept AI is a comprehensive, scalable web application designed to facilitate peer-to-peer mock interviews and technical assessments. Built with a modern technology stack, it provides a seamless marketplace environment where users can schedule, manage, and conduct real-time video interview sessions. 

The platform integrates advanced AI capabilities to assist in generating contextually relevant interview questions and providing actionable feedback, making it an invaluable tool for both candidates practicing for interviews and professionals looking to refine their interviewing skills.

## Key Features
*   **Real-Time Video Communication:** High-quality, low-latency live video and chat integration powered by Stream SDK, ensuring a professional and uninterrupted interview experience.
*   **AI-Driven Insights:** Leverages Google Generative AI to provide smart question generation and post-interview feedback, enhancing the value of each session.
*   **Robust Scheduling & Booking:** A comprehensive appointment management system that handles time zones, availability, and scheduling conflicts gracefully.
*   **Secure Authentication:** Enterprise-grade security and user management implemented via Clerk, supporting role-based access for interviewers and interviewees.
*   **Data Integrity & Performance:** Utilizes PostgreSQL alongside Prisma ORM for type-safe database queries and reliable state management.
*   **Modern UI/UX:** Built with React 19 and Next.js 16 (App Router), featuring a highly responsive, accessible, and polished interface designed with Tailwind CSS and Shadcn UI.
*   **Automated Communications:** Integrated email notifications for appointment confirmations and platform updates using Resend.

## Technology Stack
**Frontend:**
*   **Framework:** Next.js (React)
*   **Styling:** Tailwind CSS
*   **UI Components:** Shadcn UI, Radix UI, Framer Motion
*   **Video/Chat Integration:** Stream Video React SDK, Stream Chat React

**Backend & Database:**
*   **Architecture:** Next.js Server Actions & API Routes
*   **Database:** PostgreSQL
*   **ORM:** Prisma
*   **Authentication:** Clerk
*   **AI Integration:** Google Generative AI (@google/generative-ai)
*   **Security:** Arcjet (for application-level security and bot protection)

## Getting Started

### Prerequisites
*   Node.js (v18 or higher)
*   npm or yarn
*   A PostgreSQL database instance
*   API Keys for Clerk, Stream, Arcjet, Google Generative AI, and Resend.

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/AbhiBirru/prept-ai.git
    cd prept-ai/ai-interview-platform
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    ```

3.  **Environment Variables:**
    Create a `.env` file in the root directory and add the necessary environment variables (refer to `.env.example` if available, or configure keys for the services listed in the prerequisites).

4.  **Database Setup:**
    ```bash
    npx prisma generate
    npx prisma db push
    ```

5.  **Run the development server:**
    ```bash
    npm run dev
    ```
    The application will be available at `http://localhost:3000`.

## Engineering Focus
This project demonstrates proficiency in:
*   Building full-stack serverless architectures using Next.js App Router.
*   Integrating complex third-party SDKs (WebRTC video streaming, AI).
*   Designing relational database schemas for scheduling and user management.
*   Implementing secure authentication flows and protecting API routes.
*   Creating highly interactive, accessible, and performant user interfaces.