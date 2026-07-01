# 🚀 Budget Planner - Complete Setup Guide

## Step-by-Step Setup Instructions

### Step 1: Install Node.js

**Windows:**
1. Download Node.js LTS from: https://nodejs.org/
2. Run the installer and follow the prompts
3. Restart your computer or open a new terminal
4. Verify installation:
```bash
node --version
npm --version
```

**macOS:**
```bash
# Using Homebrew
brew install node
```

**Linux (Ubuntu/Debian):**
```bash
sudo apt-get install nodejs npm
```

### Step 2: Navigate to Project Directory

```bash
cd "budget friend"
```

Or if you're using VS Code, open the terminal and you should already be in the project folder.

### Step 3: Install Project Dependencies

```bash
npm install
```

This will install all required packages:
- Vue 3
- Vite
- Chart.js
- Firebase SDK
- Tailwind CSS
- And other dependencies

⏱️ **This may take 2-5 minutes depending on your internet connection**

### Step 4: Set Up Firebase

1. **Create a Firebase Project:**
   - Go to https://console.firebase.google.com
   - Click "Add project"
   - Enter project name
   - Accept terms and continue
   - Skip Google Analytics (optional)
   - Click "Create project"

2. **Enable Authentication:**
   - In Firebase console, go to "Authentication"
   - Click "Get Started"
   - Select "Email/Password" provider
   - Toggle "Enable" and save

3. **Enable Firestore Database:**
   - Go to "Firestore Database"
   - Click "Create database"
   - Select "Start in test mode" (for development)
   - Choose location (closest to you)
   - Click "Create"

4. **Get Firebase Configuration:**
   - Go to Project Settings (gear icon)
   - Click "Your apps" section
   - If no app exists, click "Add app" and select "Web"
   - Copy the Firebase config object

### Step 5: Configure Environment Variables

1. Open `.env.local` file in the project root
2. Replace the placeholders with your Firebase config values:

```env
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id
```

### Step 6: Start Development Server

```bash
npm run dev
```

The application will automatically open at `http://localhost:5173`

### Step 7: Create an Account

1. Sign up with any email and password (minimum 6 characters)
2. You'll be logged in automatically
3. Start adding transactions!

## Firebase Security Rules Setup

To properly secure your database, add these rules:

1. Go to Firestore Database
2. Click "Rules" tab
3. Replace the content with:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Allow users to read/write their own transactions
    match /transactions/{document=**} {
      allow create: if request.auth != null;
      allow read, update, delete: if request.auth.uid == resource.data.userId;
    }
    
    // Allow users to read/write their own savings goals
    match /savingsGoals/{document=**} {
      allow create: if request.auth != null;
      allow read, update, delete: if request.auth.uid == resource.data.userId;
    }
  }
}
```

4. Click "Publish"

## Project Structure

```
📦 budget-planner
├── 📁 src/
│   ├── 📁 components/          # Vue components
│   ├── 📁 pages/               # Page components
│   ├── 📁 utils/               # Utility functions
│   ├── App.vue                 # Root component
│   ├── main.js                 # Entry point
│   └── style.css               # Global styles
├── 📄 index.html               # HTML template
├── 📄 vite.config.js           # Build config
├── 📄 tailwind.config.js       # Styling config
├── 📄 package.json             # Dependencies
├── 📄 .env.local               # Your Firebase config (NOT in git)
├── 📄 .env.example             # Config template
├── 📄 README.md                # Full documentation
└── 📄 SETUP.md                 # This file
```

## Available Commands

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Preview production build locally
npm run preview

# Deploy to Firebase Hosting
npm run deploy

# Run linter
npm run lint
```

## Troubleshooting

### Issue: "npm: command not found"
**Solution:** Node.js/npm not installed. Follow Step 1 above.

### Issue: "Cannot find module 'vue'"
**Solution:** Run `npm install` again in the project directory

### Issue: Firebase config errors
**Solution:** Check that `.env.local` has correct values from Firebase console

### Issue: Firestore permission denied
**Solution:** Update Firestore security rules (see Step 6 above)

### Issue: Charts not showing
**Solution:** 
- Refresh the browser (Ctrl+R)
- Check browser console for errors (F12)
- Ensure you have added transactions

### Issue: Port 5173 already in use
**Solution:** 
- Terminate other processes using port 5173, or
- Use different port: `npm run dev -- --port 5174`

## Testing the Application

1. **Sign Up:** Create a new account
2. **Add Transactions:** 
   - Click "Add Transaction"
   - Add at least 3-5 transactions (mix of income and expenses)
   - Different categories (Salary, Food, Transport, etc.)
3. **View Dashboard:**
   - Check Summary Cards show correct totals
   - Verify charts display properly
   - Test filters (category, type, month)
4. **Create Goals:** Add a savings goal and verify progress tracking
5. **Manage Transactions:** Delete a transaction and verify updates

## Next Steps

Once everything is working:

1. **Customize:** Modify colors, categories, or features
2. **Deploy:** 
   - Build: `npm run build`
   - Deploy to Firebase Hosting, Vercel, Netlify, etc.
3. **Add Features:** 
   - Budget limits
   - Recurring transactions
   - Export to CSV/PDF
   - Additional analytics

## Support Resources

- **Vue.js Docs:** https://vuejs.org
- **Vite Docs:** https://vitejs.dev
- **Firebase Docs:** https://firebase.google.com/docs
- **Chart.js Docs:** https://www.chartjs.org
- **Tailwind CSS Docs:** https://tailwindcss.com

## Important Security Notes

🔒 **NEVER commit `.env.local` to version control**
- This file contains your Firebase credentials
- It's already in `.gitignore`

🔒 **Use Firebase security rules**
- Test mode is only for development
- Always set up proper rules before production

🔒 **Use strong passwords**
- Firebase auth will enforce minimum security
- Users should use unique passwords

---

**You're all set! Start building your budget tracker! 💰✨**
