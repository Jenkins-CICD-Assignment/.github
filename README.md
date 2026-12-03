# Jenkins CI/CD Pipeline: Full-Stack Flask Backend & Express Frontend on AWS EC2

**Author:** Mohammed Tauseef Asif Shaikh  
**GitHub Repositories:**
- **Flask Backend Repository:** https://github.com
- **Express Frontend Repository:** https://github.com

---

## 1. Deployed Architecture

```text
+--------------------+      git push       +-----------------------------------+

| Developer (VS Code)| ------------------> | GitHub Repositories               |
+--------------------+                     | - flask-backend-jenkins-cicd      |

                                           | - express-frontend-jenkins-cicd   |
                                           +-----------------+-----------------+
                                                             |
                                           GitHub Webhook (POST /github-webhook/)
                                                             v
+------------------------------------------------------------------------------+

| AWS EC2 Instance (Ubuntu 24.04 LTS, t3.small, ap-south-1)                    |
|                                                                              |
|  +------------------------------------------------------------------------+  |
|  | Jenkins CI/CD Server (Port 8080, Java 21)                              |  |
|  |  - Pipeline 1: flask-backend-pipeline (Checkout -> Pip -> Pytest -> PM2)  |
|  |  - Pipeline 2: express-frontend-pipeline (Checkout -> NPM -> Test -> PM2) |
|  +-----------------------------------+------------------------------------+  |
|                                      | pm2 restart --update-env              |
|                                      v                                       |
|  +-----------------------------------+------------------------------------+  |
|  | PM2 Process Manager (user: jenkins)                                    |  |
|  |  - express-frontend  ---> Port 3000 (Serves Web UI & Form)             |  |
|  |  - flask-backend     ---> Port 5000 (REST API /api/submit)             |  |
|  +------------------------------------------------------------------------+  |
+------------------------------------------------------------------------------+
```

---

## 2. Part 1: EC2 Provisioning & Manual Application Setup
1. Launched an Ubuntu 24.04 LTS EC2 instance (`t3.small`) in `ap-south-1` with Security Group inbound rules allowing ports `22` (SSH), `3000` (Express), `5000` (Flask), and `8080` (Jenkins).
2. Installed runtime and CI/CD tools: `git`, `python3-pip`, `python3-venv`, `nodejs`, `npm`, `pm2`, and `openjdk-21-jre-headless`.
3. Cloned both repositories into `/opt/apps`, created a Python virtual environment for Flask (`pip install -r requirements.txt`), installed Node dependencies for Express (`npm install`), and started both services via **PM2** (`pm2 start` + `pm2 save`).

---

## 3. Part 2: Jenkins CI/CD Pipelines & GitHub Webhooks
1. Installed **Jenkins** on port `8080`, unlocked the admin console, and installed suggested plugins (`Git`, `Pipeline`) along with the `NodeJS` plugin.
2. Created two Declarative Pipeline jobs using **Pipeline script from SCM**:
   - **`flask-backend-pipeline`**: Pulls `flask-backend-jenkins-cicd`, installs Python packages in `venv`, runs automated unit tests via `pytest -v`, and restarts `flask-backend` via PM2 with updated `APP_VERSION`.
   - **`express-frontend-pipeline`**: Pulls `express-frontend-jenkins-cicd`, runs `npm install`, runs syntax/smoke checks (`npm test`), and restarts `express-frontend` via PM2 with updated `APP_VERSION`.
3. Configured GitHub Webhooks (`http://<EC2_PUBLIC_IP>:8080/github-webhook/`, Content-Type: `application/json`) on both repositories with **GitHub hook trigger for GITScm polling** enabled so every `git push` automatically deploys the updated version.
