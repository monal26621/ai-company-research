# AI Company Research Assistant

A Next.js web application that accepts a company name and displays structured company research details such as industry, headquarters, company overview, key research areas, funding information, recent news, and job opportunities.

## Features

- Enter any company name
- Displays company research in a structured format
- Shows industry and headquarters details
- Shows company overview
- Lists key research areas
- Displays funding and financial performance section
- Displays recent news and job opportunities section
- Clean and responsive user interface
- Built using Next.js and TypeScript

## Technologies Used

- Next.js
- React
- TypeScript
- CSS
- Node.js

## Project Structure

```text
ai-company-research/
│
├── app/
│   ├── api/
│   │   └── research/
│   │       └── route.ts
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
│
├── public/
├── package.json

Steps to Run the Project
1. Clone the repository
git clone https://github.com/monal26621/ai-company-research.git
2. Open the project folder
cd ai-company-research
3. Install dependencies
npm install
4. Start the development server
npm run dev
5. Open the application
Open this URL in your browser:
http://localhost:3000
How to Use
Open the application in the browser.
Enter a company name in the input field.
Click the Research Company button.
The application displays company information including:
Company name
Industry
Headquarters
Company overview
Key research areas
Funding and financial performance
Recent news and job opportunities
Current Status
The application currently uses a demo API response with structured company information. It can be extended by connecting an AI API, company-data API, web-search API, or a RAG pipeline to generate real-time company research summaries.
├── tsconfig.json
├── postcss.config.mjs
└── README.md# ai-company-research
