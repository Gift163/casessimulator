# Case Opening Simulator

A modern web application where you can open cases and get random items with different rarities and values.

## 🌐 **Live Demo**

**Play Online:** [Case Opening Simulator](https://your-username.github.io/case-opening-simulator/)

## Features

- 🎰 **4 Different Case Types**: Common, Rare, Epic, and Legendary cases with varying prices and item pools
- 🎁 **Random Item System**: Weighted random selection based on item rarity
- 💰 **Virtual Economy**: Buy cases, sell items, and manage your balance
- 📦 **Inventory Management**: View and sell your won items
- 🎨 **Beautiful UI**: Modern glass-morphism design with smooth animations
- 📱 **Responsive Design**: Works on desktop and mobile devices

## Item Rarities

- **Common** (⚪): 40% chance, low value items
- **Uncommon** (🟢): 30% chance, moderate value items  
- **Rare** (🔵): 20% chance, higher value items
- **Epic** (🟣): 8% chance, valuable items
- **Legendary** (🟡): 1.5% chance, very valuable items
- **Mythic** (🔴): 0.5% chance, extremely rare and valuable items

## 🚀 **Quick Start (No Installation)**

Simply open `index-standalone.html` in your web browser - no installation required!

## Getting Started

### Prerequisites

- Node.js (version 14 or higher) - only needed for React version
- npm or yarn

### Installation

1. Clone or download this project
2. Open a terminal in the project directory
3. Install dependencies:

```bash
npm install
```

### Running the Application

Start the development server:

```bash
npm run dev
```

The application will open automatically in your browser at `http://localhost:3000`

### Building for Production

To create a production build:

```bash
npm run build
```

To preview the production build:

```bash
npm run preview
```

## 🌐 **Deploy to Web (Make it Accessible Online)**

### Option 1: GitHub Pages (Recommended - Free)

1. **Create a GitHub account** at https://github.com
2. **Create a new repository** named `case-opening-simulator`
3. **Upload your files** to the repository
4. **Go to Settings > Pages**
5. **Select source**: "Deploy from a branch"
6. **Select branch**: `main` and folder `/ (root)`
7. **Save** - your site will be available at `https://your-username.github.io/case-opening-simulator/`

### Option 2: Netlify (Free)

1. **Go to** https://netlify.com
2. **Sign up** for a free account
3. **Drag and drop** your project folder
4. **Get a URL** like `https://your-site-name.netlify.app`

### Option 3: Vercel (Free)

1. **Go to** https://vercel.com
2. **Sign up** for a free account
3. **Import your GitHub repository**
4. **Deploy** - get a URL like `https://your-project.vercel.app`

## How to Play

1. **Start with $1000** balance
2. **Choose a case** from the available options
3. **Click "Open Case"** to start the opening animation
4. **Wait for the result** - you'll get a random item based on rarity weights
5. **Check your inventory** to see all your won items
6. **Sell items** to get money back and continue opening more cases

## Case Types

| Case Type | Price | Possible Items |
|-----------|-------|----------------|
| Common Case | $50 | Common, Uncommon, Rare |
| Rare Case | $150 | Uncommon, Rare, Epic |
| Epic Case | $500 | Rare, Epic, Legendary |
| Legendary Case | $1000 | Epic, Legendary, Mythic |

## Technologies Used

- **React 18** - Frontend framework
- **Vite** - Build tool and development server
- **CSS3** - Styling with modern features like glass-morphism
- **JavaScript ES6+** - Modern JavaScript features

## Project Structure

```
src/
├── components/
│   ├── CaseGrid.jsx      # Displays available cases
│   ├── CaseOpening.jsx   # Case opening animation and result
│   ├── Header.jsx        # App header with balance
│   ├── Inventory.jsx     # Inventory management
│   └── *.css            # Component-specific styles
├── App.jsx              # Main application component
├── main.jsx             # React entry point
└── index.css            # Global styles
```

Enjoy opening cases and collecting rare items! 🎰✨ 