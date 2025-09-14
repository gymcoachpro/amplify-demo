# 🚀 AWS Amplify Demo App

A modern React application ready for deployment to AWS Amplify. This is a basic web application with an interactive counter and modern UI design.

## ✨ Features

- **React 18** with modern hooks
- **Responsive Design** that works on all devices
- **Interactive Counter** with increment, decrement, and reset functionality
- **Modern UI** with gradient backgrounds and smooth animations
- **AWS Amplify Ready** with proper configuration files
- **Production Optimized** build process

## 🛠️ Local Development

### Prerequisites

- Node.js (version 14 or higher)
- npm or yarn

### Installation

1. Clone this repository:

   ```bash
   git clone <your-repo-url>
   cd amplify-demo-app
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the development server:

   ```bash
   npm start
   ```

4. Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

### Available Scripts

- `npm start` - Runs the app in development mode
- `npm run build` - Builds the app for production
- `npm test` - Launches the test runner
- `npm run eject` - Ejects from Create React App (one-way operation)

## 🚀 AWS Amplify Deployment

### Step 1: Push to GitHub

1. Create a new repository on GitHub
2. Initialize git in your project directory:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin <your-github-repo-url>
   git push -u origin main
   ```

### Step 2: Deploy to AWS Amplify

1. Go to the [AWS Amplify Console](https://console.aws.amazon.com/amplify/)
2. Click "New app" → "Host web app"
3. Choose "GitHub" as your source
4. Authorize GitHub if prompted
5. Select your repository: `amplify-demo-app`
6. Choose the branch: `main`
7. Review the build settings (they should auto-detect correctly):
   - **Build command**: `npm run build`
   - **Output directory**: `build`
   - **Base directory**: (leave empty)
8. Click "Save and deploy"

### Step 3: Wait for Deployment

- AWS Amplify will automatically build and deploy your app
- You'll get a live URL once deployment is complete
- Any future pushes to your main branch will trigger automatic deployments

## 📁 Project Structure

```
amplify-demo-app/
├── public/
│   └── index.html          # Main HTML template
├── src/
│   ├── App.js              # Main React component
│   ├── App.css             # Component styles
│   ├── index.js            # React entry point
│   └── index.css           # Global styles
├── amplify.yml             # AWS Amplify build configuration
├── package.json            # Dependencies and scripts
├── .gitignore              # Git ignore rules
└── README.md               # This file
```

## 🎨 Customization

### Changing the App

- Edit `src/App.js` to modify the main component
- Update `src/App.css` to change the styling
- Add new components in the `src/` directory

### Build Configuration

The `amplify.yml` file contains the build configuration for AWS Amplify:

```yaml
version: 1
frontend:
  phases:
    preBuild:
      commands:
        - npm install
    build:
      commands:
        - npm run build
  artifacts:
    baseDirectory: build
    files:
      - "**/*"
  cache:
    paths:
      - node_modules/**/*
```

## 🔧 Troubleshooting

### Common Issues

1. **Build fails**: Check that all dependencies are in `package.json`
2. **404 errors**: Ensure `baseDirectory` in `amplify.yml` is set to `build`
3. **Styling issues**: Verify CSS files are imported correctly

### Getting Help

- Check the [AWS Amplify Documentation](https://docs.aws.amazon.com/amplify/)
- Review the [React Documentation](https://reactjs.org/docs/getting-started.html)

## 📄 License

This project is licensed under the MIT License - see the package.json file for details.

## 🎉 Success!

Once deployed, your app will be available at a URL like:
`https://main.d1234567890.amplifyapp.com`

You can customize the domain name in the AWS Amplify console if needed.

---

**Happy coding! 🚀**
