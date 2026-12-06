---
title: Notes of the Expo Tutorial
date: 2026-12-05 02:55:00 -500
categories: [Expo Tutorial]
tags: [react-native,ui,frontend,expo]
published: true
---

# Introduction
In this entry, I'll be documenting my learning process while taking the [official Expo tutorial](https://docs.expo.dev/tutorial/overview/). This is just a collection of notes that I considered to be important or relevant for the future if I develop Expo projects.

# Project Initialization
In this section, I set up my new Expo app by running the initialization command. I also move the boilerplate code that was generated during the initialization to an `example` directory with the respective command.

## Expo installation / Creation of a new app
To create a new Expo project, we run the following command, which creates a new React Native app.

```bash
npx create-expo-app@latest my-transports
```

`my-transports` is the name that I gave to my new application. I intend it to be a simple notes application where I can write random thoughts, words, or pendings. Now, I just have to navigate to the new folder that was created with the previous command.

```bash
cd my-transports
```

It's important to mention that the initialization command created an Expo project with the **default template**, which has essential boilerplate code and libraries needed to build our app, including Expo Router and Expo UI. This template also allows us to test the application with **Expo Go** in a device.

### Benefits of the **default template**
- Creates a new React Native project with expo package installed
- Includes recommended tools such as Expo CLI
- Includes a tab navigator from Expo Router to provide a basic navigation system
- Automatically configured to run a project on multiple platforms: Android, iOS, and web
- TypeScript configured by default

## Removing the boilerplate code
In the previous section, we initialized our new Expo app. Since we're building this project from scratch, we can get rid of the automatically generated boilerplate code with the following command:

```bash
npm run reset-project
```

This script asks whether to move the files to an `example` directory instead of removing them entirely. We must accept this prompt by pressing Enter.

The script moves the previous files from the src directory (including components, constants, and hooks) and the scripts directory into the example directory.

## Run the app in mobile and web
To run the application, we execute this command:

```bash
npx expo start
```

After running the above command:

- The development server will start, and we'll see a QR code inside the terminal window.
- We can scan that QR code to open the app on the device. On Android, use the Expo Go > Scan QR option. On iOS, use the default camera app.
- To run the web app, we press **W** in the terminal. It will open the web app in the default web browser.

## Editing the index screen
Up to this point, the `index` screen only shows the text *Edit src/app/index.tsx to edit this screen*. We can start editing the main page as we want!

Here, it's important to take a moment to understand that React Native uses core components like `View` and `Text` to build the UI. This is the code of the `index` file:

```ts
import { Text, View, StyleSheet } from "react-native";

export default function Index() {
  return (
    <View style={styles.container}>
      <Text>Edit src/app/index.tsx to edit this screen.</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    alignItems: "center",
    justifyContent: "center",
  },
});
```

Each component has the `styles` prop that receives a JavaScript object, in which we declare the styles for our UI, instead of using CSS, as we would do in the web.

# Navigation
