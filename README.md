# Ridely Mobile

React Native mobile app for the Ridely platform.

## 🚀 Quick start

### Prerequisites
- Node.js 18+
- npm or yarn
- Expo CLI: `npm install -g @expo/cli`
- iOS simulator (macOS) or Android Studio (Android)

### Setup and run

```bash
# Install dependencies
npm install

# Start in Expo
npx expo start

# Run on iOS
npx expo run:ios

# Run on Android
npx expo run:android
```

## 🛠️ Technologies

- **React Native** + Expo
- **TypeScript**
- **Zustand** - state management
- **React Navigation** - navigation
- **React Native Maps** - maps
- **Expo Location** - geolocation
- **Firebase** - push notifications

## 📱 Main features

- **Spot map** with geolocation
- **User authentication**
- **Group management** for shared surfing
- **Push notifications** for new groups
- **Offline mode** for core features

## 📁 Project structure

```
src/
├── components/        # Reusable components
├── screens/           # App screens
├── navigation/        # Navigator setup
├── stores/            # Zustand stores
├── services/          # API services
├── types/             # TypeScript types
├── utils/             # Utilities
└── assets/            # Static assets
```

## 🔧 Configuration

### Firebase (for push notifications)
1. Create a project in Firebase Console
2. Download `google-services.json` (Android) and `GoogleService-Info.plist` (iOS)
3. Place files in the appropriate folders

### Mapbox
1. Get API key from mapbox.com
2. Add to `.env` file

## 🤝 Contributing

1. Fork the project
2. Create feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add some AmazingFeature'`)
4. Push branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📱 Related projects

- [Ridely Backend](https://github.com/ridely/ridely-backend) - API server
- [Ridely Web](https://github.com/ridely/ridely-web) - React web app

---

*Part of Ridely platform for Norway surfers*
