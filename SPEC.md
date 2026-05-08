# Tiny TODO App with Priorities & Dark Mode

A single-file, browser-based TODO app that lets users manage tasks with priority levels and toggle between light and dark themes. All data is persisted in localStorage — no backend required.

## User stories
- As a user, I want to add a new todo item with a title so that I can track things I need to do.
- As a user, I want to assign a priority (Low, Medium, High) to each todo so that I can distinguish urgent tasks from less important ones.
- As a user, I want to mark a todo as complete so that I can track my progress.
- As a user, I want to delete a todo so that I can remove tasks I no longer need.
- As a user, I want my todos to persist after refreshing the page so that I don't lose my list.
- As a user, I want to toggle between dark mode and light mode so that I can use the app comfortably in different lighting conditions.
- As a user, I want to filter todos by priority or completion status so that I can focus on what matters most.

## Acceptance criteria
- User can type a task title and submit it via a button or pressing Enter; blank submissions are rejected.
- Each todo has a priority selector with exactly three options: Low, Medium, and High; Medium is the default.
- Todos are visually distinguished by priority (e.g., colored badge or border: green=Low, orange=Medium, red=High).
- Clicking a checkbox or 'Complete' button toggles the done state; completed todos display with a strikethrough.
- A 'Delete' button removes the todo from the list and from localStorage immediately.
- All todos (title, priority, completion state) are saved to localStorage and correctly restored on page reload.
- A dark mode toggle button switches the entire UI between a light and dark color scheme; the chosen theme is also persisted in localStorage.
- A filter control (e.g., dropdown or button group) allows filtering by: All, Active, Completed, and each priority level.
- The app runs entirely in a single static HTML file with no external dependencies beyond optional CDN-hosted CSS/fonts.
