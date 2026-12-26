# Task Manager App

An Expo and React Native task manager with due dates, priorities, search, completion filters, and local AsyncStorage persistence.

## Features

- Add, edit, complete, and delete tasks.
- Choose a due date and priority.
- Search tasks and filter completed or pending work.
- Clear completed tasks.
- Keep tasks on the current device between launches.

## Run locally

Install Node.js and npm, then clone the actual repository:

```bash
git clone https://github.com/HarishKarthickS/Task-App-Expo.git
cd Task-App-Expo
npm install
npm start
```

Use the terminal prompts to open the app with Expo Go, an Android emulator, or an iOS simulator on macOS. `npm run web` starts the web target. Native date-picker behavior depends on the target platform.

The project uses Expo SDK 52 and React Native 0.76. Use a compatible Expo Go or development build for this SDK. The date picker and picker are already declared in `package.json` as `@react-native-community/datetimepicker` and `@react-native-picker/picker`; a separate install step is unnecessary.

## Structure

- `app/(tabs)/tasks.tsx` — task-management screen.
- `hooks/useTasks.ts` — task state and AsyncStorage persistence.
- `components/ui/TaskItem.tsx` — task interactions.
- `app/` — Expo Router navigation and supporting screens.

## Checks

```bash
npm run lint
npm test -- --watchAll=false
```

The existing Jest test covers a shared UI component; it does not establish full task-flow coverage. Notification reminders, cloud synchronization, and analytics remain future work.

## Contact and license

[Harish Karthick S](mailto:harish.s@kalvium.community) · [MIT license](LICENSE)
