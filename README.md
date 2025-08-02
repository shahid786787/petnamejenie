# PawPrint - Pet Name Generator

A fully offline pet name generator that helps you find the perfect name for your pet based on personality traits and characteristics.

## Features

- 🐕 **Multiple Pet Types**: Dogs, cats, birds, rabbits, and more
- 👫 **Gender Selection**: Male, female, or unisex names
- 🎭 **Personality Traits**: Choose up to 3 traits to match your pet's character
- 📄 **PDF Export**: Save generated names as a professional PDF
- 🌙 **Dark Mode**: Toggle between light and dark themes
- 📱 **Responsive Design**: Works perfectly on mobile and desktop
- 🔒 **100% Offline**: No external APIs, completely private

## Deployment on Netlify

### Option 1: Deploy from GitHub

1. **Push to GitHub**:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin YOUR_GITHUB_REPO_URL
   git push -u origin main
   ```

2. **Connect to Netlify**:
   - Go to [Netlify](https://netlify.com)
   - Click "New site from Git"
   - Choose your GitHub repository
   - Netlify will automatically detect the build settings from `netlify.toml`

### Option 2: Direct Deploy

1. **Build the project**:
   ```bash
   npm install
   npm run build
   ```

2. **Deploy the `dist/public` folder** to Netlify via drag & drop

### Build Settings

The project is pre-configured with:
- **Build command**: `npm run build`
- **Publish directory**: `dist/public`
- **Node version**: 20

## Local Development

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build
```

## Tech Stack

- **Frontend**: React 18 + TypeScript + Vite
- **UI**: shadcn/ui + Tailwind CSS
- **Icons**: Lucide React
- **PDF Generation**: jsPDF
- **Deployment**: Netlify-ready

## Project Structure

```
├── client/          # React frontend
├── netlify/         # Netlify functions
├── shared/          # Shared TypeScript types
├── netlify.toml     # Netlify configuration
└── README.md        # This file
```

## License

MIT License - feel free to use this project for personal or commercial purposes.