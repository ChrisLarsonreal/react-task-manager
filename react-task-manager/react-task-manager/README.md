# 📝 React Task Manager

A simple task manager app built with React functional components and Hooks. Users can add, delete, and mark tasks as complete. Tasks are saved in local storage for persistence.

## 🚀 Features

- Add new tasks
- Mark tasks as complete/incomplete
- Delete tasks
- Persist tasks using `localStorage`
- Auto-focus input field on load
- Filter tasks by completed, incomplete, or all

## 🧰 Technologies

- React
- JavaScript (ES6+)
- CSS

## Hooks Usage
- `useState` — Manages the task list and input field state
- `useEffect` — Syncs tasks to `localStorage` and loads them on app start
- `useRef` — Automatically focuses the input field when the component mounts
- Optional: `useReducer` — Could be used for more complex state management

## 📦 Setup Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/react-task-manager.git
   cd react-task-manager
