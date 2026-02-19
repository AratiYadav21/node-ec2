# 📋 Node.js Task Dashboard — CI/CD with Jenkins

A real-time collaborative task management application built using **Node.js**, **Express**, **Socket.io**, **Sequelize**, and **SQLite**, with fully automated CI/CD using **Jenkins + PM2 + Nginx** on an Ubuntu EC2 instance.

> 🚀 Once configured, every `git push` automatically deploys your app!

---

## 🔄 How the System Works

```
Developer pushes code to GitHub
        ↓
GitHub Webhook triggers Jenkins
        ↓
Jenkins pulls latest code
        ↓
Jenkins deploys code to /var/www/html
        ↓
Dependencies installed (npm install)
        ↓
PM2 restarts the Node.js app
        ↓
Nginx serves the app on port 80
```

- ✅ Server setup is done **once**
- ✅ Deployments are **fully automatic**

---

## 🛠️ One-Time EC2 Server Setup

> Run these steps **ONLY ONCE** after creating your Ubuntu EC2 instance.

### Step 1 — Update the System

```bash
sudo apt update && sudo apt upgrade -y
```

### Step 2 — Install Java (Required for Jenkins)

```bash
sudo apt install openjdk-17-jdk -y
java -version
```

### Step 3 — Install Jenkins

```bash
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee \
  /usr/share/keyrings/jenkins-keyring.asc > /dev/null

echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt update
sudo apt install jenkins -y

sudo systemctl start jenkins
sudo systemctl enable jenkins
```

Get Jenkins initial password:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Open Jenkins in your browser:

```
http://<EC2_PUBLIC_IP>:8080
```

### Step 4 — Install Node.js 20 & PM2

```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs

node -v
npm -v

sudo npm install -g pm2
```

### Step 5 — Install and Enable Nginx

```bash
sudo apt install nginx -y
sudo systemctl start nginx
sudo systemctl enable nginx
```

### Step 6 — Create App Directory

> 📌 Jenkins must own this folder to deploy files safely.

```bash
sudo mkdir -p /var/www/html
sudo chown -R jenkins:jenkins /var/www/html
```

### Step 7 — Allow Jenkins Limited Sudo Access (Safe Way)

> ❌ Do **NOT** use `NOPASSWD: ALL`
> ✅ Allow only the required commands

```bash
sudo visudo -f /etc/sudoers.d/jenkins
```

Paste the following:

```
jenkins ALL=(ALL) NOPASSWD: /usr/bin/find, /bin/cp, /usr/bin/cp, /bin/chown, /usr/bin/chmod
```

Save and exit.

### Step 8 — Configure Nginx Reverse Proxy (Port 80 → 3000)

```bash
sudo nano /etc/nginx/sites-available/default
```

Replace everything with:

```nginx
server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        proxy_cache_bypass $http_upgrade;
    }
}
```

Apply the config:

```bash
sudo nginx -t
sudo systemctl restart nginx
```

### Step 9 — Setup PM2 Auto-Start (System Reboot Safe)

```bash
sudo env PATH=$PATH:/usr/bin pm2 startup systemd -u jenkins --hp /var/lib/jenkins
```

---

## 🗄️ SQLite Database Setup

> ⚠️ **CRITICAL — ONE TIME SETUP**
> SQLite database is **NOT** stored in GitHub — it **must** exist on the server.
> Skipping this step will cause a `SQLITE_CANTOPEN` error ❌

```bash
sudo -i
cd /var/www/html
touch database.sqlite
chown jenkins:jenkins database.sqlite
chmod 664 database.sqlite
exit
```

---

## ⚙️ Environment Variables (.env)

```bash
cd /var/www/html
nano .env
```

Example `.env`:

```env
PORT=3000
NODE_ENV=production
```

---

## 🖥️ Jenkins Pipeline Job Setup

1. Open Jenkins → **New Item**
2. **Name:** `TaskDashboard`
3. **Type:** Pipeline
4. **Build Triggers:** ✅ GitHub hook trigger for GITScm polling
5. **Pipeline:**
   - Definition: `Pipeline script from SCM`
   - SCM: `Git`
   - Repo URL: `https://github.com/yashkale402/Node_Js_Application.git`
   - Branch: `*/main`
   - Script Path: `Jenkinsfile`
6. Click **Save → Build Now**

---

## 🔗 GitHub Webhook Setup

Go to: **GitHub Repo → Settings → Webhooks → Add Webhook**

| Field | Value |
|---|---|
| Payload URL | `http://<EC2_IP>:8080/github-webhook/` |
| Content Type | `application/json` |
| Events | Push events |

---

## 🚀 Daily Deployment Workflow

```bash
git add .
git commit -m "new feature"
git push origin main
```

🎉 Jenkins automatically deploys your app!

---

## 📁 Project Structure

```
NodeJs-Application/
├── server.js
├── package.json
├── ecosystem.config.js
├── Jenkinsfile
├── database.sqlite      # created on server (not in Git)
├── public/
├── src/
│   ├── config/
│   ├── controllers/
│   ├── models/
│   └── routes/
└── views/
```

---

## 🔧 Troubleshooting

| Issue | Fix |
|---|---|
| `SQLITE_CANTOPEN` | Create `database.sqlite` + fix ownership |
| PM2 keeps restarting | DB or permission issue |
| App not on port 80 | Check Nginx status |
| Jenkins build fails | Check console output |
| Webhook not firing | Check GitHub deliveries |
| Works once, breaks after deploy | Jenkins overwrote permissions |

Fix permissions anytime with:

```bash
sudo chown -R jenkins:jenkins /var/www/html
```

---

## 🔒 EC2 Security Group Rules

| Type | Port |
|---|---|
| HTTP | 80 |
| Jenkins | 8080 |
| SSH | 22 |

---

## 🧠 Final Notes

- 🗃️ SQLite is fine for **demos & learning**
- 🏭 For production, prefer **MySQL** or **PostgreSQL**
- 🔐 Always **separate code and data**
- ⚙️ **Permissions matter more than code** in DevOps

---

## ✅ Result

| Feature | Status |
|---|---|
| Fully automated CI/CD | ✔ |
| Zero manual deployments | ✔ |
| PM2 process recovery | ✔ |
| Nginx reverse proxy | ✔ |
| Production-ready workflow | ✔ |
