# Trip Splitter

> **A lightweight, production‑ready React + Redux Toolkit application built with strict TypeScript**

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Key Features](#key-features)
3. [Architecture & Design Decisions](#architecture--design-decisions)
4. [Folder Structure](#folder-structure)
5. [Installation & Quick Start](#installation--quick-start)
6. [Scripts Reference](#scripts-reference)
7. [State Management & Persistence](#state-management--persistence)
8. [Business Logic Layer (OOP)](#business-logic-layer-oop)
9. [Testing Strategy](#testing-strategy)
10. [Workflow Diagram](#workflow-diagram)
11. [Contribution Guidelines](#contribution-guidelines)
12. [License](#license)
13. [FAQ & Troubleshooting](#faq--troubleshooting)

---

## Project Overview

Trip Splitter is a **single‑page web application** that helps groups of friends, families, or colleagues keep track of shared travel expenses and settle debts in an intuitive, zero‑surprise way. The app is deliberately **framework‑light**: it relies only on React, Redux Toolkit, Vite, and a small set of custom utility classes written in **strict TypeScript**. No external UI libraries (e.g., Material‑UI, Ant Design) are used; all styling is handcrafted with CSS modules to keep the bundle size small and the learning curve shallow.

The core problem the app solves is the classic “who owes what” scenario that appears on any group trip. It supports:

- Dynamic addition and removal of participants (referred to as *friends* in the UI).
- Flexible expense entry, allowing equal splits, exact splits, and percentage‑based splits.
- Automatic handling of **leftover paise** when integer arithmetic cannot divide evenly, ensuring the total balance always sums to zero.
- Real‑time preview of split results and a **settlement planner** that suggests the minimal set of transactions required to clear all debts.
- Persistence via **localStorage**, so a user can close the browser and return later without losing data.

All of these features are covered by a comprehensive test suite that runs with Vitest and React Testing Library, providing regression safety as the code evolves.

---

## Key Features

| Feature | Description |
|---|---|
| **Dynamic Trip Name** | Users can set a custom trip name at any time; the name is stored in Redux state and persisted. |
| **Friend Management** | Add, rename, and remove friends. The UI prevents removal of a friend who is referenced in an existing expense. |
| **Expense Entry** | Supports three split modes: **Equal**, **Exact**, and **Percent**. Validation ensures amounts add up correctly. |
| **Leftover Paise Distribution** | When splitting integer paise, any remainder is allocated round‑robin to participants to keep the ledger balanced. |
| **Live Split Preview** | As the user edits an expense, a preview pane updates instantly showing each participant’s share. |
| **Settlement Planner** | Computes the minimal number of transactions needed to settle balances using a greedy algorithm. |
| **State Persistence** | Saves `tripName`, `members`, and `expenses` to `localStorage` on every change. |
| **Comprehensive Tests** | > 100 unit tests covering logic, reducers, UI flows, edge cases, and integration with localStorage. |
| **Production Build** | Vite creates a ~320 KB JavaScript bundle, ready for static hosting. |

---

## Architecture & Design Decisions

### 1. Strict TypeScript Everywhere
The project enables **`strict`**, **`noImplicitAny`**, and **`noUnusedParameters`** in `tsconfig.json`. All modules are typed, which eliminates a whole class of runtime errors and enables IDE auto‑completion.

### 2. Redux Toolkit for Global State
We store the three primary slices of data – **trip name**, **members**, and **expenses** – in a single Redux store (`src/store/tripSlice.ts`). Redux Toolkit’s `createSlice` provides type‑safe reducers and action creators, while `configureStore` adds built‑in middleware for immutability checks.

### 3. Pure OOP Business Logic Layer
All domain‑specific algorithms live under `src/logic/` and are implemented as **plain TypeScript classes**:

- `MoneyParser` / `MoneyFormatter` handle integer paise conversion.
- `SplitStrategyFactory` creates a concrete split strategy (`EqualSplitStrategy`, `ExactSplitStrategy`, `PercentSplitStrategy`).
- `BalanceCalculator` aggregates per‑member balances.
- `SettlementPlanner` computes the minimal transaction set.
- Validation classes (`AmountValidator`, `PercentSplitValidator`, etc.) enforce input constraints before data reaches the store.

By separating concerns, we keep React components **purely presentational** and easy to test.

### 4. LocalStorage Provider
A thin wrapper (`BrowserStorageProvider`) implements the `StorageProvider` interface required by Redux Toolkit’s `subscribe` hook. It writes the entire slice to `localStorage` on each mutation, and rehydrates the store on app startup. This approach retains Redux’s functional purity while providing durable persistence.

### 5. No Backend / Server‑Side Code
All data lives in the browser. This design eliminates CORS, authentication, and deployment complexity, making the app ideal for quick personal use or static‑site hosting (GitHub Pages, Netlify, Vercel).

---

## Folder Structure
