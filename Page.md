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

<img width="800" height="auto" alt="image" src="https://github.com/user-attachments/assets/08cace25-8b36-4205-ab10-c6d741268cc9" />

<img width="619" height="auto" alt="image" src="https://github.com/user-attachments/assets/ef6e4050-0e0c-4a9a-a727-a6240a4bb235" />


## Step 2 – Create an S3 Bucket

1. Log in to the AWS Management Console and creat S3 bucket.   
2. Enter a name.  
3. Uncheck “Block all public access.”  and check acknowledge button.
4. Click Create bucket.

<img width="1365" height="auto" alt="image" src="https://github.com/user-attachments/assets/ddabf9a2-030f-4b89-9f36-22d9a2a63a20" />

## Step 3 – Upload Files and set

1. Open newly created bucket.  
2. Click Upload, then select all the files inside the `dist/` folder.  
3. Go to Properties → Static website hosting.  
4. Enable Static website hosting and set:
   - Index document: index.html

<img width="1784" height="auto" alt="image" src="https://github.com/user-attachments/assets/7e39ef79-42f4-44e6-b6eb-f335d73ba83d" />

<img width="1751" height="auto" alt="image" src="https://github.com/user-attachments/assets/1212b7d4-1409-42c1-a4e3-a5387a6615d9" />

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

<img width="1757" height="auto" alt="image" src="https://github.com/user-attachments/assets/e7c68c2c-1aaa-4108-8281-f88bc8d850c7" />

## Step 5 – Access the Website

1. Scroll down to the Static website hosting section.  
2. Copy the Website endpoint and open



