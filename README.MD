# PrepPal – AI Study Planner

## About the Project
PrepPal is a straightforward web application aimed at users who want to create personalized study plans. PrepPal allows a user to paste in their study material and enter the number of days they would like to study. After the user has entered the study material and number of days to study, the application uses AI to break the material down into a personalized study schedule that is delivered in a clear, day-by-day format.

This project provides an example of the different ways AI can be leveraged for an application, including Prompting, Retrieval-Augmented Generation (RAG), Structured Output, and Function Calling. It showcases how all of the abstract concepts can be used to build a meaningful tool that a person can use to build a study plan.

## Features

- **Direct Input:** Users can paste their study material directly into the website.
- **Custom Study Duration:** Users specify the number of days over which they want to complete their study.
- **AI-Generated Plans:** The AI processes the input content and produces a tailored study plan divided by day.
- **Clear and Structured Presentation:** The study plan is displayed in an easy-to-understand, day-wise format.
- **User-Friendly Interface:** The frontend offers a simple and lightweight user experience.

## Tech Stack

### Frontend
- React.js  
- Tailwind CSS  

### Backend
- Node.js  
- Express.js  
- Gemini API  
- dotenv

### Deployment
- Vercel (Frontend)  
- Render (Backend)

## How the Four AI Concepts Are Applied

### Prompting

The backend contains a prompt structure designed to lead the AI to accurately analyze the user's input and allocate the content evenly, based on the number of study days specified in the prompt. The backend prompt serves as an instruction set so that the AI understands what it needs to do.

### Retrieval-Augmented Generation (RAG)

The included study content provided by the user acts as the source of knowledge for the AI. The AI "retrieves" the relevant parts of this content to formulate the study plan similar to the RAG model -  in which the generated study plan is based on specific content.

### Structured Output

The AI is instructed to return the study plan as structured data. Structured output allows the front-end to present a study plan in a friendly way.

### Function Calling

Function calling is used on the backend to define the expected output schema for the AI. This permits the AI's output to stay strictly in the required format based on the user's input in the application allowing for efficient display of the study plan.
