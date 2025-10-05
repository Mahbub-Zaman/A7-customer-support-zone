# 🎫 CS Ticket System

A **React-based Customer Support Zone** web app built to display and manage customer support tickets. The project replicates a Figma design and includes dynamic features like ticket progress tracking, resolution marking, toast notifications, and full responsiveness.

---

## 🔗 Live Demo

🚀 [Click Here to Try Payoo Now](https://cs-ticket-system-mahbub.netlify.app/)

---

## 📛 App Features

#### 🎫 JSON Data
- Created 10–15 ticket objects with the following properties:
  - `id`, `title`, `description`, `customer`, `priority`, `status`, `createdAt`


#### 🔄 Task Status Section
- Clicking a ticket card:
  - Adds it to the **Task Status** section on the right.
  - Shows an alert or toast notification.
  - Increases the **In Progress** count in the banner.

- Clicking **Complete**:
  - Shows a toast notification
  - Removes the ticket from Task Status
  - Adds it to the **Resolved** list
  - Decreases In Progress count
  - Increases Resolved count
  - Removes ticket from Customer Tickets list


### ✅ Responsiveness
- Fully responsive layout for **mobile, tablet, and desktop** views.



### 🔔 React-Toastify
- Used `react-toastify` to replace browser alerts with sleek toast notifications.

---

## 🛠️ Tech Stack
* **Frontend:** React, CSS (with Tailwind classes)
* **Logic:** JavaScript (with JSX)
* **Build Tool:** Vite
* **Node.js:** Used for managing dependencies and scripts
* **Code Quality:** ESLint for code quality and consistency
* **Icons:** Font Awesome
* **Notifications:** React-Toastify

---

## 📂 Project Structure

```
/your-project
│
├── /public
│   ├── react.svg
│   ├── Service.json                    #Tickets Data
│   ├── support-ticket.png
│   └── vite.svg
│
├── /src
│   ├── /assets                         # Images/icons (e.g., wallet.png)
│   ├── /components                     #All essential File
│   │   ├── Banner.jsx                  #Banner Design
│   │   ├── Customer_Support.jsx        #Ticket Design
│   │   ├── Footer.jsx                  #Footer Design
│   │   ├── Main_part.jsx               #Main body part
│   │   └── Navbar.jsx                  #Navbar Design
│   │
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
│
├── index.html      #Index File
└── README.MD     # Project documentation

```

---

## ⚙️ How It Works

1. **Initial Load**  
   - Ticket data is loaded from a local JSON file.
   - All customer tickets are displayed as cards in a 2-column grid layout.

2. **Selecting a Ticket**  
   - Clicking on a ticket card moves it to the **Task Status** section on the right.
   - A toast notification is shown confirming the action.
   - The **In Progress** count increases.

3. **Task Status Section**  
   - Displays selected ticket titles with a **"Complete"** button.
   - Represents tickets that are currently being worked on.

4. **Marking a Ticket as Complete**  
   - Clicking the **Complete** button:
     - Removes the ticket from Task Status.
     - Adds the ticket to the Resolved List.
     - Updates the counts:  
       ✅ In Progress → decreases  
       ✅ Resolved → increases  
       ✅ Ticket is removed from main ticket list
     - Shows a toast notification for success.

5. **Dynamic Banner Stats**  
   - The banner reflects **real-time updates** in:
     - In Progress count
     - Resolved count

6. **Responsiveness**  
   - The entire layout adapts to **mobile, tablet, and desktop** screen sizes.

7. **User Feedback**  
   - All alerts are replaced with **React-Toastify** for a smoother UI experience.

---
## 📌 Future Improvements

* **New Ticket** Button will be usable(Create New Ticket)

---

## 🔰 Thank You