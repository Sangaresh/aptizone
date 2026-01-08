# Quick Start Guide - How to Run Apti-Zone

## Step-by-Step Instructions

### 1. Open Terminal in VS Code
   - Press `` Ctrl + ` `` (backtick) OR
   - Go to `Terminal` → `New Terminal` from the menu

### 2. Make sure you're in the project directory
   ```bash
   cd C:\Users\sanga\OneDrive\Desktop\minipro
   ```

### 3. Install Dependencies (First time only)
   ```bash
   npm install
   ```
   This will install all required packages (React, Tailwind, etc.)
   ⏱️ This may take 2-5 minutes

### 4. Start the Development Server
   ```bash
   npm run dev
   ```

### 5. Open in Browser
   - The terminal will show: `Local: http://localhost:3000`
   - Press `Ctrl + Click` on the URL OR
   - Open your browser and go to: `http://localhost:3000`

## What You'll See

1. **Login Page** - First time users need to register
2. **Register** - Click "Sign up" to create an account
3. **Dashboard** - After login, you'll see the main dashboard

## Troubleshooting

### If `npm install` fails:
- Make sure Node.js is installed: `node --version`
- Should be v16 or higher
- Download from: https://nodejs.org/

### If port 3000 is already in use:
- The app will automatically use the next available port (3001, 3002, etc.)
- Check the terminal for the actual URL

### To Stop the Server:
- Press `Ctrl + C` in the terminal

### To Restart:
- Just run `npm run dev` again (no need to reinstall)

## Next Steps After Running

1. Register a new account
2. Explore the Dashboard
3. Try Practice mode
4. Take a Mock Test
5. Check Analytics and Leaderboard

---

**That's it! Your Apti-Zone platform is now running! 🚀**
