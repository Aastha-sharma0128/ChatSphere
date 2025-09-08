# ChatSphere 💬

A modern, secure real-time chat application built with React Native, Expo, Firebase, and Cloudinary. ChatSphere provides a comprehensive messaging experience with advanced features like read receipts, voice notes, media sharing, and secure authentication.

## ✨ Features

### 🔐 Authentication & Security
- **Secure User Authentication** - Firebase Authentication with email/password
- **OTP Verification** - Email-based OTP verification system
- **Password Reset** - Secure password reset functionality
- **Environment-based Configuration** - Secure API key management
- **Security Monitoring** - Automated security checks

### 💬 Messaging Features
- **Real-time Messaging** - Instant message delivery with Firebase
- **Read Receipts** - See when messages are sent, delivered, and read
- **Voice Notes** - Record and send high-quality voice messages
- **Media Sharing** - Share images and files via Cloudinary
- **Message Status** - Visual indicators for message states
- **Auto-scroll** - Smart scrolling to unread messages

### 🎨 User Experience
- **Dark/Light Mode** - Beautiful theme switching
- **Responsive Design** - Optimized for all screen sizes
- **Modern UI** - Clean, intuitive interface
- **Smooth Animations** - Fluid transitions and interactions
- **Cross-platform** - Works on iOS, Android, and Web

### 🔧 Technical Features
- **Offline Support** - Works with limited connectivity
- **Real-time Updates** - Live message synchronization
- **Scalable Architecture** - Firebase subcollections for performance
- **TypeScript** - Full type safety and better development experience
- **Modular Structure** - Well-organized, maintainable codebase

## 🚀 Quick Start

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn
- Expo CLI (`npm install -g @expo/cli`)
- Firebase project
- Cloudinary account

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/ChatSphere.git
   cd ChatSphere
   ```

2. **Install dependencies**
   ```bash
   npm install
   cd backend && npm install
   ```

3. **Environment Setup**
   ```bash
   # Copy the example environment file
   cp env.example .env
   
   # Edit .env with your actual API keys
   # See README_SECURITY.md for detailed instructions
   ```

4. **Start the development server**
   ```bash
   npm start
   ```

5. **Run on your device**
   ```bash
   # For Android
   npm run android
   
   # For iOS
   npm run ios
   
   # For Web
   npm run web
   ```

## 🔧 Configuration

### Firebase Setup
1. Create a Firebase project at [Firebase Console](https://console.firebase.google.com)
2. Enable Authentication and Firestore
3. Add your Firebase config to `.env`

### Cloudinary Setup
1. Create a Cloudinary account at [Cloudinary](https://cloudinary.com)
2. Create an upload preset
3. Add your Cloudinary config to `.env`

### Email Server (Optional)
The app includes a Node.js email server for OTP functionality:
```bash
cd backend
npm start
```

## 📱 Available Scripts

- `npm start` - Start the Expo development server
- `npm run android` - Run on Android device/emulator
- `npm run ios` - Run on iOS device/simulator
- `npm run web` - Run in web browser
- `npm run security-check` - Run security audit

## 🏗️ Project Structure

```
ChatSphere/
├── src/
│   ├── components/          # Reusable UI components
│   ├── config/             # Configuration files
│   ├── navigation/         # Navigation setup
│   ├── screens/           # App screens
│   ├── services/          # External services (Firebase, Cloudinary)
│   └── theme/             # Theme and styling
├── backend/               # Email server for OTP
├── android/              # Android-specific files
├── assets/               # Images and icons
└── scripts/              # Utility scripts
```

## 🔒 Security

This project implements comprehensive security measures:

- **Environment Variables** - All API keys are stored securely
- **Firebase Security Rules** - Proper database access controls
- **Input Validation** - All user inputs are validated
- **Secure Authentication** - Firebase Auth with best practices
- **Regular Security Audits** - Automated security checks

See [README_SECURITY.md](README_SECURITY.md) for detailed security information.

## 📚 Documentation

- [Read Receipts Feature](README_READ_RECEIPTS.md) - Detailed read receipts implementation
- [Voice Notes Feature](README_VOICE_NOTES.md) - Voice messaging functionality
- [Security Setup](README_SECURITY.md) - Complete security guide
- [Security Status](SECURITY_SETUP_COMPLETE.md) - Current security status

## 🛠️ Technologies Used

- **Frontend**: React Native, Expo, TypeScript
- **Backend**: Firebase (Auth, Firestore, Storage)
- **Media**: Cloudinary (Image/Audio hosting)
- **Navigation**: React Navigation
- **State Management**: React Context
- **Styling**: React Native StyleSheet
- **Email**: Node.js, Nodemailer

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📞 Support

If you have any questions or need help:

1. Check the documentation files
2. Run `npm run security-check` for security issues
3. Open an issue on GitHub
4. Review the Firebase and Cloudinary documentation

## 🎯 Roadmap

- [ ] Message reactions and replies
- [ ] Group chat functionality
- [ ] Message search
- [ ] Push notifications
- [ ] File sharing
- [ ] Video calling integration
- [ ] Message encryption
- [ ] Chat backup/restore

---

**Built with ❤️ using React Native and Firebase**
