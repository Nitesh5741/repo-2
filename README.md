# Paniwale - Water Delivery PWA

A Progressive Web App (PWA) for Paniwale water delivery service, built with React, Firebase, and TailwindCSS. This app provides a mobile-first experience for ordering water jars, managing subscriptions, and tracking deliveries.

## 🚀 Features

### Core Functionality
- **Authentication**: Phone OTP and Google Sign-in
- **Product Catalog**: Browse Blue Stone water products and dispensers
- **Shopping Cart**: Add items with automatic deposit calculations
- **Checkout**: Secure payment with Razorpay integration
- **Order Management**: Track order status and delivery
- **Subscription Plans**: Daily, weekly, and custom delivery schedules
- **Jar Return System**: Return empty jars and get deposit refunds
- **Wallet System**: Manage deposit refunds and balance

### PWA Features
- **Mobile-First Design**: Optimized for mobile devices
- **Installable**: Add to home screen functionality
- **Offline Support**: Service worker for offline functionality
- **Responsive UI**: Beautiful interface using TailwindCSS

## 🛠️ Tech Stack

- **Frontend**: React 18, React Router
- **Styling**: TailwindCSS
- **Backend**: Firebase (Auth, Firestore)
- **Payment**: Razorpay Web SDK
- **PWA**: Vite PWA Plugin
- **Icons**: Lucide React
- **Notifications**: React Hot Toast

## 📱 Product Catalog

### Water Jars (20L)
- **Mineral Water Jar**: ₹45 + ₹150 deposit
- **Alkaline Water Jar**: ₹55 + ₹150 deposit  
- **Chilled Water Jar**: ₹50 + ₹150 deposit
- **Corporate Water Jar**: ₹40 + ₹150 deposit

### Dispensers
- **Manual Dispenser**: ₹1,200
- **Hot & Cold Dispenser**: ₹2,500

## 🚀 Getting Started

### Prerequisites
- Node.js 16+ 
- npm or yarn
- Firebase project
- Razorpay account

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd paniwale-pwa
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure Firebase**
   - Create a Firebase project
   - Enable Authentication (Phone, Google)
   - Enable Firestore Database
   - Update `src/config/firebase.js` with your config

4. **Configure Razorpay**
   - Sign up for Razorpay
   - Add your keys to environment variables

5. **Start development server**
   ```bash
   npm run dev
   ```

6. **Build for production**
   ```bash
   npm run build
   ```

## 🔧 Configuration

### Firebase Setup
1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Create a new project
3. Enable Authentication with Phone and Google providers
4. Create Firestore database
5. Update security rules for Firestore

### Environment Variables
Create a `.env` file in the root directory:
```env
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_RAZORPAY_KEY_ID=your_razorpay_key
```

## 📁 Project Structure

```
src/
├── components/          # Reusable UI components
├── contexts/           # React contexts for state management
├── data/              # Static data and utilities
├── pages/             # Page components
├── config/            # Configuration files
└── App.jsx            # Main app component
```

## 🔐 Authentication Flow

1. **Phone OTP**: User enters phone number → receives OTP → verifies OTP
2. **Google Sign-in**: One-click Google authentication
3. **User Profile**: Store user details in Firestore

## 🛒 Shopping Flow

1. **Browse Products**: View catalog with filtering and search
2. **Add to Cart**: Add items with automatic deposit calculation
3. **Checkout**: Enter delivery details and payment
4. **Order Confirmation**: Receive order confirmation and tracking

## 📦 Order Management

- **Order Status**: Pending → Confirmed → Out for Delivery → Delivered
- **Jar Returns**: Mark jars as returned for deposit refund
- **Delivery Tracking**: Real-time order updates

## 💰 Wallet System

- **Deposit Refunds**: Automatic refunds when jars are returned
- **Transaction History**: Track all wallet activities
- **Balance Management**: Use wallet balance for future orders

## 📅 Subscription Management

- **Daily Plans**: 1 jar delivered daily
- **Weekly Plans**: 3-7 jars delivered weekly
- **Custom Plans**: Choose specific delivery days
- **Pause/Resume**: Flexible subscription control

## 🎨 UI Components

- **Responsive Design**: Mobile-first approach
- **Modern Interface**: Clean, intuitive design
- **Accessibility**: WCAG compliant components
- **Dark Mode**: Optional dark theme support

## 📱 PWA Features

- **Service Worker**: Offline functionality
- **Manifest**: Installable app
- **Push Notifications**: Order updates and reminders
- **App Shell**: Fast loading experience

## 🚀 Deployment

### Vercel (Recommended)
```bash
npm install -g vercel
vercel --prod
```

### Netlify
```bash
npm run build
# Upload dist/ folder to Netlify
```

### Firebase Hosting
```bash
npm install -g firebase-tools
firebase login
firebase init hosting
firebase deploy
```

## 🔧 Customization

### Branding
- Update colors in `tailwind.config.js`
- Replace logo and icons
- Customize theme colors

### Products
- Modify `src/data/products.js`
- Add new product categories
- Update pricing and descriptions

### Features
- Enable/disable features in contexts
- Customize authentication methods
- Modify subscription plans

## 📊 Performance

- **Lazy Loading**: Code splitting for better performance
- **Image Optimization**: Optimized product images
- **Caching**: Service worker caching strategies
- **Bundle Analysis**: Built-in bundle analyzer

## 🧪 Testing

```bash
# Run tests
npm test

# Run tests with coverage
npm run test:coverage

# Run e2e tests
npm run test:e2e
```

## 📈 Analytics

- **Firebase Analytics**: User behavior tracking
- **Performance Monitoring**: App performance metrics
- **Error Reporting**: Crash and error tracking

## 🔒 Security

- **Input Validation**: Client and server-side validation
- **Authentication**: Secure Firebase Auth
- **Data Protection**: Firestore security rules
- **Payment Security**: Razorpay secure integration

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

For support and questions:
- Create an issue in the repository
- Contact the development team
- Check the documentation

## 🔮 Roadmap

- [ ] Multi-language support
- [ ] Advanced analytics dashboard
- [ ] Driver app integration
- [ ] AI-powered delivery optimization
- [ ] Voice ordering
- [ ] AR product visualization

## 🙏 Acknowledgments

- Firebase for backend services
- TailwindCSS for styling
- React team for the framework
- PWA community for best practices

---

**Built with ❤️ by the Paniwale Team**
