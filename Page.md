🪣 S3 Setup & Deployment
🧩 Overview

This project demonstrates how to deploy a React + Vite front-end web application on AWS S3 as a static website.
The website was originally developed as part of CS651 Project 1 (Part 3) and includes the Home, About, Contact, and Sign-In pages.

The deployment process includes:

Building the project locally using npm run build

Uploading the compiled static files (dist/ contents) to AWS S3

Enabling static website hosting and configuring permissions

Verifying deployment using the provided S3 website endpoint URL

⚙️ Step 1 – Build the Project
1. Open the project in your terminal

Run the following commands:

npm install
npm run build

2. Verify the build

After running the command, a folder named dist will appear in your project directory.
This folder contains the static files to be uploaded to S3.

3. Example Project Structure
/project1part-3
 ┣ dist/
 ┣ src/
 ┣ public/
 ┣ package.json
 ┣ vite.config.js


⚠️ Important: Only upload the contents inside the dist/ folder, not the folder itself.

📷 Screenshot: Insert a screenshot of the terminal showing the build command and generated dist folder.

☁️ Step 2 – Create an S3 Bucket

Log in to the AWS Management Console and search for S3.

Click Create bucket.

Enter a unique name (for example: project1-part3-feipei).

Choose your AWS Region (e.g., us-east-1).

Uncheck “Block all public access.”

Click Create bucket.

📷 Screenshot: Insert a screenshot of the S3 bucket creation screen.

📤 Step 3 – Upload Files

Open your newly created bucket.

Click Upload, then select all the files inside the dist/ folder (not the folder itself).

Go to Properties → Static website hosting.

Enable Static website hosting and set:

Index document: index.html

Error document: index.html (important for React Router)

📷 Screenshot: Insert a screenshot showing the uploaded files and static hosting settings.

🔐 Step 4 – Set Bucket Policy

To make your website public, go to Permissions → Bucket Policy and paste the following JSON policy.
Replace project1-part3-feipei with your actual bucket name.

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

📷 Screenshot: Insert a screenshot of the bucket policy editor with the JSON applied.

🌐 Step 5 – Access the Website

Scroll down to the Static website hosting section.

Copy the Website endpoint (for example):

http://project1-part3-feipei.s3-website-us-east-1.amazonaws.com


Open this link in your browser — your React website should now load successfully 🎉

📷 Screenshot: Insert a screenshot of the final running website in the browser.

🧠 Notes & Tips

In your vite.config.js, ensure that relative paths are configured correctly:

export default { base: './' }


Both Index document and Error document must be set to index.html to prevent route refresh errors.

After updating your project, rebuild and re-upload:

npm run build


Upload the new dist contents to S3 again.

If using React Router, use HashRouter or keep Error document as index.html to avoid 404 errors on refresh.

💰 Cost Discussion

AWS S3 static website hosting is part of the Free Tier:

5 GB of storage and 15 GB/month data transfer free for the first 12 months.

After that, cost is typically a few cents per month for small projects.

📷 Screenshot: (Optional) Insert screenshot of AWS billing or Free Tier page.