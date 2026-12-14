# Welcome to your Lovable project

This project was built with [Lovable](https://lovable.dev).

## Build with Lovable

Open your project in the [Lovable editor](https://lovable.dev) and keep building.

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: connect the project to GitHub and every change made in Lovable is committed straight to your repository.
- **Full ownership**: this code is yours. Push to your repository and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```

## Android prototype

The `android/` directory contains a native Android prototype. Open that directory in Android Studio with JDK 17, Gradle 8.9, and Android SDK 35 installed. Run it on a device, choose a launchable installed app, and grant LikeFlow permission to display over other apps. LikeFlow then opens the chosen app and keeps a draggable floating bubble visible; the ongoing notification can stop the bubble.

This prototype only launches the selected app and displays the bubble. It does not read or automate that app's interface (for example, likes or scrolling). The existing web app remains a local-state demo; cross-app automation would require a separately implemented and explicitly enabled Android accessibility service.

## Built with

- TanStack Start
- TypeScript
- React
- Tailwind CSS
