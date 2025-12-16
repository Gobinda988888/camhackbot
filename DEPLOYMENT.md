# GitHub और Render Deployment Guide

## 📋 Step-by-Step Deployment

### Step 1: GitHub पर Upload करें

1. **GitHub Account बनाएं** (अगर नहीं है):
   - https://github.com पर जाएं
   - Sign up करें

2. **New Repository बनाएं**:
   - GitHub पर "+" button → "New repository"
   - Repository name: `phone-security-tracker` (या कोई भी नाम)
   - **Private** select करें (security के लिए)
   - "Create repository" क्लिक करें

3. **Code Upload करें**:
   
   PowerShell में ये commands चलाएं:
   
   ```powershell
   # Git initialize करें
   git init
   
   # सभी files add करें
   git add .
   
   # Commit करें
   git commit -m "Initial commit - Phone security tracker"
   
   # अपना GitHub repository URL add करें (replace करें)
   git remote add origin https://github.com/YOUR_USERNAME/phone-security-tracker.git
   
   # Push करें
   git branch -M main
   git push -u origin main
   ```

### Step 2: Render पर Deploy करें

1. **Render Account बनाएं**:
   - https://render.com पर जाएं
   - "Get Started" या "Sign Up" क्लिक करें
   - GitHub से connect करें

2. **New Web Service बनाएं**:
   - Dashboard पर "New +" button क्लिक करें
   - "Web Service" select करें
   - अपना GitHub repository select करें
   - "Connect" क्लिक करें

3. **Configure करें**:
   ```
   Name: phone-security-tracker (या कोई भी)
   Environment: Node
   Build Command: npm install
   Start Command: npm start
   ```

4. **Deploy करें**:
   - "Create Web Service" क्लिक करें
   - Deploy होने में 2-3 मिनट लगेंगे
   - URL मिलेगा: `https://your-app-name.onrender.com`

### Step 3: Telegram Configure करें

1. **Bot बनाएं**:
   - Telegram में `@BotFather` search करें
   - `/newbot` command भेजें
   - Bot Token save करें

2. **Chat ID लें**:
   - `@userinfobot` से अपना Chat ID लें

3. **script.js Update करें**:
   - GitHub repository में `script.js` file खोलें
   - Token और Chat ID डालें
   - Commit और push करें
   - Render automatically redeploy करेगा

## 🔧 Commands Reference

### Local Development
```powershell
# Dependencies install करें
npm install

# Local server start करें
npm start

# Browser में खोलें
http://localhost:3000
```

### Git Commands
```powershell
# Changes check करें
git status

# नए changes add करें
git add .

# Commit करें
git commit -m "Update message"

# Push करें
git push

# Repository clone करें (नया computer पर)
git clone https://github.com/YOUR_USERNAME/phone-security-tracker.git
```

## 🌐 Render Features

✅ **Free HTTPS** - Camera/Location काम करेगा
✅ **Auto Deploy** - Git push पर auto update
✅ **24/7 Running** - हमेशा online रहेगा
✅ **Custom Domain** - अपना domain add कर सकते हैं

## ⚠️ Important Notes

1. **Private Repository**: GitHub पर repository को private रखें
2. **Bot Token Security**: Token को code में hardcode न करें (बाद में environment variables use करें)
3. **Free Tier**: Render का free tier 15 मिनट inactivity के बाद sleep mode में जाता है
4. **HTTPS Required**: Camera और location के लिए HTTPS जरूरी है (Render automatically provide करता है)

## 🔐 Security Best Practices (Optional - Advanced)

अगर आप Bot Token को secure रखना चाहते हैं:

1. **Render Environment Variables**:
   - Render dashboard → अपनी service → "Environment"
   - Add variable:
     - `TELEGRAM_BOT_TOKEN`
     - `TELEGRAM_CHAT_ID`

2. **script.js में update करें**:
   ```javascript
   // Instead of hardcoded values, fetch from backend
   fetch('/api/config')
     .then(res => res.json())
     .then(config => {
       // Use config.botToken and config.chatId
     });
   ```

3. **server.js में API endpoint बनाएं**:
   ```javascript
   app.get('/api/config', (req, res) => {
     res.json({
       botToken: process.env.TELEGRAM_BOT_TOKEN,
       chatId: process.env.TELEGRAM_CHAT_ID
     });
   });
   ```

## 📱 Testing Deployment

1. Render URL को अपने phone पर खोलें
2. Camera और location permission दें
3. Telegram पर message check करें

## 🆘 Troubleshooting

### Problem: Render पर deploy नहीं हो रहा
- Build logs check करें
- `package.json` में start script verify करें
- Node version compatible है check करें

### Problem: Camera/Location काम नहीं कर रहा
- HTTPS enabled है verify करें
- Browser permissions check करें
- Console errors देखें (F12)

### Problem: Telegram message नहीं आ रहे
- Bot Token सही है verify करें
- Chat ID सही है verify करें  
- Bot को `/start` message भेजें
- Render logs में errors check करें

## 📞 Next Steps

1. ✅ GitHub पर code upload करें
2. ✅ Render पर deploy करें
3. ✅ Telegram configure करें
4. ✅ अपने phone पर test करें
5. ✅ URL को short करें (bit.ly)
6. ✅ Safe place पर save करें

---

सब कुछ setup होने के बाद आपके पास एक working phone security tracker होगा जो 24/7 online रहेगा!
