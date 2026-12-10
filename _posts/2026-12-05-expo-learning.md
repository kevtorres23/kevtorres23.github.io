---
title: Notes of the Expo Tutorial
date: 2026-12-05 02:55:00 -500
categories: [Expo Tutorial]
tags: [react-native, ui, frontend, expo]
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

Up to this point, the `index` screen only shows the text _Edit src/app/index.tsx to edit this screen_. We can start editing the main page as we want!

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

Navigation in Expo consists of its own routing system, Expo Router. The following are some essential points about it:

- The `app` directory contains only routes and their layouts. Any files added to this directory become a screen inside our native app and a page on the web.
- The `src/app/_layout.tsx` file defines shared UI elements such as headers and tab bars so they are consistent between different routes.
- **Index** file names, such as `index.tsx`, match their parent directory and do not add a path segment. For example, `index.tsx` at `src/app` matches the `/` route.
- A route file exports a React component as its default value. It can use either `.js`, `.jsx`, `.ts` or `.tsx` extension.
- Android, iOS, and web share a unified navigation structure.

## Adding a new screen to the stack

In my app, I'll add a new screen named `about.tsx`, which has the only purpose of explaining in a few words what the application does and how.

The following is the code I wrote:

```tsx
import { Text, View, StyleSheet } from "react-native";

export default function About() {
  return (
    <View style={styles.container}>
      <Text style={styles.header}>Sobre la aplicación</Text>
      <Text>
        Esta aplicación fue desarrollada con fines de aprendizaje solamente,
        mientras me encontraba tomando el curso oficial de Expo. También quería
        experimentar un poco con el consumo de APIs de ubicación.
      </Text>
      <Text>
        La API que utilicé se llama "nombre-api". Es gratuita y arroja las
        coordenadas de la ubicación del dispositivo cuando se llama. Utilizo
        esas coordenadas para guardar mi ubicación con un nombre y una
        descripción.
      </Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    alignItems: "center",
    justifyContent: "center",
  },
  header: {
    fontSize: 18,
    fontWeight: "600",
  },
});
```

Now, within the `layout.tsx` file, we update the Stack as it follows:

```ts
import { Stack } from "expo-router";

export default function RootLayout() {
  return (
    <Stack>
      <Stack.Screen name="index" options={{ title: "Inicio" }} />
      <Stack.Screen name="about" options={{ title: "Sobre la app" }} />
    </Stack>
  );
}
```

It's important to notice that the `name` prop must be unique. We can assign a title to it by declaring the property in the `options` object.

### What is a stack?

A **Stack** is a form of navigation in Expo Router where the new tab is open in front of the previous one. In Android, the animation comes from the top, and in iOS, it comes from the right.

The `Stack` component is used to create a navigation in our app based on this form.

## Navigate between screens

We enable navigation across screens in our app by using the `Link` component of Expo Router. I added it in the `index.tsx` file as it follows:

```ts
export default function Index() {
  return (
    <View style={styles.container}>
      <Text>¡Bienvenido a tus trayectos de la semana!</Text>
      <Link href={"/about"}>Conocer más de la app</Link>
    </View>
  );
}
```

In the app, the **Conocer más de la app** text appears as a pressable button that navigates to the `about` screen.

## The "not found" screen

A very common screen in mobile applications is the **Not Found** one, which is a fallback place for when users access a route that doesn't exist. We name the file as `+not-found.tsx` (Expo Router's special name), and place it within the `src/app` directory.

I implemented it as it follows:

```typescript
import { View, StyleSheet } from 'react-native';
import { Link, Stack } from 'expo-router';

export default function NotFoundScreen() {
  return (
    <>
      {/*Custom screen title using the Stack.Screen component*/}
      <Stack.Screen options={{ title: 'Oops! Not Found' }} />
      <View style={styles.container}>
        <Link href="/" style={styles.button}>
          Regresar al Inicio
        </Link>
      </View>
    </>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
  },

  button: {
    fontSize: 20,
    textDecorationLine: 'underline',
    color: 'blue',
  },
});
```

**Nota:** the sign `+` in the file name, indicates that it is a special Expo Router file. We can also create the `+middleware.ts`, for example.

## Add a bottom tab navigator

Something important that this course showed me, is the possibility of adding a subnavigation system to our application. As explained in the previous section, the default navigation form is **Stack**. However, can use a **Tabs** navigation underneath. To do so, we follow these steps:

### Create a `(tabs)` subfolder

In our main `src/app` directory, we create a new direcroty named `(tabs)`. There, we'll do the following:

- Move the other two screens that we already have: `index.tsx` and `about.tsx`.
- Create a new `_layout.tsx` file, which will contain the code for the new Tabs layout.
- Update the outer `_layout.tsx` file to match the new layout.

The second and third bullets are explained in the following sections:

### New `_layout.tsx` file

The `_layout.tsx` file within the new `(tabs)` directory has the following content:

```ts
import { NativeTabs } from "expo-router/native-tabs";

export default function TabLayout() {
  return (
    <NativeTabs tintColor="#0284c7" indicatorColor="rgba(37,41,46,0.2)" rippleColor="rgba(37,41,46,0.3)">
      <NativeTabs.Trigger name="index">
        <NativeTabs.Trigger.Label>Inicio</NativeTabs.Trigger.Label>
        <NativeTabs.Trigger.Icon
          sf={{ default: "house", selected: "house.fill" }}
          md="home"
        />
      </NativeTabs.Trigger>
      <NativeTabs.Trigger name="about">
        <NativeTabs.Trigger.Label>Acerca de</NativeTabs.Trigger.Label>
        <NativeTabs.Trigger.Icon
          sf={{ default: "info.circle", selected: "info.circle.fill" }}
          md="info"
        />
      </NativeTabs.Trigger>
    </NativeTabs>
  );
}
```

The `NativeTabs` component uses the native tab bar on Android and iOS that we commonly see in apps. The icons used in the `NativeTabs.Trigger.Icon` use the icons of each operating system: `sf` is for Android and uses the **Material Symbols** library, and `md` is for iOS and uses the **SF Symbols** library.

## Update the outer layout

The `_layout.tsx` file at the `src/app` directory level must be updated to match the new layout.

```ts
import { Stack } from "expo-router";

export default function RootLayout() {
  return (
    <Stack>
      <Stack.Screen name="(tabs)" options={{headerShown: false}} />
    </Stack>
  );
}
```

We removed the two `Stack.Screen` components and left only one that points to the new `(tabs)` folder.

In summary, the top-level navigation `Stack` navigation will only affect the **Not Found** screen, while the main screens of our app will function with the `Tabs` navigation.
