# CareerCompass — Assignment 4

CareerCompass is a career guidance website for students. It continues the group's earlier website work and adds AI generated career recommendations, career comparison, an Explore Careers advisor, MongoDB persistence, and learning roadmaps.

## Features

- **Career assessment:** Students submit their answers and receive three personalized career recommendations.
- **Saved results and roadmaps:** Assessment answers and recommendations are stored in MongoDB Atlas. The result and roadmap pages load the saved recommendation by its assessment ID.
- **Career comparison:** Students can compare two to four careers. Gemini returns information about responsibilities, skills, education, tools, entry roles, growth, and suitable interests. The comparison is saved in MongoDB.
- **Explore Careers:** Students can browse career cards, sort them by name, and request three AI career suggestions based on their interests.
- **Shared navigation and footer:** Common site navigation and footer content are rendered across pages.

## AI and API integrations

The server uses Express, the Vercel AI SDK, and Google Gemini. API keys stay on the server in environment variables; browser scripts call the Express endpoints.

| Feature | Endpoint | Purpose |
| --- | --- | --- |
| Assessment | `POST /api/assessment` | Validate submitted answers, request three recommendations, save them, and return the saved ID and results. |
| Results | `GET /api/results/:assessmentId` | Load a saved assessment result for the results and roadmap pages. |
| Compare careers | `POST /api/compare` | Generate a comparison for two to four submitted careers and save the result. |
| Explore advisor | `POST /api/explore-advisor` | Suggest three careers from the student's described interests. |

The assessment and compare API request/response details and recorded prompts are in [API-Related-docs/Assessment-API.md](API-Related-docs/Assessment-API.md). The Explore advisor prompt is defined in `routes/exploreAdvisor.js`.

## Technology

- HTML, CSS, and browser JavaScript
- Node.js and Express
- Google Gemini through `ai` and `@ai-sdk/google`
- MongoDB Atlas through Mongoose

## Run locally

1. Install dependencies with `npm install`.
2. Create a `.env` file in the project root with the required values:

   ```env
   MONGO_URI=your_mongodb_connection_string
   GOOGLE_GENERATIVE_AI_API_KEY=your_google_ai_api_key
   ```

3. Start the app with `npm run dev`.
4. Open `http://localhost:3000`.

Do not commit or share `.env`. MongoDB Atlas network access must allow the machine or deployment to connect.

## Project structure

```text
Assignment3/
├── API-Related-docs/
│   └── Assessment-API.md
├── public/
│   ├── assets/
│   ├── pages/
│   │   ├── assessment.html / .css / .js
│   │   ├── careerresult.html / .css / .js
│   │   ├── comparecareer.html / .css / .js
│   │   ├── explorecareer.html / .css / .js
│   │   └── roadmap.html / .css / .js
│   ├── index.html / index.css / index.js
│   └── formValidation/
├── routes/
│   ├── assessment.js
│   ├── compare.js
│   ├── exploreAdvisor.js
│   └── results.js
├── server.js
├── package.json
└── README.md
```


