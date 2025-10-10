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

1. Open the project in your terminal.
2. Run the following commands:
   npm install
   npm run build

3. After running the command, a folder named `dist` will appear in your project directory.  
   This folder contains the static files to be uploaded to S3.

Example Project Structure:

/project1part-3
 ┣ dist/
 ┣ src/
 ┣ public/
 ┣ package.json
 ┣ vite.config.js

⚠️ Important: Only upload the contents inside the `dist/` folder, not the folder itself.

Screenshot: Insert a screenshot of the terminal showing the build command and generated `dist` folder.

---

## ☁️ Step 2 – Create an S3 Bucket

1. Log in to the AWS Management Console and search for S3.  
2. Click Create bucket.  
3. Enter a unique name (for example: project1-part3-feipei).  
4. Choose your AWS Region (e.g., us-east-1).  
5. Uncheck “Block all public access.”  
6. Click Create bucket.

Screenshot: Insert a screenshot of the S3 bucket creation screen.

---

## 📤 Step 3 – Upload Files

1. Open your newly created bucket.  
2. Click Upload, then select all the files inside the `dist/` folder (not the folder itself).  
3. Go to Properties → Static website hosting.  
4. Enable Static website hosting and set:
   - Index document: index.html
   - Error document: index.html (important for React Router)

Screenshot: Insert a screenshot showing the uploaded files and static hosting settings.

---

## 🔐 Step 4 – Set Bucket Policy

To make your website public, go to Permissions → Bucket Policy and paste the following JSON policy.  
Replace `project1-part3-feipei` with your actual bucket name.

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::project1-part3-feipei/*"
    }
  ]
}

Then click Save changes.

Screenshot: Insert a screenshot of the bucket policy editor with the JSON applied.

---

## 🌐 Step 5 – Access the Website

1. Scroll down to the Static website hosting section.  
2. Copy the Website endpoint (for example):

http://project1-part3-feipei.s3-website-us-east-1.amazonaws.com

3. Open this link in your browser — your React website should now load successfully.

Screenshot: Insert a screenshot of the final running website in the browser.

---

## 🧠 Notes & Tips

- In your vite.config.js, ensure that relative paths are configured correctly:
  export default { base: './' }

- Both Index document and Error document must be set to index.html to prevent route refresh errors.
- After updating your project, rebuild and re-upload:
  npm run build
  (then upload the new dist contents to S3)
- If using React Router, use HashRouter or keep Error document as index.html to avoid 404 errors on refresh.

---

## 💰 Cost Discussion

AWS S3 static website hosting is part of the Free Tier:

- 5 GB of storage and 15 GB/month data transfer free for the first 12 months.
- After that, cost is typically a few cents per month for small projects.

Screenshot: (Optional) Insert screenshot of AWS billing or Free Tier page.

---

## 🎥 YouTube Video

Add your YouTube demo link here showing the deployment process:

- Building with npm run build
- S3 bucket setup
- File upload
- Static website hosting configuration
- Final running website

Example Placeholder:
YouTube Demo – Project 1 Part 3 Deployment: https://youtu.be/example-link

---

## ✅ Deliverables Checklist

| Task | Status |
|------|---------|
| npm run build completed | ✅ |
| S3 bucket created | ✅ |
| Static website hosting enabled | ✅ |
| Bucket policy applied | ✅ |
| Website accessible via endpoint | ✅ |
| YouTube demo uploaded | ⬜ (to be added) |

---

## 📸 Suggested Screenshots to Include

1. AWS Console showing S3 bucket creation  
2. Uploaded files list in S3  
3. Static website hosting configuration  
4. Bucket policy JSON  
5. Final working site in browser with endpoint visible  
6. YouTube demo thumbnail  

---

## 🏁 Conclusion
By following these steps, we successfully deployed a React + Vite web application to AWS S3 using static website hosting.  
This approach provides a simple, cost-effective, and scalable way to publish front-end applications for academic or personal projects.
