# DevOps Demo App 🚀

A simple **Flask web app** deployed using **GitLab CI/CD, Docker, and AWS ECS**.

## Steps to Run Locally

```bash
# Clone the repo
git clone https://gitlab.com/your-username/devops-demo-app.git
cd devops-demo-app

# Build and run
docker build -t flask-app .
docker run -p 5000:5000 flask-app
```
