Web Based Interview System

A full-stack online technical interview platform that combines video calls, real-time chat, collaborative coding, and code execution in a single web application.

Features:
Secure authentication and role-based access (Interviewer/Candidate)
Real-time collaborative code editor using Monaco Editor 
Live video communication with Stream Video SDK 
Integrated text chat with Stream Chat SDK 
Multi-language code execution 
Interview session creation and secure invitation links 
Real-time code synchronization using Socket.IO 
Background job processing with Inngest

Tech Stack: 
Frontend: 
React.js, Vite, Monaco Editor 
Backend: Node.js, Express.js 
Database: MongoDB Atlas 
Authentication: Clerk, JWT 
Real-Time Communication: Socket.IO, Stream SDK 
Background Jobs: Inngest 
User Roles- 
Interviewer Create and manage interview sessions --> Share invitation links --> Monitor candidate code and execution results 
Candidate Join interviews through invitation links --> Write and execute code --> Communicate through video and chat 
Performance Highlights:
API Response Time: ~180–210ms 
Code Sync Latency: ~120ms 
Code Execution Time: ~0.8–1.2s 
Video Call Setup: ~3.5s 
Future Enhancements:
AI-based candidate evaluation, Docker-based secure code execution, Interview recording and playback, Multi-panel interview support, Performance analytics dashboard
