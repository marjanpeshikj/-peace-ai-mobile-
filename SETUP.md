# Peace AI Mobile - Setup Guide for Samsung A26

## Prerequisites
1. **Node.js and npm** - Download from https://nodejs.org/
2. **Expo CLI** - Install globally: `npm install -g expo-cli`
3. **Expo Go App** - Download from Google Play Store on your Samsung A26

## Installation Steps

### 1. Clone or Download this Repository
```bash
git clone https://github.com/marjanpeshikj/-peace-ai-mobile-.git
cd -peace-ai-mobile-
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Start the Development Server
```bash
npm start
```

or for Android specifically:
```bash
npm run android
```

### 4. Run on Samsung A26
- Open the **Expo Go** app on your Samsung A26
- Scan the QR code displayed in your terminal
- Wait for the app to load and you'll see the Peace AI welcome screen!

## Project Structure
```
-peace-ai-mobile-/
├── App.js              # Main app component
├── app.json            # Expo configuration
├── package.json        # Project dependencies
└── README.md           # Documentation
```

## Troubleshooting

**Issue: QR code won't scan**
- Make sure your phone and computer are on the same WiFi network
- Try typing the URL manually in Expo Go instead

**Issue: App won't load**
- Check that Node.js and npm are installed correctly
- Run `npm install` again to ensure all dependencies are installed

## Next Steps
- Add more screens and navigation
- Create AI chat functionality
- Add styling and UI components
- Test on Samsung A26 and refine

Happy coding! 🚀
