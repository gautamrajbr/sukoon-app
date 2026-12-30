<h1>
  <img src="docs/sukoon.svg" width="100%" alt="Sukoon, Hindi for peace of mind. An AI companion for calmer days." />
</h1>

**An AI companion for calmer days.**

Sukoon (सुकून) is a quiet phone app you can open when your head is too full. You sign in, pick a language and start typing. No feed, no streaks, nothing to win.

This is an early version that I'm still building.

| | |
| :-- | :-- |
| **What it is** | A mental wellness app for your phone |
| **Runs on** | Android. The iPhone version isn't set up yet |
| **Languages planned** | Hindi, Tamil and English |
| **Made with** | React Native, Expo, TypeScript and Express |
| **Stage** | Early version, not in any app store |

[Screens](#the-screens) · [What works](#what-works-today) · [How it's made](#how-its-made) · [Design](#the-design) · [Run it](#run-it) · [What's next](#whats-next) · [Please read this](#please-read-this)

## The screens

<img src="docs/sukoon-screens.svg" width="100%" alt="Three Sukoon screens. Sign in, with the words Breathe in peace. Pick a language, with Hindi, Tamil and English. And a mood check, which is coming, with five moods from Struggling to Great." />

1. **Welcome.** The name shows for two seconds, then you land on "Breathe in peace" with a slow leaf video behind it.
2. **Sign in.** One button, with your Google account. There is no long form.
3. **Pick a language.** Hindi, Tamil or English.
4. **The Sanctuary.** This is the chat room. The first message is already there: *"Hello. I'm here for you. Whatever you're carrying today, it's safe to set it down here. How are you feeling right now?"*

## What works today

| Part | Where it is |
| :-- | :-- |
| **Google sign-in** | Built, with Firebase |
| **The chat room** | The screen and the AI link are built, and I'm still joining them up |
| **Hindi, Tamil or English** | You can choose, but replies come in English for now |
| **Mood check** | Designed, not linked in yet |
| **Therapist booking** | Designed with sample data. No real bookings |
| **Saving chats and moods** | The database is planned, but nothing is saved yet |

## How it's made

| Layer | Tools |
| :-- | :-- |
| App | React Native 0.81, Expo 54, TypeScript |
| Moving between screens | React Navigation |
| Remembering choices | Zustand |
| Sign-in | Firebase and Google |
| Server | Node.js and Express |
| AI | Gemini, through Puter |
| Database | Supabase, planned |

**How a message travels**

```mermaid
flowchart LR
  A[You type a message] --> B[Chat screen]
  B --> C[Small hidden web page<br/>served by the Express server]
  C --> D[Puter]
  D --> E[Gemini]
  E --> B
```

The hidden page is there because Puter runs in a browser. Each person uses their own Puter account, so the app doesn't need to carry a shared AI key.

**The server has two addresses**

| Address | What it does |
| :-- | :-- |
| `GET /ai-bridge` | Sends the small web page that talks to the AI |
| `POST /chat` | An older way to ask for a reply. The app doesn't use it now |

**The planned database** has five tables: `users`, `chats`, `mood_logs`, `therapists` and `bookings`. You can read them in [`supabaseSchema.sql`](sukoon/src/backend/supabaseSchema.sql).

**Where things are**

```
sukoon/
  App.tsx                every screen, in order
  src/screens/           Splash, Login, LanguageSelection, Chat, MoodCheck, TherapistBooking
  src/constants/theme.ts colours, type and spacing
  src/store/             what the app remembers while it's open
  src/backend/           database plan
backend/
  server.ts              the Express server
```

## The design

I wanted it to feel like opening a window. Soft paper, sage leaves, thin letters and a lot of empty space.

| Colour | Code | Used for |
| :-- | :-- | :-- |
| Deep leaf | `#4A6741` | Buttons and icons |
| Sage | `#8BA888` | Small dots and soft accents |
| Forest ink | `#2C3E2D` | Headings |
| Warm paper | `#F5F5ED` | Backgrounds |

The typeface is **Manrope**, mostly in its light weight. Moods use weather instead of faces: a leaf, a storm, a cloud, a half-clear sky and the sun.

## Run it

You need Node.js and Android Studio with a phone or emulator. Google sign-in doesn't work inside Expo Go, so this builds the real app.

**1. Start the server**

```bash
git clone https://github.com/gautamrajbr/sukoon-app.git
cd sukoon-app/backend
npm install
npm run build
npm start
```

It runs on port 3000.

**2. Start the app**, in a second terminal, from the `sukoon-app/sukoon` folder:

```bash
npm install
adb reverse tcp:3000 tcp:3000
npm run android
```

The `adb reverse` line lets your phone reach the server on your computer.

**Using your own Firebase project?** Replace `sukoon/google-services.json` and the settings in `sukoon/src/utils/firebase.ts`. Keep private keys in a local `.env` file and never commit it.

**If something goes wrong**

| What you see | Try this |
| :-- | :-- |
| Google sign-in fails | Use the built app, not Expo Go, and check that your app's signing key is added in Firebase |
| The chat never connects | Check that the server is running, then run the `adb reverse` line again |
| `adb` isn't found | Add Android Studio's `platform-tools` folder to your PATH |

## What's next

1. Finish joining the chat to the AI.
2. Reply in the language you picked.
3. Link the mood check into the app.
4. Save chats and moods, only for people who want that.
5. Turn therapist booking from a design into something real.

## Please read this

Sukoon is not a doctor or a therapist, and it can get things wrong. It can't tell when someone is in danger, and it can't call for help.

**If you're in India and need to talk to someone, call Tele MANAS on 14416.** It's free and open day and night. If you or someone else is in danger right now, call **112**. Anywhere else, call your local emergency number.

What you type in the chat goes to an online AI service so it can reply. Please don't share anything you need to keep secret.

---

Made in Calicut by [Gautam Raj B R](https://github.com/gautamrajbr). Say hello at [gautamrajbr@gmail.com](mailto:gautamrajbr@gmail.com).
