# 💰 Budget Planner - Financial Dashboard

An interactive budget planning and financial tracking dashboard built with Vue 3, Chart.js, and Firebase.

## Features

✨ **Core Features**
- 📊 Real-time income and expense tracking
- 📈 Visual data analytics with bar and pie charts
- 🎯 Savings goals with progress tracking
- 🔒 Secure Firebase authentication
- 💾 Cloud-based data persistence with Firestore
- 📅 Advanced filtering by category, type, and month
- 📱 Fully responsive design

## Tech Stack

- **Frontend**: Vue 3 with Composition API
- **Build Tool**: Vite
- **Styling**: Tailwind CSS
- **Charts**: Chart.js
- **Backend**: Firebase (Authentication + Firestore)
- **Routing**: Vue Router

## Project Structure

```
budget-planner/
├── src/
│   ├── components/
│   │   ├── AuthForm.vue              # Login/Sign up form
│   │   ├── SummaryCard.vue           # Summary statistics cards
│   │   ├── BarChart.vue              # Monthly income vs expenses
│   │   ├── PieChart.vue              # Category distribution chart
│   │   ├── TransactionForm.vue       # Add transaction form
│   │   ├── SavingsGoals.vue          # Savings goals tracker
│   │   └── RecentTransactions.vue    # Transaction history table
│   ├── pages/
│   │   └── Dashboard.vue             # Main dashboard page
│   ├── utils/
│   │   ├── firebase.js               # Firebase setup
│   │   ├── db.js                     # Database operations
│   │   └── analytics.js              # Data analysis utilities
│   ├── App.vue                       # Root component
│   ├── main.js                       # Application entry point
│   └── style.css                     # Global styles
├── index.html                        # HTML template
├── vite.config.js                    # Vite configuration
├── tailwind.config.js                # Tailwind CSS config
├── postcss.config.js                 # PostCSS config
├── package.json                      # Dependencies
├── .env.example                      # Environment variables template
└── README.md                         # This file
```

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn
- Firebase project (free tier available at https://firebase.google.com)

### Installation

1. **Clone or navigate to the project directory**
```bash
cd "budget friend"
```

2. **Install dependencies**
```bash
npm install
```

3. **Set up Firebase**
   - Go to [Firebase Console](https://console.firebase.google.com)
   - Create a new project
   - Enable Authentication (Email/Password)
   - Enable Firestore Database
   - Copy your Firebase config from Project Settings

4. **Configure environment variables**
   - Copy `.env.example` to `.env.local`
   - Fill in your Firebase credentials:
```bash
cp .env.example .env.local
```

Then edit `.env.local`:
```
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_auth_domain
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_storage_bucket
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id
```

### Development

Start the development server:
```bash
npm run dev
```

The application will open at `http://localhost:5173`

### Building for Production

```bash
npm run build
```

Preview the production build:
```bash
npm run preview
```

## Usage

### Authentication
1. Sign up with your email and password
2. Or sign in if you already have an account
3. Your data is securely stored and synced to the cloud

### Adding Transactions
1. Fill in the "Add Transaction" form with:
   - Type (Income/Expense)
   - Amount
   - Category
   - Date
   - Optional description

2. Click "Add Transaction" to save

### Viewing Analytics
- **Summary Cards**: See total income, expenses, and balance at a glance
- **Income vs Expenses Chart**: Monthly trends over the last 12 months
- **Category Distribution**: Pie chart showing expense breakdown by category

### Using Filters
- **Category Filter**: View transactions from specific categories
- **Type Filter**: Show only income or expenses
- **Month Filter**: Focus on specific months

### Managing Savings Goals
1. Scroll to "Savings Goals" section
2. Enter goal name and target amount
3. Track progress with visual indicators
4. Delete goals when completed

### Recent Transactions
- View your last 20 transactions in detail
- Delete transactions if needed
- See transaction type, amount, and category

## Firebase Firestore Structure

### Collections

**transactions**
```javascript
{
  userId: string,
  type: "income" | "expense",
  amount: number,
  category: string,
  date: Timestamp,
  description: string,
  createdAt: Timestamp
}
```

**savingsGoals**
```javascript
{
  userId: string,
  name: string,
  targetAmount: number,
  startDate: Timestamp,
  createdAt: Timestamp
}
```

## Firebase Security Rules

Add these rules to your Firestore security settings:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /transactions/{document=**} {
      allow read, write: if request.auth.uid == resource.data.userId || request.auth != null && resource == null;
    }
    match /savingsGoals/{document=**} {
      allow read, write: if request.auth.uid == resource.data.userId || request.auth != null && resource == null;
    }
  }
}
```

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run deploy` - Deploy to Firebase Hosting (requires Firebase CLI)
- `npm run lint` - Run ESLint

## Deploying Live

### Firebase Hosting
1. Install Firebase CLI if Node.js is available:
```bash
npm install -g firebase-tools
```
2. Log in to Firebase:
```bash
firebase login
```
3. Initialize hosting in the project folder if not already configured:
```bash
firebase init hosting
```
4. Use `dist` as the public directory and answer no to single-page app rewriting if prompted, or accept the existing `firebase.json`.
5. Deploy:
```bash
npm run build
npm run deploy
```

### Vercel
1. Install Vercel CLI if Node.js is available:
```bash
npm install -g vercel
```
2. Deploy from the project folder:
```bash
vercel
```
3. Use `npm run build` as the build command and `dist` as the output directory.

### Netlify
1. Connect your Git repository in the Netlify dashboard.
2. Set the build command to:
```bash
npm run build
```
3. Set the publish directory to:
```bash
dist
```
4. Keep `netlify.toml` in the project root to ensure client-side routing works.

## Features in Detail

### 📊 Dashboard Analytics
- Real-time balance calculation
- Automatic monthly aggregation
- Category-wise expense breakdown
- 12-month historical trends

### 🎯 Savings Goals
- Create multiple goals
- Track progress with visual indicators
- Automatic calculation based on income
- Delete completed goals

### 🔐 Security
- Firebase Authentication with email/password
- Firestore rules to protect user data
- Server-side validation
- Secure environment variables

### 📱 Responsive Design
- Mobile-friendly interface
- Tablet and desktop optimized
- Touch-friendly buttons and inputs
- Adaptive layouts

## Troubleshooting

### Firebase Configuration Issues
- Verify all environment variables in `.env.local`
- Check Firebase project is active
- Ensure Authentication and Firestore are enabled

### Charts Not Displaying
- Clear browser cache
- Check console for errors
- Verify Chart.js is properly installed

### Data Not Syncing
- Check internet connection
- Verify Firebase credentials
- Check Firestore security rules
- Review browser console for errors

## Future Enhancements

- Budget vs Actual comparison
- Recurring transactions
- Receipt uploads
- Multi-currency support
- Export to CSV/PDF
- Mobile app (React Native)
- Dark mode
- Advanced reports

## License

This project is open source and available under the MIT License.

## Support

For issues or questions:
1. Check the troubleshooting section
2. Review Firebase documentation
3. Check Vue.js and Chart.js documentation
4. Open an issue in the repository

---

**Happy Budgeting! 💰**
