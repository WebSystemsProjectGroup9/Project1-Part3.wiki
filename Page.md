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

Open the project in your terminal.

Run the following commands:

npm install
npm run build


After building, a folder named dist will appear in your project directory.
This folder contains the static files to be uploaded to S3.

Example Project Structure

/project1part-3
 ┣ dist/
 ┣ src/
 ┣ public/
 ┣ package.json
 ┣ vite.config.js


⚠️ Only upload the contents inside the dist/ folder, not the folder itself.

📷 Screenshot: Insert screenshot of terminal showing npm build and dist folder

☁️ Step 2 – Create an S3 Bucket

Log in to your AWS Management Console → Search for S3.

Click Create bucket.

Enter a unique name (example: project1-part3-feipei).

Choose your AWS Region (e.g., us-east-1).

Uncheck “Block all public access.”

Click Create bucket.

📷 Screenshot: Insert screenshot of S3 bucket creation screen

📤 Step 3 – Upload Files

Open your bucket and click Upload.

Upload all files inside the dist/ folder (not the folder itself).

Once uploaded, go to Properties → Static website hosting.

Enable static website hosting

Set Index document: index.html

Set Error document: index.html (important for React Router)

📷 Screenshot: Insert screenshot showing uploaded files and static hosting settings

🔐 Step 4 – Set Bucket Policy

To make your website public, go to Permissions → Bucket Policy and paste the following JSON policy:
(Replace project1-part3-feipei with your own bucket name.)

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


Click Save changes to apply the policy.

📷 Screenshot: Insert screenshot of bucket policy editor with JSON applied

🌐 Step 5 – Access the Website

Scroll to the Static website hosting section.

Copy the Website endpoint (example below):

http://project1-part3-feipei.s3-website-us-east-1.amazonaws.com


Open this URL in your browser — your website should now load successfully 🎉

📷 Screenshot: Insert screenshot of final running website in browser

🧠 Notes & Tips

In your vite.config.js, ensure relative paths are set correctly:

export default { base: './' }


Both Index document and Error document should be index.html to prevent route refresh issues.

When you update your site:

npm run build


then re-upload the updated dist files to S3.

If you use React Router, make sure the routing mode is compatible with static hosting (e.g., consider HashRouter or keep Error document to index.html).

💰 Cost Discussion

AWS S3 static website hosting is part of the Free Tier:

5 GB of storage and 15 GB/month data transfer free for the first 12 months.

After free tier, cost is typically a few cents per month for small websites.

📷 Screenshot: Optional: Insert screenshot of AWS billing/free tier page

🎥 YouTube Video

🎬 Add your YouTube link here demonstrating:

Build process (npm run build)

S3 bucket setup

File upload

Static website hosting configuration

Final running site

Example placeholder:
[YouTube Demo – Project 1 Part 3 Deployment](https://youtu.be/example-link)