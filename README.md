# The Awakened Youth - Islamic Column Website

A professional Islamic column website featuring modern design, dark/light themes, and comprehensive content management.

## 🌟 Features

- **Modern Design**: Professional purple-themed interface with smooth animations
- **Dark/Light Mode**: Toggle between themes for comfortable reading
- **Responsive**: Works perfectly on desktop, tablet, and mobile devices
- **Search Functionality**: Find columns and content easily
- **Notification System**: Real-time notifications for new columns
- **Admin Panel**: Complete content management system
- **Interactive About Page**: Professional writer profile with journey cards
- **Column Management**: Create, edit, and publish columns
- **Contact & Feedback**: Direct communication with readers

## 📁 Project Structure

```
deployment-ready/
├── index.html              # Homepage
├── about.html              # About the writer
├── columns.html            # All columns listing
├── column.html             # Single column view
├── contact.html            # Contact form
├── feedback.html           # Q&A and feedback
├── admin.html              # Admin dashboard
├── login.html              # User login
├── register.html           # User registration
├── styles.css              # Main stylesheet
├── pages.css               # Page-specific styles
├── js/                     # JavaScript files
│   ├── auth.js
│   ├── notification-fix.js
│   ├── search.js
│   ├── theme.js
│   ├── about-features.js
│   ├── columns-manager.js
│   └── ...
├── images/                 # Images and assets
│   └── logo.png
├── admin/                  # Admin panel pages
└── partials/               # Reusable components
```

## 🚀 GitHub Pages Deployment

### Method 1: Direct Upload

1. Create a new repository on GitHub
2. Upload all files from `deployment-ready` folder to the repository
3. Go to repository Settings → Pages
4. Select branch: `main` and folder: `/ (root)`
5. Click Save
6. Your site will be live at: `https://yourusername.github.io/repository-name/`

### Method 2: Git Commands

```bash
cd deployment-ready
git init
git add .
git commit -m "Initial commit - The Awakened Youth website"
git branch -M main
git remote add origin https://github.com/yourusername/your-repo-name.git
git push -u origin main
```

Then enable GitHub Pages in repository settings.

## 🎨 Customization

### Colors
Edit CSS variables in `styles.css`:
```css
:root {
    --primary: #663399;
    --accent: #9370DB;
    --bg: #FFFFFF;
}
```

### Logo
Replace `images/logo.png` with your own logo (transparent PNG recommended)

### Content
- Edit HTML files directly for static content
- Use Admin panel for managing columns

## 💻 Local Development

1. Open folder in any code editor
2. Use Live Server extension or Python server:
   ```bash
   python -m http.server 8000
   ```
3. Open browser: `http://localhost:8000`

## 📱 Browser Support

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Mobile browsers

## 🔒 Security Notes

- Admin panel uses localStorage (client-side only)
- For production, implement proper backend authentication
- No sensitive data is stored in the code

## 📄 License

Free to use for Islamic educational purposes.

## 🤲 Credits

Built with dedication to serve the Muslim community.
May Allah accept this effort and make it beneficial for all.

---

**JazakAllahu Khair** for using The Awakened Youth platform!
