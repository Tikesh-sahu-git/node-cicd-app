# 🚀 Node.js CI/CD Pipeline with Docker & GitHub Actions

A production-ready Node.js application fully automated with Docker and GitHub Actions CI/CD pipeline.
Every push to the `main` branch automatically builds, pushes, and deploys the application to a cloud server via SSH.

---

## 📌 Features

- ✅ Node.js + Express Web Application
- ✅ Modern Responsive UI
- ✅ Dockerized Deployment
- ✅ GitHub Actions CI/CD Automation
- ✅ Automatic Deployment via SSH
- ✅ Cloud Hosting (AWS / VPS)
- ✅ Zero Manual Deployment

---

## 🛠️ Tech Stack

| Technology       | Usage            |
| ---------------- | ---------------- |
| Node.js          | Backend Server   |
| Express.js       | Web Framework    |
| Docker           | Containerization |
| GitHub Actions   | CI/CD Automation |
| Linux (Ubuntu)   | Cloud Server     |
| Nginx (Optional) | Reverse Proxy    |

---

## 📂 Project Structure

---

node-cicd-app/
│
├── public/
│ └── index.html
│
├── server.js
├── package.json
├── Dockerfile
├── .dockerignore
├── README.md
│
└── .github/
└── workflows/
└── deploy.yml

---

## ⚙️ Local Setup

### 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/node-cicd-app.git
cd node-cicd-app
```

### 2️⃣ Install Dependencies

```bash
npm install
```

### 3️⃣ Run Application

```bash
npm start
```

Open in browser:

```
http://localhost:3000
```

---

## 🐳 Docker Setup

### Build Image

```bash
docker build -t node-cicd-app .
```

### Run Container

```bash
docker run -d -p 3000:3000 node-cicd-app
```

---

## 🤖 CI/CD Pipeline Workflow

### 🔄 Automated Deployment Process

1. Push code to `main` branch
2. GitHub Actions triggers workflow
3. Docker image is built
4. Image is pushed to Docker Hub
5. SSH connection to server
6. Latest image is pulled
7. Existing container stopped & removed
8. New container started 🚀

---

## 🔐 GitHub Secrets Configuration

Add the following secrets in:

```
Repository → Settings → Secrets → Actions
```

| Secret Name     | Description                    |
| --------------- | ------------------------------ |
| DOCKER_USERNAME | Docker Hub username            |
| DOCKER_PASSWORD | Docker Hub access token        |
| SERVER_IP       | Cloud server public IP address |
| SERVER_USER     | Server login username          |
| SSH_PRIVATE_KEY | Private SSH key (full content) |

---

## ☁️ Server Setup (Ubuntu)

### Install Docker

```bash
sudo apt update
sudo apt install docker.io -y
sudo systemctl enable docker
sudo systemctl start docker
sudo usermod -aG docker ubuntu
```

Logout and login again.

---

### 🔓 Open Required Ports

| Port | Purpose         |
| ---- | --------------- |
| 22   | SSH Access      |
| 80   | Web Application |
| 3000 | Development     |

---

## 🚀 Deployment

Deployment is fully automated.

Push your changes:

```bash
git add .
git commit -m "update project"
git push origin main
```

GitHub Actions will handle the rest automatically.

---

## 📸 Screenshots

<p align="center">
  <img src="public/image.png" width="700" />
</p>

---

## 👨‍💻 Author

**Tikesh Sahu**

* GitHub: [https://github.com/your-username](https://github.com/your-username)
* LinkedIn: [https://linkedin.com/in/your-profile](https://linkedin.com/in/your-profile)

---

## ⭐ Support

If you like this project, please give it a ⭐ on GitHub.

Happy Coding & DevOps 🚀

```

```
