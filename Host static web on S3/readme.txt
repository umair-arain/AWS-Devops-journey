🧊 Static Portfolio Hosting on AWS S3 — My Notes
📌 Objective

Host my personal portfolio (index.html) on AWS S3 using Static Website Hosting.

✔ Steps I Followed
1️⃣ Create an S3 Bucket

Name: umair-portfolio

Region: eu-north-1

Uncheck Block All Public Access

Confirm settings

2️⃣ Upload Website Files

Upload index.html

(Optional) Add CSS/JS files

Ensure files are publicly accessible

3️⃣ Set Bucket Policy

Policy used:

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::umair-portfolio/*"
    }
  ]
}

4️⃣ Enable Static Website Hosting

Open Properties → Static Website Hosting

Enable

Set Index Document: index.html

Save

5️⃣ Access Website URL

AWS provides a link like:

http://umair-portfolio.s3-website.eu-north-1.amazonaws.com


Open it — website LIVE 🎉

📚 What I Learned

How public access works in AWS

How to write S3 bucket policies

How static websites load without a backend

Hosting a portfolio in minutes

S3 can replace free hosting services like Netlify, GitHub Pages, etc.

🚀 Next Steps