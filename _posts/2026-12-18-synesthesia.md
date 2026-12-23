---
title: Synesthesia Documentation
date: 2026-12-05 02:55:00 -500
categories: [Expo Development]
tags: [react-native, ui, frontend, backend, expo, supabase, stripe]
published: true
---

# Introduction

Synesthesia is a fictional ecommerce of music albums that I built to deepen my understanding of mobile development with Expo.

# UI/UX Design

The UI/UX design phase of the project was carried out in Figma. It can be accessed through this [link](https://www.figma.com/design/UMT08IUhK0xLM4q1BYZ547/Synesthesia?node-id=66-381&t=FNo6ughTYcUmlV3x-1).

The app's logo is a letter "S" that is placed over a smaller circle. I used a mask to create the illusion that the letter and the circle are a single component. Two smaller shapes are formed with the white space of the logo.

The app's style is dark only. I used the Tailwind CSS' **slate** palette for the screen background. I also used lighter shades as neutral colors for different elements of the UI.

# Frontend

I initialized the app's frontend as usual, entering the command that the official Expo documentation suggests.

```bash
npx create-expo-app@latest frontend
```

Since the main directory in the repo, `synesthesia`, will later have a `backend` folder, I decided to name the app directory as `frontend` to easily distinguish each.

## Navigation layout

The navigation layout of the app follows a **Stack navigation** nested in a main **Tab navigation**. The tab navigation is used to access the main app screens, which are Home, My Cart, and Wished. The stack navigation gives users access to more specific screens, such as Profile, Album Details, Checkout, etc.

To achieve this, I set the following folder layout:

```
└── frontend/
    └── src/
        └── app/
            ├── _index.tsx (A welcome screen)
            ├── _layout.tsx (Stack navigation layout)
            └── (tabs)/
                ├── sample-tab-file.tsx
                ├── _layout.tsx (Tab navigation layout)
                └── home/
                    ├── index.tsx
                    └── _layout.tsx (Stack navigation layout)
```

This way, the main navigation (after the Welcome page) is set up in a **Tab navigation**, with an underlying **Stack navigation** for internal screens of each Tab screen.

# Backend
