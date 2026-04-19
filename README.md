# 🧩 Page Builder Pro

## 📌 Project Overview
Page Builder Pro is a dynamic web application that allows users to create and customize a webpage using draggable content blocks such as headers, text, and images.

Users can build their own page interactively and preview or export the final result.

---

## 🚀 Features

- Drag-and-drop block reordering
- Add different content blocks (Header, Text, Image)
- Live editing of content
- Image upload support
- Preview mode (final page view)
- Export page as HTML file
- Persistent data using localStorage

---

## 🎨 UI/UX Design

The UI is designed to be clean and intuitive:

- Sidebar contains block options (Palette)
- Canvas area acts as the working space
- Smooth hover animations and icons improve usability
- Preview mode removes editing UI for a clean final view

---

## 🧱 Component Design

The application is built using modular block types:

- Header Block
- Text Block
- Image Block

Each block is dynamically rendered based on its type.

---

## 🧠 State Management

The application uses a JavaScript array:

```js
let pageBlocks = []