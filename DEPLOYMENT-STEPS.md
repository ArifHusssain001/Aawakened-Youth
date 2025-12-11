# 🚀 GitHub Pages Deployment - Step by Step

## Tayyari (Preparation)

Aapke paas ye folder hai: `deployment-ready`
Is folder mein sab kuch ready hai GitHub ke liye!

## Method 1: GitHub Website Se Upload (Sabse Aasan)

### Step 1: GitHub Account
1. https://github.com par jao
2. Login karo (ya account banao agar nahi hai)

### Step 2: New Repository Banao
1. GitHub par "+" button click karo (top right)
2. "New repository" select karo
3. Repository name likho: `the-awakened-youth` (ya koi bhi naam)
4. Description: "Islamic Column Website"
5. **Public** select karo
6. "Create repository" click karo

### Step 3: Files Upload Karo
1. Repository page par "uploading an existing file" link click karo
2. `deployment-ready` folder ke ANDAR ki saari files select karo
   - Sab HTML files
   - CSS files
   - js folder
   - images folder
   - admin folder
   - partials folder
   - README.md
3. Drag & drop karo ya "choose your files" se select karo
4. Commit message likho: "Initial website upload"
5. "Commit changes" click karo

### Step 4: GitHub Pages Enable Karo
1. Repository mein "Settings" tab par jao
2. Left sidebar mein "Pages" click karo
3. Source section mein:
   - Branch: `main` select karo
   - Folder: `/ (root)` select karo
4. "Save" button click karo
5. Wait karo 2-3 minutes

### Step 5: Website Live!
- Aapki website live ho jayegi: `https://yourusername.github.io/the-awakened-youth/`
- Link copy karo aur share karo!

---

## Method 2: Git Commands Se (Advanced)

Agar aapke paas Git installed hai:

```bash
# Step 1: Folder mein jao
cd deployment-ready

# Step 2: Git initialize karo
git init

# Step 3: Files add karo
git add .

# Step 4: Commit karo
git commit -m "Initial commit - The Awakened Youth website"

# Step 5: Branch rename karo
git branch -M main

# Step 6: GitHub repository connect karo
git remote add origin https://github.com/yourusername/the-awakened-youth.git

# Step 7: Push karo
git push -u origin main
```

Phir GitHub Pages enable karo (Method 1 ke Step 4 dekho)

---

## ✅ Verification Checklist

Website live hone ke baad check karo:

- [ ] Homepage load ho raha hai
- [ ] Logo dikh raha hai
- [ ] Navigation links kaam kar rahe hain
- [ ] About page properly show ho raha hai
- [ ] Columns page accessible hai
- [ ] Contact form dikh raha hai
- [ ] Dark/Light theme toggle kaam kar raha hai
- [ ] Mobile par responsive hai

---

## 🔧 Agar Koi Problem Ho

### Logo Nahi Dikh Raha
- Check karo `images/logo.png` file upload hui hai
- Browser cache clear karo (Ctrl + Shift + R)

### CSS Load Nahi Ho Raha
- Verify karo `styles.css` aur `pages.css` upload hui hain
- Hard refresh karo (Ctrl + F5)

### JavaScript Kaam Nahi Kar Raha
- Check karo `js` folder saari files ke saath upload hua hai
- Browser console check karo (F12)

### 404 Error
- Verify karo files root folder mein hain (kisi subfolder mein nahi)
- GitHub Pages settings check karo

---

## 📱 Share Karo

Website live hone ke baad:

1. Link copy karo
2. Social media par share karo
3. WhatsApp groups mein send karo
4. Email signature mein add karo

---

## 🤲 Dua

May Allah (SWT) accept this effort and make it a source of continuous reward (Sadaqah Jariyah).

**Ameen!**
