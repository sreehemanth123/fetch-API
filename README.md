# Task 7: Fetch and Display Data from a Public API Using Fetch API

## 📌 Objective
The goal of this task is to use **JavaScript Fetch API** to fetch user data from a public API and display it on a webpage.  
This helps in understanding **asynchronous JavaScript, APIs, JSON parsing, error handling, and DOM manipulation**.

---

## 🛠️ Tools & Technologies
- HTML
- CSS
- JavaScript (Fetch API)
- Browser (Chrome/Edge/Firefox)
- VS Code

---

## 📂 Project Structure
/fetch-api-task
│── index.html # Main HTML file
│── style.css # Styles for the webpage
│── script.js # JavaScript Fetch logic
│── README.md # Project documentation

yaml
Copy code

---

## 🚀 Features
- Fetches user data from `https://jsonplaceholder.typicode.com/users`.
- Displays:
  - User name
  - Email
  - Address (street & city)
- Handles **loading state**.
- Handles **errors** (e.g., network issues).
- **Reload button** to re-fetch data.

---

## 🖼️ Demo Workflow
1. Open the webpage → Data loads automatically.
2. If fetch fails → Error message is displayed.
3. Click **Reload Data** button → Data is fetched again.

---

## 📖 How to Run
1. Clone or download this project.
2. Open `index.html` in your browser.
3. Ensure you have internet (API requires network).
4. Try disabling internet to test error handling.

---

## 📚 Learning Outcomes
- How to use the **Fetch API** in JavaScript.
- Parsing **JSON** data.
- Displaying API data dynamically on a webpage.
- Handling **errors** gracefully.
- DOM manipulation and styling with CSS.

---

## 🔮 Future Enhancements
- Add a **search bar** to filter users by name/email.
- Add **pagination** for large data sets.
- Show **loading spinner** instead of text.
