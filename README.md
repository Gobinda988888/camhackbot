# Phone Security Tracker

Personal phone security system for theft recovery testing. Captures camera and location data when URL is opened and sends it to your Telegram.

## ⚠️ Important - For Personal Use Only
This tool is designed for:
- Testing on YOUR OWN devices
- Personal phone theft recovery
- Security awareness testing
- Legitimate anti-theft purposes

## 🚀 Setup Instructions

### Step 1: Create Telegram Bot

1. Open Telegram and search for `@BotFather`
2. Send `/newbot` command
3. Follow instructions to create your bot
4. Copy the **Bot Token** (looks like: `123456789:ABCdefGHIjklMNOpqrsTUVwxyz`)

### Step 2: Get Your Chat ID

1. Search for `@userinfobot` in Telegram
2. Start the bot
3. It will show your **Chat ID** (numeric value like: `123456789`)

### Step 3: Configure the Application

1. Open `script.js` file
2. Replace these values:
   ```javascript
   const TELEGRAM_BOT_TOKEN = 'YOUR_BOT_TOKEN_HERE';  // Paste your bot token
   const TELEGRAM_CHAT_ID = 'YOUR_CHAT_ID_HERE';      // Paste your chat ID
   ```

### Step 4: Deploy the Application

#### Option A: Using Local Server (Testing)

1. Install Python (if not already installed)
2. Open terminal in this folder
3. Run:
   ```bash
   python -m http.server 8000
   ```
4. Open browser: `http://localhost:8000`

#### Option B: Deploy Online (For Real Use)

Deploy to free hosting:
- **GitHub Pages** (public)
- **Netlify** (easy)
- **Vercel** (fast)
- **Cloudflare Pages** (reliable)

For example with Netlify:
1. Create account on netlify.com
2. Drag and drop these files
3. Get your URL (like: `https://your-site.netlify.app`)

### Step 5: Test It

1. Open the URL on your phone
2. Allow camera and location permissions
3. Check your Telegram for:
   - 📍 Location message with Google Maps link
   - 📸 Camera photo
   - 📱 Device information

## 📱 How It Works

1. **User opens URL** → Page loads
2. **Requests permissions** → Camera + Location access
3. **Captures data**:
   - Current GPS coordinates
   - Photo from front camera
   - Device information
4. **Sends to Telegram** → Instant notification with all data

## 🔒 Privacy & Security

- All data goes directly to YOUR Telegram
- No third-party services store your data
- Works offline-first (stores data if needed)
- You control the bot and data

## 🛠️ Troubleshooting

### Camera/Location not working:
- Make sure you're using HTTPS (not HTTP) for online deployment
- Check browser permissions
- Test on different browsers

### Data not reaching Telegram:
- Verify Bot Token is correct
- Verify Chat ID is correct
- Check bot is started (send /start to your bot)
- Check internet connection

### HTTPS Required:
- Modern browsers require HTTPS for camera/location
- Use free hosting (Netlify/Vercel) which provides HTTPS
- Or use ngrok for local testing

## 📋 Features

✅ Location tracking with Google Maps link  
✅ Camera capture (front camera)  
✅ Device information collection  
✅ Instant Telegram notifications  
✅ Works on any device with browser  
✅ No app installation required  

## 🌐 Browser Compatibility

- Chrome/Edge (Recommended)
- Firefox
- Safari
- Opera
- Mobile browsers (Chrome, Safari)

## ⚡ Advanced Tips

### Make URL Short:
Use URL shorteners:
- bit.ly
- tinyurl.com
- Short.io

### Disguise the Link:
- Use URL redirect services
- Create a landing page that auto-redirects

### Testing:
Always test on your own devices first to ensure everything works properly.

## 📞 Support

If you face issues:
1. Check browser console for errors (F12)
2. Verify Telegram credentials
3. Ensure HTTPS is enabled
4. Test permissions manually

## ⚖️ Legal Notice

This tool is for personal security testing only. Always use ethically and legally:
- Only on devices you own
- With proper consent
- For legitimate security purposes
- In compliance with local laws

---

Made for personal phone security and theft recovery testing.
