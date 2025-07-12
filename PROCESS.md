# Enatega - Multi-vendor Food Delivery System

This document outlines the architecture, components, and setup process for the Enatega food delivery system.

## System Architecture

The system consists of five main components:

### 1. Admin Dashboard (`enatega-multivendor-admin/`)
- Web-based admin panel for system management
- Built with React.js
- Features:
  - Restaurant management
  - Rider management
  - Order tracking
  - Analytics and reporting
  - Configuration management
  - Multi-language support (en, ar, de)

### 2. Customer Mobile App (`enatega-multivendor-app/`)
- React Native mobile application for customers
- Features:
  - User authentication
  - Restaurant browsing
  - Food ordering
  - Cart management
  - Order tracking
  - Payment integration
  - Address management
  - Multi-language support
  - Chat with rider

### 3. Restaurant Dashboard (`enatega-multivendor-restaurant/`)
- React Native application for restaurant owners
- Features:
  - Order management
  - Menu management
  - Restaurant profile
  - Analytics
  - Multi-language support

### 4. Rider App (`enatega-multivendor-rider/`)
- React Native application for delivery riders
- Features:
  - Order pickup/delivery
  - Navigation
  - Chat with customer
  - Earnings tracking
  - Multi-language support

### 5. Customer Web App (`enatega-multivendor-web/`)
- React.js based web application
- Features similar to mobile app
- Responsive design
- Multi-language support

## Technology Stack

- **Frontend Technologies:**
  - React.js (Admin Dashboard & Web App)
  - React Native (Mobile Apps)
  - Apollo Client (GraphQL)
  - i18n (Internationalization)

- **Common Features:**
  - Multi-language support (English, Arabic, German)
  - Real-time updates using GraphQL
  - Firebase integration
  - Location services
  - Chat functionality

## Setup Process

### Prerequisites
- Node.js
- React Native development environment
- Firebase account
- Payment gateway accounts

### Setup Steps

1. **Admin Dashboard Setup:**
```bash
cd enatega-multivendor-admin
npm install
npm start
```

2. **Customer Mobile App Setup:**
```bash
cd enatega-multivendor-app
npm install
npx react-native run-ios    # For iOS
npx react-native run-android # For Android
```

3. **Restaurant Dashboard Setup:**
```bash
cd enatega-multivendor-restaurant
npm install
npx react-native run-ios    # For iOS
npx react-native run-android # For Android
```

4. **Rider App Setup:**
```bash
cd enatega-multivendor-rider
npm install
npx react-native run-ios    # For iOS
npx react-native run-android # For Android
```

5. **Web App Setup:**
```bash
cd enatega-multivendor-web
npm install
npm start
```

## Configuration

Each component requires specific configuration:

1. **Environment Variables:**
   - Create `.env` files in each component
   - Configure API endpoints
   - Add Firebase credentials
   - Set up payment gateway keys

2. **Firebase Setup:**
   - Create a Firebase project
   - Enable Authentication
   - Set up Cloud Messaging
   - Configure Storage

3. **Payment Gateway Integration:**
   - Configure payment gateway credentials
   - Set up webhook endpoints
   - Test payment flow

## Development Workflow

1. **Code Organization:**
   - Components are organized by feature
   - Shared utilities in `utils/` directories
   - Apollo/GraphQL queries in `apollo/` directories
   - Translations in `translations/` directories

2. **State Management:**
   - Apollo Client for GraphQL state
   - React Context for app-wide state
   - Local state for component-specific data

3. **Styling:**
   - Custom components for consistent UI
   - Responsive design patterns
   - Platform-specific styling where needed

## Testing

- Unit tests using Jest
- Integration testing
- E2E testing capabilities
- Manual testing procedures

## Deployment

1. **Mobile Apps:**
   - Build and sign Android APK
   - Build and submit iOS app
   - Deploy through respective app stores

2. **Web Applications:**
   - Build production bundles
   - Deploy to hosting service
   - Configure CDN if needed

## Maintenance

- Regular dependency updates
- Security patches
- Performance monitoring
- Error tracking
- User feedback integration

## Support

For technical support and contributions:
- Follow the contribution guidelines in CONTRIBUTING.md
- Adhere to the code of conduct in CODE_OF_CONDUCT.md
- Report security vulnerabilities as per SECURITY.md

## License

This project is licensed under the terms specified in the LICENSE file. 