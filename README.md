# Connect AI: LLM-Based Google Workspace Agent
Connect AI is a web-based AI agent that operates your Google Workspace for you. Sign in with Google, type a command in plain English, and the agent carries it out through the Gmail, Google Calendar, and Google Docs APIs.

"Schedule a team meeting for tomorrow at 11 AM"
"Send the weekly report to the manager"
"Summarize my inbox"

This is a final-year project (FYP) at the Department of Information Technology, Faculty of Computing, The Islamia University of Bahawalpur.

 Why Connect AI?

Google Workspace is powerful, but even simple, routine tasks take many clicks, typing, and switching between apps. LLM assistants such as ChatGPT can write content or suggest what to do next, but they are not connected to your real workspace, so you still have to carry out the suggestion yourself.
Connect AI closes that gap. The LLM understands the request, and the backend performs the task using authenticated access to your Google account, so the work gets done instead of just being suggested.

 What It Can Do

Capabilities 
Gmail Send emails, check unread messages, summarize the inbox 
Google Calendar Create and view meetings, reschedule or cancel events, warn about time conflicts 
Google Docs Create, summarize, and edit documents 

Also included:
Secure sign-in** with Google OAuth 2.0 and the option to disconnect your account at any time
Confirmation before sensitive actions** such as sending an email, editing a document, or deleting an item
Task status and confirmation** after every command, with clear error messages when something fails
Activity log and chat history** for accountability and debugging

 Tech Stack
 React.js 
 Python (Flask or FastAPI), LangChain, LangSmith, Pydantic 
 Llama models via Groq Cloud 
 Google OAuth 2.0 
 Gmail API, Google Calendar API, Google Docs API 
 Firebase (user profiles, chat history, logs) 
 Postman, GitHub, Figma, Vercel 









