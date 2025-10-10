# 🪣 S3 Setup & Deployment

## 🧩 Overview
This project demonstrates how to deploy a **React + Vite** front-end web application on **AWS S3** as a static website.  
The website was originally developed as part of **CS651 Project 1 (Part 3)** and includes the Home, About, Contact, and Sign-In pages.

The deployment process includes:
1. Building the project locally using `npm run build`
2. Uploading the compiled static files (`dist/` contents) to AWS S3
3. Enabling static website hosting and configuring permissions
4. Verifying deployment using the provided S3 website endpoint URL

---

## ⚙️ Step 1 – Build the Project

### 1. Open the project in your terminal
Run the following commands:

```bash
npm install
npm run build
