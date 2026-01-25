# 🎂 Interactive Birthday Celebration Website

A multi-page interactive birthday website featuring animated celebrations, photo galleries, personalized gift messages, and a grand finale. Built with pure HTML, CSS, and JavaScript for an unforgettable birthday experience.

## ✨ Features Overview

### 🎉 Page 1: Birthday Cake Landing (index.html)
- **Interactive birthday cake** with animated candles
- **Blow the candles**: Click each flame to blow them out
- **Birthday song** plays using Web Audio API
- **Floating balloons** with smooth animations
- **Confetti explosions** and firework effects
- **Responsive celebration** sequence

### 📸 Page 2: Photo Gallery (gallery.html)
- **Three Memory Categories**:
  - Personal memories (You)
  - Friends gallery
  - Family & relatives
- **Surprise Me! Feature**:
  - Random photo selector from all categories
  - Dynamic sassy messages that change with each selection
  - Category-specific personalized compliments
  - In-modal "Another Surprise!" button for continuous browsing
- **Instagram-inspired card design** with glassmorphism
- **Modal image viewer** with smooth transitions
- **Grid and single-photo viewing modes**

### 🎁 Page 3: Gift Messages (gifts.html)
- **8 personalized message cards** from different people
- **Click-to-reveal** message modals with animations
- **Confetti burst** when opening each card
- **Unique gradient themes** for each person
- **Heartfelt birthday wishes** with custom signatures
- **Smooth modal animations** with backdrop blur

### 🎆 Page 4: Grand Finale (finale.html)
- **Epic celebration button** that triggers:
  - Birthday song playback
  - Continuous fireworks display
  - Balloon animations
  - Confetti rain
  - Emoji bursts
- **Heartfelt final message** with golden highlights
- **10-second celebration sequence**
- **Professional closing** with inspiring wishes
  

## 🚀 Getting Started- HOW TO DEPLOY:-

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- No installations or dependencies required
- Works offline once downloaded

### Installation

1. **Download/Clone the Project**
   ```bash
   git clone https://github.com/yourusername/birthday-website.git
   cd birthday-website
   ```

2. **Project Structure**
   ```
   birthday-website/
   │
   ├── index.html          # Landing page with cake
   ├── gallery.html        # Photo gallery page
   ├── gifts.html          # Gift messages page
   ├── finale.html         # Grand finale page
   ├── README.md           # This file
   │
   └── photos/             # Image directory
       ├── WhatsApp Image...jpeg
       ├── New folder/
       └── ...
   ```

3. **Add Your Photos**
   - Place images in the same directory as HTML files
   - Create a "New folder" subdirectory if needed
   - Supported formats: `.jpg`, `.jpeg`, `.png`
   - change from line 506, 556 and 509 in gallery.html to the img path for Memories of You, Memories with Friends and Memories with Family & Relatives
   - for surprise message- can change from line 645, 663 and 681

4. **Customize Content**
   - Replace "NAME" with the birthday person's name
   - Update "[DATE]" with the birth date
   - Modify "PERSON 1", "PERSON 2", etc. with actual names
   - Edit gift messages in `gifts.html`

5. **Launch**
   - Open `index.html` in your browser
   - Follow the celebration flow through all pages



## 🎨 Customization Guide

### Changing Names

**In all HTML files**, replace:
```html
<!-- Replace NAME with the person's name -->
Happy Birthday NAME!

<!-- Replace DATE -->
[ DATE ]

<!-- Replace PERSON 1, PERSON 2, etc. -->
<div class="gift-name">PERSON 1</div>
```

### Updating Photos

**In gallery.html**, update the `memories` object:
```javascript
const memories = {
    a: {
        title: "Memories of You",
        photos: [
            "your-photo-1.jpeg",
            "your-photo-2.jpeg",
            // Add your photos here
        ]
    }
};
```

### Customizing Messages

**In gifts.html**, edit the `giftMessages` object:
```javascript
const giftMessages = {
    1: {
        icon: "💜",
        title: "Best Wishes from [Name]",
        paragraphs: [
            "Your custom message here...",
            "More paragraphs..."
        ],
        signature: "— Your [Relation]"
    }
};
```

### Modifying Sassy Messages

**In gallery.html**, update `sassyMessages`:
```javascript
const sassyMessages = {
    a: [
        "Your custom message 1! 💁‍♀️✨",
        "Your custom message 2! 🌟"
    ]
};
```

### Color Customization

**Gradient backgrounds:**
```css
/* Primary gradient (most pages) */
background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);

/* Cake page gradient */
background: linear-gradient(135deg, black 0%, #764ba2 100%);

/* Button gradients */
background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
```

## 🛠️ Technical Details

### Technologies Used
- **HTML5**: Semantic structure
- **CSS3**: 
  - Flexbox & Grid layouts
  - CSS animations and keyframes
  - Glassmorphism effects
  - Media queries
- **Vanilla JavaScript**: 
  - Web Audio API for music
  - Canvas animations
  - Dynamic DOM manipulation
  - Session storage for navigation
  - Event handling

### Browser Compatibility
- ✅ Chrome 88+
- ✅ Firefox 94+
- ✅ Safari 14+
- ✅ Edge 88+

### Performance Features
- CSS-based animations (hardware accelerated)
- Efficient particle systems
- Lazy loading for images
- Optimized event listeners
- Minimal external dependencies

### Mobile Optimizations
- Single column layouts
- Touch-friendly buttons
- Reduced particle effects
- Optimized font sizes
- Streamlined animations



## 🌐 Hosting Options

### Free Hosting
- **GitHub Pages**: Perfect for static sites
  ```bash
  # Enable in repository settings
  Settings → Pages → Source: main branch
  ```
- **Netlify**: Drag-and-drop deployment
- **Vercel**: One-click deployment
- **Firebase Hosting**: Google's hosting solution
