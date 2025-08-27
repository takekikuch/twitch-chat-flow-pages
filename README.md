# Twitch Chat Flow - GitHub Pages

This repository contains the GitHub Pages website for **Twitch Chat Flow**, an iOS Safari Web Extension that transforms Twitch chat into Niconico-style danmaku (bullet comments).

## 🌐 Live Website

**Website URL**: `https://takekikuch.github.io/twitch-chat-flow-pages/`

## 📱 App Information

- **App Name**: Twitch Chat Flow
- **Platform**: iOS Safari Web Extension
- **Minimum Requirements**: iOS 15.0+, Safari 15+
- **Price**: Free
- **Bundle ID**: `com.takekikuch.TwitchChatFlow.TwitchChatFlow`

## 🗂️ Repository Structure

```
docs/
├── index.html                 # Main landing page
├── privacy-policy.html        # Privacy Policy (required for App Store)
├── support.html              # Support & FAQ page
├── assets/
│   ├── css/
│   │   └── style.css         # Main stylesheet
│   └── images/
│       └── logo.png          # App logo
└── README.md                 # This file
```

## 📋 Pages Overview

### 🏠 **index.html**
- Main landing page
- App features and benefits
- Download links and setup instructions
- System requirements
- Important disclaimers about unofficial status

### 🔒 **privacy-policy.html**  
- Comprehensive privacy policy
- GDPR & CCPA compliance
- Clear "no data collection" statements
- Local data storage explanation
- Required for App Store submission

### 🛠️ **support.html**
- Detailed FAQ section
- Step-by-step troubleshooting guide
- System requirements
- Contact information
- Usage tips and best practices

## 🎨 Design Features

- **Modern, responsive design** - Works on all devices
- **Purple theme** - Matches app branding (`#662d91`)
- **Accessibility focused** - Proper contrast and semantic HTML
- **Fast loading** - Optimized CSS and minimal dependencies
- **SEO friendly** - Proper meta tags and structure

## 🚀 Setup Instructions

### For GitHub Pages Deployment

1. Create a new repository named `twitch-chat-flow-pages`
2. Upload all files from the `docs/` directory to the repository root
3. Go to repository Settings → Pages
4. Set source to "Deploy from a branch"
5. Select `main` branch and `/ (root)` folder
6. Your site will be available at `https://[username].github.io/twitch-chat-flow-pages/`

### Local Development

```bash
# Clone the repository
git clone https://github.com/takekikuch/twitch-chat-flow-pages.git
cd twitch-chat-flow-pages

# Serve locally (Python 3)
python -m http.server 8000

# Or with Node.js
npx serve .

# Visit http://localhost:8000
```

## 📱 App Store Requirements

This website fulfills App Store Connect requirements:

- ✅ **Privacy Policy URL**: `/privacy-policy.html`
- ✅ **Support URL**: `/support.html`
- ✅ **Marketing URL**: `/` (main page)

## ⚠️ Important Notes

- **Unofficial App**: This is not affiliated with Twitch Interactive Inc.
- **Privacy First**: No analytics, tracking, or data collection
- **iOS Only**: Currently only supports iOS Safari
- **Free App**: No in-app purchases or subscriptions

## 🔧 Customization

### Colors
Primary colors are defined in CSS variables:
```css
:root {
    --primary-color: #662d91;    /* App purple */
    --secondary-color: #9146ff;  /* Twitch purple */
    --accent-color: #f0f0ff;     /* Light accent */
}
```

### Logo
Replace `assets/images/logo.png` with your app icon:
- **Size**: 512x512px recommended
- **Format**: PNG with transparent background
- **Style**: Square with rounded corners applied via CSS

### Content
Edit the HTML files directly to update:
- App descriptions
- Feature lists
- FAQ content
- Contact information

## 📊 Analytics

Currently **no analytics** are implemented to maintain privacy compliance. If you need analytics, consider privacy-focused options like:
- Plausible Analytics
- Simple Analytics  
- Self-hosted solutions

## 🤝 Contributing

This is a website for a specific iOS app, but if you find bugs or have suggestions:

1. Open an issue in the main app repository
2. Suggest improvements via GitHub Issues
3. Submit pull requests for fixes

## 📄 License

This website code is available under the MIT License. The Twitch Chat Flow app and its assets remain under their respective licenses.

---

**Built for**: [Twitch Chat Flow iOS App](https://github.com/takekikuch/TwitchChatFlowforiOS)  
**Website**: https://takekikuch.github.io/twitch-chat-flow-pages/  
**Last Updated**: August 26, 2025