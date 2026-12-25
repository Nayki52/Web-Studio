# 💻 WebStudio

A website for a fictional web studio that creates websites, apps and designs for business. The site is in Ukrainian.

🔗 **Live demo:** https://nayki52.github.io/Web-Studio/

## 📸 Screenshots

### Main Page

<img width="800" alt="Main page of WebStudio" src="https://github.com/user-attachments/assets/99d9cbf0-9f7b-4356-b8cb-af528ac0ff65" />

The first screen shows the main idea of the studio, the menu, the contacts and a button to order a service.

---

## ⚙️ Features

### 🧩 Services

<img width="800" alt="Advantages and services" src="https://github.com/user-attachments/assets/70743283-5e60-4b6c-ad36-2bda1d17d36d" />

Shows the advantages of the studio and what it does: **desktop apps, mobile apps and design**.

### 👥 Team

<img width="800" alt="Team section" src="https://github.com/user-attachments/assets/e178c375-ac20-4d5f-afab-ea5abc40ad70" />

Cards with the name, job and social media icons of each team member. The people are examples.

### 📝 Order Window

<img width="800" alt="Order window with a form" src="https://github.com/user-attachments/assets/08cce436-87c5-41b8-a22b-9c9a0d2442d7" />

Press **Замовити послугу** (Order a service) to open a window with a contact form. The window opens and closes with JavaScript.
This is only the design of the form: the data is not sent or saved.

### 🖼️ Portfolio

<img width="800" alt="Portfolio page" src="https://github.com/user-attachments/assets/5a7bb538-ac0b-4358-9528-1fe491055c78" />

A separate page with nine example projects. The cards appear with an animation, and a description slides over the picture when you move the mouse over it.
The category buttons are only a design and do not filter the projects yet.

---

## 🛠️ Technologies

* HTML5
* CSS3 (transitions and hover effects)
* JavaScript
* AOS (scroll animations)
* SVG sprite for icons
* GitHub Pages

## 📂 Project Structure

```text
Web-Studio/
├── css/
│   └── style.css
├── img/
├── js/
│   └── script.js
├── svg/
├── index.html
├── portfolio.html
├── contacts.html
├── sprite.svg
└── README.md
```

The PNG files in the main folder are pictures for the portfolio page. `contacts.html` is empty for now.

## 🚀 How to Run

You only need a **web browser**. The easiest way is to open the [live demo](https://nayki52.github.io/Web-Studio/).

To run it on your computer:

```bash
git clone https://github.com/Nayki52/Web-Studio.git
cd Web-Studio
```

Then open the folder in **VS Code** and start `index.html` with the **Live Server** extension. A local server is needed because some browsers do not show the SVG icons when the file is opened directly.
Internet is needed to load the animations and fonts.

## 👨‍💻 Author

**Nayki52**

Created as an HTML, CSS and JavaScript project for learning and portfolio purposes.
