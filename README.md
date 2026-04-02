# 💬 Nexus Chat

A real-time chat platform with private messaging, file sharing, and admin controls.

---

## 🚀 Quick Start

### 1. Install dependencies
```bash
cd nexus-chat
npm install
```

### 2. Start the server
```bash
npm start
```

Open your browser at: **http://localhost:3000**

For development with auto-restart:
```bash
npm run dev
```

---

## 👑 Admin Access

Register with the username **`owner`** to get admin access.

As admin you can:
- See all conversations (General + all DMs) in the **Admin Panel**
- View messages between any two users
- Nobody else can see other people's private DMs

---

## 📁 Project Structure

```
nexus-chat/
├── server.js          # Main Express + WebSocket server
├── package.json
├── public/
│   └── index.html     # Full frontend (single file)
└── data/
    ├── users.json     # Registered users (passwords hashed)
    ├── sessions.json  # Active login sessions
    ├── uploads/       # Uploaded files (images, videos, docs)
    └── messages/
        ├── general.json        # Public chat messages
        ├── alice__bob.json     # DM between alice and bob
        └── ...
```

---

## 🌐 Deploying to a Server

### Option A: VPS (Ubuntu/Debian)

```bash
# 1. Install Node.js
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# 2. Upload your files and install
npm install --production

# 3. Install PM2 to keep it running
npm install -g pm2
pm2 start server.js --name nexus-chat
pm2 save
pm2 startup

# 4. Set up Nginx reverse proxy (optional but recommended)
sudo apt install nginx
```

Nginx config (`/etc/nginx/sites-available/nexus`):
```nginx
server {
    listen 80;
    server_name yourdomain.com;

    client_max_body_size 50M;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

### Option B: Change Port

Set the PORT environment variable:
```bash
PORT=8080 npm start
```

Or on Windows:
```cmd
set PORT=8080 && npm start
```

---

## ⚙️ Configuration

Edit the top of `server.js` to change settings:

```js
const PORT = process.env.PORT || 3000;   // Server port
const ADMIN_USERNAME = 'owner';           // Change admin username here
```

---

## 🔒 Security Notes

- Passwords are hashed with **bcrypt** (never stored in plain text)
- Sessions use secure random UUIDs
- File uploads are stored with random filenames
- DMs are only visible to participants + admin
- For production: add HTTPS via Let's Encrypt + Nginx

---

## 📦 Features

- ✅ Register / Login with username + password
- ✅ Public General chat (everyone)
- ✅ Private DMs between users
- ✅ Online / Offline status
- ✅ Image, Video, File uploads (up to 50MB)
- ✅ Real-time via WebSockets
- ✅ Admin panel (username: `owner`) — view all conversations
- ✅ All data saved to JSON files (ready to swap to a real DB)
- ✅ Unread message badges
