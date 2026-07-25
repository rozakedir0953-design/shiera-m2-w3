# My Todolist

A clean, responsive, and modern web-based Todo List application. This project features an intuitive task management interface along with a dynamic theme-switching capability to toggle between light and dark modes.

## 🚀 Features

- Task Management: Easily add, view, and organize your daily todo items.
- Dynamic Theme Toggle: Smoothly switch between visual themes (light/dark mode) using the dedicated theme button.
- Responsive Architecture: Built with semantic HTML5 markup and structured CSS classes (todo-wrapper, todo-card) ensuring it adapts beautifully across mobile, tablet, and desktop viewports.

## 📁 Project Structure

The codebase is organized into three core files:
- index.html: Contains the structural skeleton, featuring a containerized layout with header sections, dynamic placeholder elements, and specific containers for rendering list items.
- style.css: Houses the layout styling, branding rules, and animations for elements like the dynamic header background (header-bg).
- jav.js: Provides the client-side logic handling dynamic DOM rendering, event listeners for new inputs, and theme-toggle states.

## 🛠️ Code Architecture

The layout is wrapped entirely within a centralized component tree to manage visual layout hierarchy effectively:
- <div class="header-bg">: Provides the backdrop layout block for the application header.
- <div class="todo-wrapper">: The primary viewport wrapper container.
- <header class="todo-header">: Encapsulates the core branding header (<h1>TODO</h1>) alongside the theme-toggle button controller.
- <div class="todo-input-container">: Holds the interactive input elements alongside visual item markers (circle-placeholder).
- <div class="todo-card">: The container card housing the final dynamic todo-list stack wrapper.
