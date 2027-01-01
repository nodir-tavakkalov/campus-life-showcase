# Campus Life

A university app for Android, iOS and the web: timetable, notes, news, a help feed, lost and found, and chats. Built by a team of two students.

**Status:** in development. The source code is private for now; this repository shows the app. I can give a demo on request.

<p>
  <img src="docs/home.png" width="240" alt="Home screen with today's timetable and notes">
  <img src="docs/cabinet.png" width="240" alt="Student's page with classes, notes and requests">
  <img src="docs/feed.png" width="240" alt="Help feed with student questions">
</p>
<p>
  <img src="docs/news.png" width="240" alt="News with categories">
  <img src="docs/chats.png" width="240" alt="Chat list with unread counters">
  <img src="docs/chat.png" width="240" alt="Conversation between two students">
</p>

All names and messages in the screenshots are made up.

## What it does

- Four roles (guest, student, employee, administrator), enforced by Firestore security rules
- Direct chats with photos, reactions, unread counters, online status and reports
- Timetable with PDF export, and notes with reminders
- News, help feed, lost and found, volunteering requests
- Admin panel: user management, moderation and CSV import
- Russian, Uzbek and English interface

## Built with

Flutter and Dart, Firebase Authentication, Cloud Firestore, Supabase Storage, GitHub Actions. Tests cover the app, the Firestore rules and the compiled web version on local emulators.

We also used the project to learn AI-assisted development with ChatGPT and Claude Code.

## Contact

Nodir Tavakkalov · [Telegram](https://t.me/nodr0909) · nodir.tavakkalov.dev@gmail.com
