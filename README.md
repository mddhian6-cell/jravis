Project: Bengali AI Voice Assistant Web App

একটি আধুনিক AI Voice Assistant তৈরি করো, যা Android ফোনের Chrome বা অন্য কোনো মোবাইল ব্রাউজারে Web App হিসেবে চলবে।

১. Core Features

বাংলা Voice Chat

- সম্পূর্ণ বাংলায় কথা বলতে পারবে।
- ব্যবহারকারীর বাংলা কণ্ঠস্বর শুনে বুঝতে পারবে।
- AI বাংলায় স্বাভাবিক কণ্ঠে উত্তর দেবে।
- Voice input এবং voice output দুটোই থাকবে।
- Text chat-ও থাকবে।

Memory System

- ব্যবহারকারীর গুরুত্বপূর্ণ পছন্দ ও তথ্য মনে রাখতে পারবে।
- আগের কথোপকথনের প্রাসঙ্গিক তথ্য ব্যবহার করতে পারবে।
- Memory সংরক্ষণ ও পরিচালনার ব্যবস্থা থাকবে।

Soul / Personality

- Assistant-এর নিজস্ব নির্ধারিত personality থাকবে।
- ব্যবহারকারীর সঙ্গে স্বাভাবিক ও বন্ধুত্বপূর্ণভাবে কথা বলবে।
- নিজের আচরণ ও উত্তর দেওয়ার ধরন নির্দিষ্ট করা যাবে।

Tasks System

- Task তৈরি, সম্পাদনা ও সম্পন্ন করার সুবিধা থাকবে।
- Reminder এবং To-do list থাকবে।
- নির্দিষ্ট সময়ে কাজের কথা মনে করিয়ে দেওয়ার ব্যবস্থা থাকবে।

২. Mobile Web App Compatibility

- Android Chrome-এ ভালোভাবে চলতে হবে।
- Responsive এবং Mobile-first UI হতে হবে।
- PWA Support থাকতে পারে।
- Microphone permission ব্যবহার করে Voice Chat চালাতে হবে।
- Backend API ব্যবহার করে AI, Memory, Soul এবং Tasks পরিচালনা করতে হবে।

৩. Limitations

নিচের ফিচারগুলো Web App-এর মধ্যে বাস্তবায়ন করবে না:

- Screen Sharing
- অন্য Android App নিয়ন্ত্রণ করা।
- অন্য App-এর স্ক্রিন দেখা বা সরাসরি পরিচালনা করা।
- Background-এ Android System Control।

এই ফিচারগুলো ভবিষ্যতে Native Android App তৈরি করে যুক্ত করার মতোভাবে Architecture ডিজাইন করবে।

৪. Suggested Architecture

- Frontend: HTML, CSS, JavaScript অথবা React
- Backend: Node.js / Python
- AI: LLM API
- Speech-to-Text: Bengali-compatible STT API
- Text-to-Speech: Bengali-compatible TTS API
- Database: Supabase / Firebase
- Memory: Database-based persistent memory
- Tasks: Backend task scheduler এবং notification system

৫. UI Design

- সুন্দর, আধুনিক AI Assistant Interface।
- মাঝখানে বড় Microphone Button।
- Voice Listening এবং Speaking Animation।
- Chat History।
- Memory, Soul ও Tasks-এর জন্য আলাদা Section।
- Dark Mode এবং Light Mode।
- সম্পূর্ণ বাংলা ভাষার UI।

Final Goal

একটি কার্যকর Bengali AI Personal Assistant Web App তৈরি করো, যা Android ফোনের ব্রাউজারে চলবে। প্রথমে Voice Chat, Memory, Soul এবং Tasks সম্পূর্ণ কার্যকর করো। কোড Modular, Secure এবং Future-ready রাখবে, যেন পরবর্তীতে Native Android App-এ Screen Sharing ও App Control যুক্ত করা যায়।

শুধু Demo UI নয়, বাস্তব API Integration সহ Working Application তৈরি করবে।
