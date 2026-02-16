# Flask & Express CI/CD Deployment

## Architecture
GitHub → Jenkins → AWS EC2 → Flask + Express

## EC2 Setup
- Amazon Linux 2
- Ports 22, 80, 8080 opened
- Flask runs on 5000
- Express runs on 3000

## Jenkins Setup
- Jenkins installed on EC2
- Webhook configured from GitHub
- Jenkins pipeline listens to /github-webhook/

## CI/CD Flow
1. Developer pushes code to GitHub
2. GitHub webhook triggers Jenkins
3. Jenkins pulls code
4. Jenkins builds and deploys to EC2
5. Flask & Express restart
6. Application becomes live

## URLs
Flask: http://13.203.80.90:5000  
Express: http://13.203.80.90:3000  
Jenkins: http://13.203.80.90:8080
