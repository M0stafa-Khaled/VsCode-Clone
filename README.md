<div align="center">

# VS Code Clone

**A VS Code-style file explorer and code viewer in the browser.**
Open folders, open files in tabs and read the code with syntax highlighting.

[![React](https://img.shields.io/badge/React-18.3-61DAFB?style=for-the-badge&logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-2.2-764ABC?style=for-the-badge&logo=redux&logoColor=white)](https://redux-toolkit.js.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Vite](https://img.shields.io/badge/Vite-5.4-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)

<img src="https://skillicons.dev/icons?i=react,ts,redux,tailwind,vite,vercel" alt="Tech stack icons" />

[**Live demo**](https://vs-code-clone-alpha.vercel.app) · [Features](#-features) · [Tech stack](#-tech-stack) · [Getting started](#-getting-started)

</div>

---

## 📑 Table of contents

- [About](#-about)
- [Features](#-features)
- [Tech stack](#-tech-stack)
- [Project structure](#-project-structure)
- [Getting started](#-getting-started)
- [Scripts](#-scripts)
- [Author](#-author)

## 📖 About

This project recreates the layout of VS Code's explorer and editor area. A sample project tree sits in a resizable side panel. You expand folders, click a file to open it in a tab and read its code with line numbers. It is a viewer, so files are not editable.

I built it to practice recursive components, global state with Redux Toolkit and a layout that behaves like a real editor.

## ✨ Features

| Area | What you get |
| --- | --- |
| 🗂️ **File explorer** | Nested folders that expand and collapse, built with a recursive component |
| 🎨 **File icons** | Icons by file type and folder name, with open and closed folder states |
| 📑 **Tabs** | Open several files, switch between them and close tabs |
| 🖱️ **Context menu** | Right-click the tab bar to close tabs |
| 🌈 **Syntax highlighting** | Code with line numbers in the Atom One Dark theme |
| ↔️ **Resizable panels** | Drag the divider between the explorer and the editor area |

## 🛠️ Tech stack

| Area | Tool | Version |
| --- | --- | --- |
| UI library | React | ^18.3 |
| Language | TypeScript | ^5.5 |
| State | Redux Toolkit + React Redux | ^2.2 / ^9.1 |
| Styling | Tailwind CSS | ^3.4 |
| Layout | react-resizable-panels | ^2.1 |
| Code display | react-syntax-highlighter | ^15.5 |
| IDs | uuid | ^10 |
| Build tool | Vite | ^5.4 |

Versions are the ranges in `package.json`.

## 🗂️ Project structure

```text
src/
├── app/          # Redux store and the fileTree slice
├── components/   # Explorer, tabs, preview, context menu, icons, panels
├── constant/     # File extension to icon map
├── data/         # Sample project tree shown in the explorer
├── interfaces/   # TypeScript types
└── utils/
public/icons/     # File and folder icons
```

## 🚀 Getting started

**Prerequisites:** Node.js 18+ and npm.

```bash
git clone https://github.com/M0stafa-Khaled/VsCode-Clone.git
cd VsCode-Clone
npm install
npm run dev
```

Open the local address Vite prints in the terminal.

## 📜 Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Type-check and build for production |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

## 👤 Author

**Mostafa Khaled** · [@M0stafa-Khaled](https://github.com/M0stafa-Khaled)
