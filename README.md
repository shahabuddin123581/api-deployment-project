\# 🚀 Advanced API Deployment using AWS (Free Tier)



\## 📌 Project Overview

This project demonstrates how to build and deploy a \*\*serverless API\*\* using AWS with advanced deployment strategies like \*\*Blue-Green Deployment\*\* and \*\*Canary Releases\*\*.



The goal of this project is to achieve \*\*zero-downtime deployment\*\*, minimize risk during updates, and simulate real-world production deployment practices.



\---



\## 🛠️ Technologies Used

\- Amazon API Gateway  

\- AWS Lambda  

\- AWS CLI  



\---



\## ⚙️ Features

\- Serverless API with `/hello` endpoint  

\- Blue-Green Deployment (two environments)  

\- Canary Deployment (gradual traffic shifting)  

\- Zero downtime release  

\- Easy rollback strategy  



\---



\## 🏗️ Architecture




\---



\## 🔄 Deployment Strategy



\### 🔵 Blue-Green Deployment

\- \*\*Blue\*\* → Old stable version (production)  

\- \*\*Green\*\* → New version (staging)  



First, the Green version is tested separately without affecting users.



\---



\### 🧪 Canary Deployment

Traffic is gradually shifted from Blue to Green:



\- 10% → Green  

\- 25% → Green  

\- 50% → Green  

\- 100% → Green  



This ensures safe deployment and minimizes failures.



\---



\## 🚀 How to Run the Project



Since this is a serverless project, there is no local server to start.



\### ✅ Run using CMD:


\---



\## 🧪 Testing



\- Production → Blue/Green (after deployment)  

\- Staging → Green  



Run multiple requests to verify responses.



\---



\## 📁 Project Structure




\---



\## 🏁 Final Outcome



\- Successfully deployed API using AWS  

\- Implemented Blue-Green deployment  

\- Performed Canary rollout (10% → 100%)  

\- Achieved zero downtime deployment  



\---



\## 🧠 Key Learnings



\- How API Gateway connects to Lambda  

\- Difference between Blue-Green and Canary deployment  

\- How to safely release new features  

\- Real-world DevOps deployment strategies  



\---



\## 🔐 Note



Sensitive data such as AWS Access Keys are not included in this project.



\---



\## 💼 Resume Summary



Built a serverless API using AWS API Gateway and Lambda, implementing Blue-Green and Canary deployment strategies to achieve zero-downtime releases and gradual traffic shifting.



\---



\## 🔗 Live API



\---



\## 📢 Future Improvements

\- Add CloudWatch monitoring and alerts  

\- Integrate CI/CD pipeline  

\- Add custom domain using Route 53  



\---

https://sfbk7bfkka.execute-api.ap-south-1.amazonaws.com/production/hello

