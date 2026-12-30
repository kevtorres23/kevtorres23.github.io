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

## Consuming the Supabase Client

The **Supabase Client** refers to an API that allows the client to fetch data from the Supabase database. It can be installed through the following command:

`npm install @supabase/supabase-js`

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

## Migrations and RLS Policies

A migration is a file containing code that can be used to perform a specific action in a database. It records a **step of change in a database**. This way, several migration files allow us to rebuild our database structure in chronological order, since their naming convention includes a timestamp, such as: `20261228193500_add_rls_policies.sql`.

The files' timestamp is read by the database engine when the rebuild command is executed, so that the migration files are executed chronologically.

The `supabase db pull <name> --remote` commands writes the current database schema into a file. This is the first command I ran in my terminal, to initalize my migrations folder with an `initial_schema.sql` file.

## Writing RLS policies

**Row Level Security** (RLS) policies are rules that allow us to determine the level of access that the tables in our database have. I learned that they are a crucial aspect of an app or system's overall security, since they strictly define **who** can do **what** through SQL queries with the database data.

### Policies for catalog tables

The catalog tables in my database contain data that can be safely read anonymously. The following is the SQL file I wrote for their RLS policies:

```postgresql
GRANT
SELECT
    ON public.album TO anon,
    authenticated;

GRANT
SELECT
    ON public.track TO anon,
    authenticated;

GRANT
SELECT
    ON public.style TO anon,
    authenticated;

GRANT
SELECT
    ON public.album_style TO anon,
    authenticated;

CREATE POLICY "Anyone can view albums" ON public.album FOR
SELECT
    TO anon,
    authenticated USING (true);

CREATE POLICY "Anyone can view tracks" ON public.track FOR
SELECT
    TO anon,
    authenticated USING (true);

CREATE POLICY "Anyone can view styles" ON public.style FOR
SELECT
    TO anon,
    authenticated USING (true);

CREATE POLICY "Anyone can view album styles" ON public.album_style FOR
SELECT
    TO anon,
    authenticated USING (true);
```

In summary, these policies enable the `albums`, `tracks`, `styles` and `album_styles` tables to be read by both anonymous and authenticated users, since they show essential data of the Synesthesia app.

**Note:** it's important to notice that we start by declaring the GRANT statements.

### Policies for private tables

Private tables contain sensitive data that only authenticated users should be able to see. For example, only a user can see their **own** shipping addresses.

The following code is the RLS policy file for the `shipping_address` table.

```pgsql
GRANT SELECT, INSERT, UPDATE, DELETE ON public.shipping_address
    TO authenticated;

CREATE POLICY "Users can view their own addresses" ON
    public.shipping_address
FOR SELECT TO authenticated
USING (user_id = (SELECT auth.uid()));

-- UPDATE queries use both 'USING' and 'WITH CHECK' statements so that it applies
-- to both current and new rows.
CREATE POLICY "Users can update their own addresses" ON
    public.shipping_address
FOR UPDATE TO authenticated
USING (user_id = (SELECT auth.uid()))
WITH CHECK (user_id = (SELECT auth.uid()));

-- WITH CHECK is for INSERT queries, since USING filters row that already exist.
CREATE POLICY "Users can create their own addresses" ON
    public.shipping_address
FOR INSERT TO authenticated
WITH CHECK (user_id = (SELECT auth.uid()));

CREATE POLICY "Users can delete their own addresses" ON
    public.shipping_address
FOR DELETE TO authenticated
USING (user_id = (SELECT auth.uid()));
```

The `WITH CHECK` statement is especially used is for `INSERT` queries, because it is applied to the new row (the one that the `INSERT` statement created).

Additionally, is a best practice to use both `UPDATE` and `WITH CHECK` queries so that it applies to both the pre- and post-edit row.

## Useful Supabase CLI commands

I'd like to write down the commands that I'll be using frequently so that I can learn them better:

- `supabase link`: Links a hosted database so that the `--remote` flag know what database it should point at. I only need to run it once per computer.
- `supabase db reset`: Deletes all the data of a database and then rebuilds its structure by executing the migration files chronologically.
- `supabase db push`: Applies pending migrations to the local database. Use the `--remote` flag to apply it to the hosted database.
- `supabase migration list`: Shows the repo's migrations files next to the ones that have been applied to the local database. Use the `--remote` flag to list the hosted database ones.

The workflow I'm following is the next one:

1. `migration new`, then write the SQL
2. `db reset` to test it locally
3. Commit the file
4. `db push --remote --dry-run`, then `db push --remote`
5. `migration list --remote` to confirm

It's worth mentioning that the `--dry-run` file shows the migrations that will be applied, without applying them.

**Note:** any change that needs to be done to the database must be specified in a new migration file. I tried to edit a past migration, but then I learned that those migrations have already been applied, so the change wouldn't have any effect.

## Type generation

Since I'm building the application with TypeScript, I'll need the exact types of the table columns, to fetch data and perform queries correctly. I can do so with the following commands:

**From the repo root:**

```
npx supabase gen types typescript | Out-File -Encoding utf8 frontend/src/utils/database.types.ts
```

Windows' Powershell uses UTF-16 by default, but the initial commited file `database.types.ts` uses UTF-8, making it non-readable. That's why I'm specifying to encode it in a UTF-8 format.

Alternatively, I can use a shorter, more straightforward command by declaring it in the `package.json` file:

```
"scripts": {
  "gen:types": "supabase gen types typescript > frontend/src/utils/database.types.ts"
}
```

## Expo SQLite

Expo SQLite is a package that I'm using as an alternative to web-based local storage. In the application, it allows me to save the Zustand state of the cart in a persistent `Storage`, a module that replaces React Native's `Async Storage`.
