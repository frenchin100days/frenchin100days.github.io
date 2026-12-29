# French in 100 Days

Live website and app: https://frenchin100days.github.io/

A social French-learning website and app in a single `index.html`: blue-white-red design, desktop layout with mobile bottom navigation, stories, learner news, tap-to-listen object cards (French text-to-speech), quizzes, video lessons for Days 1–30 (Day 28 locked; Days 1–27, 29 and 30 unlocked), puzzle, speaking and writing practice, a dictionary robot, word basket, notifications, profile, friends and chat, exams, premium plans design, pull-to-refresh, and bright/dark mode.

## One account, one database — design

The app runs under this website. The website and app share one account and one database design: account, progress, posts, likes, comments, friends, chats, notifications, word basket, completed lessons and exam scores are stored together in a single `localStorage` database (`fi100_db_v1`) in the visitor's browser, so every view of the site/app on that device reads and writes the same data. Account creation and login are local to that browser.

## Honest limitation: GitHub Pages is static only

GitHub Pages serves static files only — there is no server and no shared database. Therefore accounts, posts, chats and progress created here exist only in each visitor's own browser and are **not** visible to other people or other devices. A real multi-user version for public users needs a backend (for example an API with a database, authentication, file/video storage and a payment provider for Premium) connected to this front end. Premium is design only here; no payments are taken.
