<p align="center">
  <img src="images/litspark.png" width="240" alt="LitSpark logo and language-learning mascot" />
</p>

# LitSpark

LitSpark is a mobile app for English learners who want to practice everyday conversations. Learners can work through a guided scenario, try a response in text chat, or speak aloud and hear an AI-generated reply.

**React Native · TypeScript · Expo · Expo Router · NativeWind · AsyncStorage**

## What learners can do

- **Practice speaking.** Record a message, review the transcript, and listen to the reply. Text chat offers another way to practice without a microphone.

  <p align="center">
    <img src="images/speaking.png" width="260" alt="AI conversation screen with microphone and playback controls" />
  </p>

- **Work through 12 conversation modules.** Practice situations such as asking for help or ordering food through multiple-choice, sentence-building, and correction exercises with explanations.

  <p align="center">
    <img src="images/situational-english.png" width="620" alt="Everyday English practice sets and a small-talk question with an explanation" />
  </p>

- **Check reading comprehension.** Choose from four short stories by difficulty and estimated reading time, then take a quiz on what happened.

  <p align="center">
    <img src="images/reading.png" width="520" alt="Reading passage and comprehension quiz displayed on iPad" />
  </p>

- **Track progress.** See speaking time, level, and experience points across sessions on the same device.

## How a voice conversation works

The [conversation screen](app/conversation.tsx) coordinates three requests for each spoken exchange.

1. The app requests microphone access, records audio with Expo AV, and sends the recording to `/api/transcribe`.
2. It displays the transcript and sends the text and selected conversation mode to `/api/chat` for a reply.
3. It sends the reply to `/api/tts` and plays the returned audio.

[Text chat](app/chat.tsx) uses the same chat endpoint and skips both audio requests.

## Code tour

| Area | Implementation |
| --- | --- |
| Guided practice | [Typed lesson data](app/data/modules.ts) defines scenarios, answers, and explanations. A [shared practice screen](app/esl/modules/%5Bid%5D/practice.tsx) loads the selected module by ID. |
| Reading | The [reading screen](app/readingMod.tsx) connects the [story library](app/data/stories.ts) to separate [reader](app/components/StoryReader.tsx) and [quiz](app/components/QuizView.tsx) components. |
| Progress | [ProgressContext](contexts/ProgressContext.tsx) shares progress across screens, calculates level thresholds from speaking time, and saves the results locally with AsyncStorage. |

## Run locally

Install Node.js and npm. For a native build, set up Xcode on macOS for iOS or Android Studio and an Android emulator for Android.

```bash
git clone https://github.com/magi-wuu/LitSpark_App.git
cd LitSpark_App
npm ci
npm run ios
```

For Android, use `npm run android` in the last step.

**Quick walkthrough** — Open **Conversation Basics** and choose **Small Talk** to try a guided exercise. Then open **Reading Practice** and select **The Morning Coffee** to try the reader and quiz.

**Backend dependency** — This repository contains the mobile client. Lessons and stories are bundled with the app. Chat and voice practice require internet access and the separately hosted API at `lsapp-backend.vercel.app`. Voice practice sends recordings to that service for transcription. To use another compatible deployment, update `API_BASE` in both chat screens.
