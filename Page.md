# S3 Setup & Deployment

## Step 1 – Build Project

1. Open the project in terminal.
2. Run the following commands:
```
   npm install
   npm run build
```
3. After running the command, a folder named `dist` will appear in project directory.  

This folder contains the static files to be uploaded to S3.

<img width="800" height="auto" alt="image" src="https://github.com/user-attachments/assets/8f04e4ed-8dda-4634-8a35-bcdaae6c7808" />

## Step 2 – Create an S3 Bucket

1. Log in to the AWS Management Console and creat S3 bucket.   
2. Enter a name.  
3. Uncheck “Block all public access.”  and check acknowledge button.
4. Click Create bucket.

## Step 3 – Upload Files and set

1. Open newly created bucket.  
2. Click Upload, then select all the files inside the `dist/` folder.  
3. Go to Properties → Static website hosting.  
4. Enable Static website hosting and set:
   - Index document: index.html

## Step 4 – Set Bucket Policy

go to Permissions → Bucket Policy and paste the following JSON policy. Replace `websysg9` with actual bucket name.

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::websysg9/*"
    }
  ]
}

Then click Save changes.

## Step 5 – Access the Website

1. Scroll down to the Static website hosting section.  
2. Copy the Website endpoint and open

# Sceen shot
<img width="1914" height="911" alt="image" src="https://github.com/user-attachments/assets/d7fcc1d4-664d-4e2a-8aa5-1a9e58091d3f" />

