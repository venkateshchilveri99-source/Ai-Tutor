CodeTutor AI
A responsive, static HTML/CSS/JavaScript code-explainer website.
Run it
Extract the ZIP.
Open index.html in a modern browser. For best results, use VS Code Live Server or another local static server.
Paste code, choose a programming language (or Auto detect), choose the explanation language, then click Explain my code.
AI connection
Without an API key, the site uses a small local starter explainer. This is a demo fallback, not a full AI model.
To enable full explanations:
Create a Gemini API key in Google AI Studio.
Open AI settings in CodeTutor AI.
Paste the key, choose a model, and save.
Explain your code.
The browser calls the Gemini API directly. This is suitable for personal local testing only. Do not publish a browser app with a private API key. Anyone who can use the public site may be able to inspect its requests or browser storage. For production, create a small backend (for example Node.js/Express or a serverless function), store the API key in an environment variable on the server, and have the frontend call your backend.
Included
Responsive dark interface
Code input with line numbers and character count
Language selection and basic auto-detection
Explanation language selection
Simple + technical line-by-line explanation prompt
Overall summary, dry run, expected output, errors, viva questions (AI mode)
Recent explanations saved in browser local storage
Copy explanation, sample code, clear editor
AI settings and API-key removal
Limitations
This is a static front-end project; it does not compile or execute user code.
The no-key local fallback uses simple pattern matching and is not a substitute for AI.
AI output and availability depend on the selected provider/model and API access.
Do not paste passwords, private keys, personal data, or confidential source code into an external AI service.