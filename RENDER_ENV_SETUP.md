# 🔐 Render Environment Variables Setup Guide

## Telegram Bot को Secure रखने के लिए Environment Variables का उपयोग करें

### Step 1: Telegram Bot और Chat ID प्राप्त करें

1. **Bot Token**:
   - Telegram में `@BotFather` खोलें
   - `/newbot` command भेजें
   - Bot बनाएं और Token copy करें
   - Example: `7351825463:AAHbN8fT3mK5pQ_xW2nY9rL4vU6wE8dI0jS`

2. **Chat ID**:
   - Telegram में `@userinfobot` खोलें
   - Start करें
   - अपना Chat ID copy करें
   - Example: `1234567890`

### Step 2: Render Dashboard में Environment Variables Add करें

1. **Render पर Login करें**: https://render.com

2. **अपनी Service खोलें**:
   - Dashboard → अपनी service (camhackbot) select करें

3. **Environment Tab खोलें**:
   - Left sidebar में "Environment" क्लिक करें

4. **Variables Add करें**:
   
   **Variable 1:**
   ```
   Key: TELEGRAM_BOT_TOKEN
   Value: [आपका Bot Token यहाँ paste करें]
   ```
   
   **Variable 2:**
   ```
   Key: TELEGRAM_CHAT_ID
   Value: [आपका Chat ID यहाँ paste करें]
   ```

5. **Save Changes**:
   - "Save Changes" button क्लिक करें
   - Render automatically service redeploy करेगा

### Step 3: Verification

Deploy complete होने के बाद:

1. Render URL खोलें: `https://camhackbot.onrender.com`
2. अपने phone पर test करें
3. Camera और Location permission दें
4. अपने Telegram पर message check करें

## ✅ Benefits

- ✅ **Secure**: Tokens code में visible नहीं हैं
- ✅ **Safe**: GitHub पर tokens public नहीं होंगे
- ✅ **Easy**: Environment variables बदलने के लिए code update करने की जरूरत नहीं
- ✅ **Professional**: Industry standard security practice

## 🔧 Local Testing (Optional)

अगर local पर test करना है:

1. `.env.example` को copy करके `.env` बनाएं:
   ```powershell
   cp .env.example .env
   ```

2. `.env` file में अपने values डालें:
   ```
   TELEGRAM_BOT_TOKEN=7351825463:AAHbN...
   TELEGRAM_CHAT_ID=1234567890
   ```

3. `npm install dotenv` करें

4. `server.js` में top पर add करें:
   ```javascript
   require('dotenv').config();
   ```

5. Local server start करें:
   ```powershell
   npm start
   ```

## 📱 Quick Reference

### Render Environment Variables Path:
```
Dashboard → Your Service → Environment → Add Environment Variable
```

### Variable Names (exactly same):
- `TELEGRAM_BOT_TOKEN`
- `TELEGRAM_CHAT_ID`

### After Adding Variables:
- Service automatically redeploy होगी (2-3 minutes)
- New URL पर test करें

## 🆘 Troubleshooting

### Problem: "Please configure Telegram credentials" error
**Solution**: 
- Render Dashboard में Environment variables check करें
- Variable names exactly match करें (case-sensitive)
- Service redeploy हुई है confirm करें

### Problem: Messages Telegram पर नहीं आ रहे
**Solution**:
- Bot Token correct है verify करें
- Chat ID correct है verify करें
- Bot को `/start` message भेजें
- Render logs check करें (Logs tab)

### Problem: Config load नहीं हो रहा
**Solution**:
- Browser console (F12) में errors check करें
- `/api/config` endpoint test करें: `https://your-app.onrender.com/api/config`
- Network tab में response देखें

---

**Important Note**: `.env` file को कभी भी Git में push न करें! `.gitignore` में already added है.

**Security Tip**: कभी भी tokens screenshot या share न करें. अगर accidentally expose हो जाए तो तुरंत BotFather से regenerate करें.
