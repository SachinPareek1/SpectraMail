# 🚀 Cyber Mail - Temporary Email Service

A futuristic temporary email web application with cyberpunk aesthetics, built with React, TypeScript, and the Mail.tm API.

![Cyber Mail](src/assets/cyber-hero.jpg)

## ⚡ Features

- **🔒 Anonymous Email Generation** - Create temporary email addresses instantly without registration
- **📧 Real-time Inbox** - Auto-refresh every 10 seconds for new messages
- **👁️ Message Viewer** - Full message preview with HTML/text content
- **🎨 Cyberpunk UI** - Futuristic dark theme with neon glows and glassmorphism
- **📱 Responsive Design** - Works perfectly on all devices
- **⚙️ Settings Panel** - Customize themes and notification preferences
- **🗑️ Message Management** - Delete unwanted messages
- **📋 Copy to Clipboard** - Quick email address copying with notifications

## 🛠️ Tech Stack

### Frontend
- **React 18** - Modern React with hooks
- **TypeScript** - Type-safe development
- **Vite** - Lightning-fast build tool
- **Tailwind CSS** - Utility-first styling
- **Framer Motion** - Smooth animations
- **React Router** - Client-side routing
- **Lucide React** - Modern icon set
- **React Hot Toast** - Beautiful notifications

### Backend Integration
- **Mail.tm API** - Temporary email service
- **Axios** - HTTP client for API calls

## 🎨 Design Features

### Cyberpunk Theme
- Dark gradient backgrounds (purple, deep blue, black)
- Neon glow accents in cyan (#00FFFF), magenta (#FF00FF), lime green (#7CFF00)
- Glassmorphism panels with backdrop blur
- Custom fonts: Orbitron (headings) and Rajdhani (body)

### Animations
- Page transitions with fade/slide effects
- Neon hover glows on interactive elements
- Animated cyber loaders
- Pulse effects for new mail notifications
- Staggered animations for message lists
- Cyber scan effects and glowing elements

## 🚀 Quick Start

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd cyber-mail

# Install dependencies
npm install

# Start development server
npm run dev
```

### Development Scripts

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Type checking
npm run type-check

# Lint code
npm run lint
```

## 📱 Pages & Navigation

### 🏠 Landing Page (`/`)
- Hero section with cyberpunk animations
- Feature showcase
- Call-to-action to generate temporary email

### 📊 Dashboard (`/dashboard`)
- Email generation with domain selection
- Real-time inbox with auto-refresh
- Message list with delete functionality
- Copy email address to clipboard

### 📄 Message View (`/message/:id`)
- Full message content display
- HTML and text message support
- Message metadata (sender, date, size)
- Delete message functionality

### ⚙️ Settings (`/settings`)
- Theme customization
- Auto-refresh toggle
- Notification preferences
- App information

### 🚫 404 Page
- Cyberpunk-themed error page
- Navigation back to dashboard

## 🔧 API Integration

The app integrates with the **Mail.tm API** for:

- **Domain Management** - Fetch available email domains
- **Account Creation** - Generate temporary email accounts
- **Authentication** - JWT token-based auth
- **Message Management** - Fetch, view, and delete messages

### API Service (`src/lib/mail-service.ts`)

```typescript
// Example usage
const mailService = new MailService();

// Get available domains
const domains = await mailService.getDomains();

// Create account
await mailService.createAccount('user@domain.com', 'password');

// Get authentication token
const { token } = await mailService.getToken('user@domain.com', 'password');

// Fetch messages
const messages = await mailService.getMessages(token);
```

## 🎯 Key Components

### Design System
- **Color Tokens** - HSL-based cyberpunk color palette
- **Glassmorphism** - Backdrop blur with subtle gradients
- **Typography** - Orbitron and Rajdhani font families
- **Animations** - Framer Motion with custom keyframes

### UI Components
- **Cyber Buttons** - Neon glow effects with scan animations
- **Glass Panels** - Transparent cards with blur effects
- **Neon Text** - Gradient text with glow shadows
- **Cyber Inputs** - Futuristic form inputs with focus effects

## 🔒 Security Features

- **No Data Storage** - No personal information stored locally
- **JWT Authentication** - Secure token-based API access
- **HTML Sanitization** - Safe message content rendering
- **CORS Handling** - Proper cross-origin request management

## 📱 Responsive Design

- **Mobile-First** - Optimized for all screen sizes
- **Touch-Friendly** - Large tap targets for mobile devices
- **Adaptive Layout** - Flexible grid systems
- **Performance** - Optimized animations for mobile devices

## 🎨 Customization

### Theme Colors
The app supports multiple cyberpunk color schemes:
- **Cyber Blue** - Classic cyan and blue tones
- **Cyber Purple** - Magenta and purple gradient
- **Cyber Green** - Lime and emerald accents
- **Cyber Red** - Red and orange highlights

### Animation Controls
- Toggle auto-refresh functionality
- Adjust animation speeds
- Enable/disable glow effects
- Customize transition timings

## 📊 Performance

- **Fast Loading** - Vite-optimized build process
- **Code Splitting** - Route-based code splitting
- **Asset Optimization** - Compressed images and fonts
- **Efficient Rendering** - React 18 concurrent features

## 🐛 Error Handling

- **API Error Management** - Graceful error handling with user feedback
- **Network Issues** - Retry mechanisms and offline detection
- **Authentication Errors** - Automatic token refresh
- **User Feedback** - Toast notifications for all actions

## 🔧 Configuration

### Environment Setup
No environment variables needed for basic functionality. The app uses the public Mail.tm API.

### Build Configuration
- **Vite Config** - Optimized for development and production
- **TypeScript** - Strict type checking enabled
- **Tailwind CSS** - Custom design system integration
- **ESLint** - Code quality and consistency

## 📈 Future Enhancements

- **Push Notifications** - Browser notifications for new messages
- **Message Attachments** - Support for file attachments
- **Email Forwarding** - Forward messages to permanent email
- **Bulk Operations** - Select and delete multiple messages
- **Dark/Light Themes** - Additional theme options
- **Offline Support** - Progressive Web App capabilities

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **Mail.tm** - For providing the temporary email API
- **Tailwind CSS** - For the utility-first CSS framework
- **Framer Motion** - For smooth animations
- **Lucide** - For beautiful icons
- **React Team** - For the amazing framework

---

**Built with ❤️ and cyberpunk aesthetics**

*Experience the future of temporary email with Cyber Mail!*