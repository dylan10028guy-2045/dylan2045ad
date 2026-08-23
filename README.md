# dylan2045ad

A full-stack application deployed to GitHub Pages with automated CI/CD.

## Features

- 🎨 Modern frontend with HTML, CSS, and JavaScript
- ⚙️ Express.js backend server
- 🚀 Automated deployment with GitHub Actions
- 📱 Responsive design
- ⚡ Fast and lightweight

## Getting Started

### Prerequisites
- Node.js 18+
- npm

### Local Development

1. Clone the repository:
```bash
git clone https://github.com/dylan10028guy-2045/dylan2045ad.git
cd dylan2045ad
```

2. Install dependencies:
```bash
npm install
```

3. Run the development server:
```bash
npm run dev
```

The app will be available at `http://localhost:3000`

### Build for Production

```bash
npm run build
```

## Deployment

This project is automatically deployed to GitHub Pages on every push to the `main` branch.

The deployment workflow:
1. Installs dependencies
2. Builds the application
3. Uploads the `public/` directory to GitHub Pages
4. Deploys automatically

### View Your Site

Your live site will be available at:
```
https://dylan10028guy-2045.github.io/dylan2045ad/
```

## Project Structure

```
dylan2045ad/
├── public/              # Static files served by Express
│   ├── index.html      # Main HTML file
│   ├── styles.css      # Stylesheet
│   └── app.js          # Frontend JavaScript
├── server.js           # Express server
├── package.json        # Project dependencies
└── .github/
    └── workflows/
        └── deploy.yml  # GitHub Actions deployment workflow
```

## Technologies

- **Frontend**: HTML5, CSS3, JavaScript
- **Backend**: Express.js
- **Deployment**: GitHub Pages
- **CI/CD**: GitHub Actions

## License

ISC

## Author

dylan10028guy-2045
