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
4. Enable Static website hosting and set index document & error document

<img width="1920" height="auto" alt="image" src="https://github.com/user-attachments/assets/11336884-2c22-43d7-a14a-f537b0111809" />

## Step 4 – Set Bucket Policy

go to Permissions → Bucket Policy and paste the following JSON policy. Replace `websysg9` with actual bucket name.
```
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
```
Then click Save changes.

<img width="1757" height="auto" alt="image" src="https://github.com/user-attachments/assets/e7c68c2c-1aaa-4108-8281-f88bc8d850c7" />

## Step 5 – Access the Website

1. Scroll down to the Static website hosting section.  
2. Copy the Website endpoint and open

## Website Interface

<img width="1920" height="auto" alt="image" src="https://github.com/user-attachments/assets/1ec3433a-f0e6-47ba-a2f9-67c3ebd0f0a9" />

<img width="1916" height="auto" alt="image" src="https://github.com/user-attachments/assets/f10c27d2-d819-4100-9c58-11735d72b242" />

<img width="1917" height="auto" alt="image" src="https://github.com/user-attachments/assets/48371064-3c2a-45b6-b9b1-6ddfdfbd4696" />

<img width="1913" height="auto" alt="image" src="https://github.com/user-attachments/assets/89311937-1da3-4a00-be30-77d83995954c" />

<img width="1920" height="auto" alt="image" src="https://github.com/user-attachments/assets/6a946b30-941b-4583-9d4b-a7678be77dc0" />

<img width="1917" height="auto" alt="image" src="https://github.com/user-attachments/assets/2d301497-05c5-4208-945c-eec18cdda769" />

<img width="1920" height="auto" alt="image" src="https://github.com/user-attachments/assets/850ed0cb-862c-4325-9c9d-772ae394389a" />

<img width="1918" height="auto" alt="image" src="https://github.com/user-attachments/assets/a065eb0b-0300-424b-83b0-13b508043a6f" />


## Mobile Interface

<img width="1039" height="auto" alt="image" src="https://github.com/user-attachments/assets/64398557-9a9f-4759-b4ee-b789fbb27e0e" />

<img width="434" height="auto" alt="image" src="https://github.com/user-attachments/assets/6f891b4f-80de-48dd-a53b-4d49463a6f83" />

<img width="1349" height="auto" alt="image" src="https://github.com/user-attachments/assets/40c23f2e-c535-4701-9690-55082c8296f7" />








