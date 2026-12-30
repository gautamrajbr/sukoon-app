<h1>
  <img src="docs/sukoon.svg" width="100%" alt="Sukoon, Hindi for peace of mind. An AI companion for calmer days." />
</h1>

**An AI companion for calmer days.**

Sukoon (सुकून) is a quiet phone app you can open when your head is too full. You sign in, pick a language and start typing. No feed, no streaks, nothing to win.

This is an early version that I'm still building.

## What's inside

| | Where it is today |
| :-- | :-- |
| **Google sign-in** | Built, with Firebase |
| **A calm chat room** | The screen and the AI link are built, and I'm still joining them up |
| **Hindi, Tamil or English** | You can choose, but replies come in English for now |
| **Mood check** | Five moods, from Struggling to Great. Designed, not linked in yet |
| **Therapist booking** | Designed with sample data. No real bookings |

## How it's made

- **App:** React Native and Expo, in TypeScript
- **Server:** Node.js and Express
- **AI:** Gemini, through Puter
- **Sign-in:** Firebase
- **Database:** a Supabase schema is ready for when chats and moods get saved

The look comes from sage leaves, soft paper and a lot of empty space. The colours, type and spacing live in [`theme.ts`](sukoon/src/constants/theme.ts).

## Run it

You need Node.js and Android Studio with a phone or emulator. Google sign-in doesn't work inside Expo Go, so this builds the real app.

Start the server:

```bash
git clone https://github.com/gautamrajbr/sukoon-app.git
cd sukoon-app/backend
npm install
npm run build
npm start
```

Then, in a second terminal, start the app from the `sukoon-app/sukoon` folder:

```bash
npm install
adb reverse tcp:3000 tcp:3000
npm run android
```

Keep your own keys in a local `.env` file and never commit it.

## Please read this

Sukoon is not a doctor or a therapist, and it can get things wrong. It can't tell when someone is in danger, and it can't call for help.

**If you're in India and need to talk to someone, call Tele MANAS on 14416.** It's free and open day and night. If you or someone else is in danger right now, call **112**. Anywhere else, call your local emergency number.

What you type in the chat goes to an online AI service so it can reply. Please don't share anything you need to keep secret.

---

Made in Calicut by [Gautam Raj B R](https://github.com/gautamrajbr). Say hello at [gautamrajbr@gmail.com](mailto:gautamrajbr@gmail.com).
