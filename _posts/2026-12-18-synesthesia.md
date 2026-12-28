---
title: Synesthesia Documentation
date: 2026-12-05 02:55:00 -500
categories: [Expo Development]
tags: [react-native, ui, frontend, backend, expo, supabase, stripe]
published: true
---

# Introduction

Synesthesia is a fictional ecommerce of music albums that I built to deepen my understanding of mobile development with Expo.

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

## UI Design

I designed the app's UI design in Figma. It has a Tailwind's rose color palette for main elements and the branding itself, and the slate palette is used as neutral colors.

The app's logo is a letter "S" that is placed over a smaller circle. I used a mask to create the illusion that the letter and the circle are a single component. Two smaller shapes are formed with the white space of the logo.

# Backend

I built the app's backend with Supabase. I chose this technology because I find it very straightforward and easy to use when building a backend architecture. In the following sections, I describe in more detail the technical decisions and procedures.

## Table `album`

Artist's LPs and EPs that are hypothetically selled in the Synesthesia app.

### Columns

| Name                     | Type          | Constraints      |
| ------------------------ | ------------- | ---------------- |
| `id`                     | `int8`        | Primary Identity |
| `created_at`             | `timestamptz` |                  |
| `title`                  | `text`        |                  |
| `artist`                 | `text`        |                  |
| `year`                   | `int2`        |                  |
| `description`            | `text`        |                  |
| `price_cents`            | `int2`        |                  |
| `compare_at_price_cents` | `int2`        | Nullable         |
| `genre`                  | `text`        |                  |
| `cover_path`             | `text`        |                  |

## Table `style`

More-detailed musical styles of an artist's LP or EP.

### Columns

| Name         | Type          | Constraints      |
| ------------ | ------------- | ---------------- |
| `id`         | `int8`        | Primary Identity |
| `created_at` | `timestamptz` |                  |
| `name`       | `text`        | Unique           |

## Table `album_style`

Joins albums with different styles.

### Columns

| Name         | Type          | Constraints      |
| ------------ | ------------- | ---------------- |
| `id`         | `int8`        | Primary Identity |
| `created_at` | `timestamptz` |                  |
| `album_id`   | `int8`        |                  |
| `style_id`   | `int8`        |                  |

## Table `profile`

A normal user in Synesthesia.

### Columns

| Name         | Type          | Constraints      |
| ------------ | ------------- | ---------------- |
| `id`         | `int8`        | Primary Identity |
| `created_at` | `timestamptz` |                  |
| `name`       | `text`        |                  |
| `handle`     | `text`        | Unique           |
| `auth_id`    | `uuid`        | Unique           |

## Table `collection`

Represents the albums that have been bought by a user. Joins albums with users in a many-to-many relationship.

### Columns

| Name         | Type          | Constraints      |
| ------------ | ------------- | ---------------- |
| `id`         | `int8`        | Primary Identity |
| `created_at` | `timestamptz` |                  |
| `album_id`   | `int8`        |                  |
| `user_id`    | `int8`        |                  |

## Table `shipping_address`

A destiny address to which a user's purchase will be sent.

### Columns

| Name          | Type          | Constraints      |
| ------------- | ------------- | ---------------- |
| `id`          | `int8`        | Primary Identity |
| `created_at`  | `timestamptz` |                  |
| `name`        | `text`        |                  |
| `line_1`      | `text`        |                  |
| `city`        | `text`        |                  |
| `phone`       | `text`        |                  |
| `user_id`     | `int8`        |                  |
| `region`      | `text`        |                  |
| `postal_code` | `text`        |                  |
| `country`     | `text`        |                  |

## Table `track`

An album's track.

### Columns

| Name               | Type          | Constraints      |
| ------------------ | ------------- | ---------------- |
| `id`               | `int8`        | Primary Identity |
| `created_at`       | `timestamptz` |                  |
| `album_id`         | `int8`        |                  |
| `position`         | `int2`        |                  |
| `title`            | `text`        |                  |
| `duration_seconds` | `int2`        |                  |

## Table `wishlist_item`

An album that a user would potentially buy in the future.

### Columns

| Name         | Type          | Constraints      |
| ------------ | ------------- | ---------------- |
| `id`         | `int8`        | Primary Identity |
| `created_at` | `timestamptz` |                  |
| `user_id`    | `int8`        |                  |
| `album_id`   | `int8`        |                  |
| `format`     | `text`        |                  |

## Table `order_item`

An item in a user's order.

### Columns

| Name               | Type          | Constraints      |
| ------------------ | ------------- | ---------------- |
| `id`               | `int8`        | Primary Identity |
| `created_at`       | `timestamptz` |                  |
| `album_id`         | `int8`        |                  |
| `order_id`         | `int8`        |                  |
| `quantity`         | `int2`        |                  |
| `format`           | `text`        |                  |
| `unit_price_cents` | `int2`        |                  |

## Table `orders`

A user's purchase order.

### Columns

| Name          | Type          | Constraints      |
| ------------- | ------------- | ---------------- |
| `id`          | `int8`        | Primary Identity |
| `created_at`  | `timestamptz` |                  |
| `user_id`     | `int8`        |                  |
| `city`        | `text`        |                  |
| `line_1`      | `text`        |                  |
| `line_2`      | `text`        | Nullable         |
| `region`      | `text`        |                  |
| `postal_code` | `text`        |                  |
| `country`     | `text`        |                  |
| `name`        | `text`        |                  |
| `phone`       | `text`        |                  |
