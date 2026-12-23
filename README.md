# 🎆 2027 Bilingual Greeting Generator

A modern, client-side greeting card creator supporting English and Bangla. Users personalize a card with their name, choose from three curated themes, and export it as a high-resolution PNG or share it directly via the Web Share API.

![Tech](https://img.shields.io/badge/Vue_3-CDN-brightgreen) ![Tech](https://img.shields.io/badge/html2canvas-Export-blue) ![Tech](https://img.shields.io/badge/Web_Share_API-Native-orange)

## ✨ Features

- **Bilingual Support**: Seamless English ↔ বাংলা switching with proper font rendering (Hind Siliguri for Bangla)
- **Three Curated Themes**: Gold (elegant dark), Neon (cyberpunk glow), Pastel (soft gradient)
- **Live Preview**: Real-time reactive updates as users type or change options
- **High-Res Export**: 2x scale html2canvas capture for crisp social media sharing
- **Native Sharing**: Uses Web Share API to share the generated image directly to WhatsApp, Instagram, Messages, etc.
- **Graceful Fallback**: Auto-downloads if Web Share API is unsupported
- **Zero Backend**: Everything runs client-side — no server, no uploads, no privacy concerns
- **Responsive**: Works on mobile and desktop with adaptive card sizing

## 🚀 Getting Started

No build step required.

1. Save the code as `index.html`
2. Open in any modern browser
3. Customize → Download or Share

> ⚠️ **Web Share API Note**: Native file sharing requires HTTPS and a supported browser (Chrome/Edge/Safari on mobile). On unsupported browsers, the app gracefully falls back to downloading the image.

## 🎨 Theme Customization

Themes are defined in two places that must stay in sync:

| Location | Purpose |
|----------|---------|
| CSS `.theme-{name}` | Visual styling (gradients, colors, shadows) |
| JS `themes[]` array | Theme selector pill labels and IDs |

To add a new theme:
1. Add a `.theme-newname` CSS class with your styles
2. Add `{ id: 'newname', label: '🎨 Label' }` to the `themes` array
3. Done — Vue handles the rest reactively

## 🌐 Adding More Languages

Add a new key to the `translations` object in the Vue data:

```js
hi: {
    greeting: 'नया साल मुबारक!',
    subtext: 'शुभकामनाएं',
    placeholder: 'आपका नाम'
}
