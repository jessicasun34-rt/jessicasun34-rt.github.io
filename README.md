# Jessica Sun - Designer Portfolio

A modern, responsive portfolio website for Jessica Sun, a designer looking to connect with new clients.

## Features

- 🎨 Clean, modern design with smooth animations
- 📱 Fully responsive (mobile, tablet, desktop)
- 🚀 Single-page application with smooth scrolling
- 💼 Portfolio showcase section
- 📧 Contact section with social links
- ⚡ Fast loading, lightweight, no dependencies

## How to Host on GitHub Pages

### Step 1: Create a GitHub Repository

1. Go to [GitHub](https://github.com) and sign in
2. Click the "+" icon in the top right and select "New repository"
3. Name your repository (e.g., `portfolio` or `jessicasun-portfolio`)
4. Make it Public
5. Click "Create repository"

### Step 2: Upload Your Files

1. Click "uploading an existing file"
2. Drag and drop the `index.html` file
3. Commit the changes

### Step 3: Enable GitHub Pages

1. Go to your repository Settings
2. Scroll down to "Pages" in the left sidebar
3. Under "Source", select "Deploy from a branch"
4. Select the `main` branch and `/(root)` folder
5. Click "Save"

### Step 4: Access Your Website

Your website will be live at:
```
https://[your-username].github.io/[repository-name]/
```

For example: `https://jessicasun.github.io/portfolio/`

## Customization

### Update Personal Information

Edit the `index.html` file to update:

- **Name**: Change "Jessica Sun" throughout the file
- **Contact Links**: Update email, LinkedIn, and Dribbble URLs in the contact section
- **About Section**: Modify the text and skills
- **Portfolio Items**: Update project descriptions and categories

### Color Scheme

The color scheme is defined in CSS variables at the top of the style section:

```css
:root {
    --primary-color: #2d3748;
    --accent-color: #f59e0b;
    --text-color: #1a202c;
    --text-light: #718096;
    --bg-light: #f7fafc;
    --white: #ffffff;
}
```

Change these values to customize the colors.

### Add Real Project Images

Replace the emoji placeholders with real images:

1. Upload your images to the repository
2. Replace the `.portfolio-image` div content with:
   ```html
   <img src="your-image.jpg" alt="Project name" style="width: 100%; height: 100%; object-fit: cover;">
   ```

## Custom Domain (Optional)

To use a custom domain like `jessicasun.com`:

1. Purchase a domain from a registrar
2. In your GitHub repository, create a file named `CNAME` (no extension)
3. Add your domain name to this file (e.g., `www.jessicasun.com`)
4. Configure your domain's DNS settings to point to GitHub Pages
5. Add these A records:
   - 185.199.108.153
   - 185.199.109.153
   - 185.199.110.153
   - 185.199.111.153

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## License

Feel free to use this template for your own portfolio!

---

Built with ❤️ for designers everywhere
