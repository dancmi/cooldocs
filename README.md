# c00l d0cuments! - Simple Archive

**90s Academic Library Aesthetic with Real Documents**

A simple, navigable website featuring declassified government documents with authentic 90s web styling.

## 🏛️ Features

- **Clean, Simple Navigation** - Direct links to documents, no complex interfaces
- **Real PDF Downloads** - Actual declassified documents 
- **90s Academic Aesthetic** - Capitol building background, earth tones, pixelated GIFs
- **Mobile Responsive** - Works on all devices
- **Raxlen Slice Music** - Embedded YouTube player for authentic hypnospace vibes
- **Individual Document Pages** - Serious academic descriptions with direct download links

## 📁 Site Structure

```
index.html              - Main page with document links
styles.css              - Main page styling
doc-styles.css          - Individual document page styling
[document-name].html    - Individual document pages
*.pdf                   - Actual PDF documents
*.gif, *.jpg            - 90s-style images
```

## 🚀 How to Host

### GitHub Pages (Recommended)
1. Create new GitHub repository
2. Upload all files
3. Enable Pages in Settings
4. Site will be live at `https://yourusername.github.io/repo-name`

### Netlify
1. Go to netlify.com
2. Drag and drop the entire folder
3. Get instant hosting

## 📄 Adding New Documents

### 1. Add the PDF
- Place PDF file in main directory
- Use descriptive filename like `document-name.pdf`

### 2. Add Link to Main Page
Edit `index.html` and add to appropriate category:
```html
<li><a href="document-name.html">Document Title (Year)</a> - Brief description</li>
```

### 3. Create Document Page
Copy an existing document page (like `simple-sabotage.html`) and modify:
- Change title and metadata
- Update description, significance, quote, and impact
- Update PDF link
- Choose appropriate GIF

## 🎨 Customizing

### Colors
Edit CSS variables in `styles.css` and `doc-styles.css`:
```css
:root {
    --primary-bg: #2d2b28;
    --text-primary: #e8e3d8;
    --highlight: #8b7355;
}
```

### Images
- Replace `istockphoto-1471251637-612x612.jpg` for background
- Add new GIFs to directory
- Update image references in HTML

### Music
Replace YouTube embed in `index.html`:
```html
<iframe src="https://www.youtube.com/embed/YOUR_VIDEO_ID"></iframe>
```

## 📱 Browser Compatibility

- ✅ Chrome/Edge: Full support
- ✅ Firefox: Full support  
- ✅ Safari: Full support
- ✅ Mobile browsers: Responsive design

## 🎯 Current Documents

### Included PDFs:
- Simple Sabotage Field Manual (1944)
- Acoustic Kitty Memo (1967) 
- Gay Bomb Memo (1994)
- Rockefeller Commission Report (1975)
- Three Mile Island Report (1979)
- Strategic Defense Initiative Briefings (1983)
- Eisenhower Farewell Address (1961)
- DARPA Overview (2021)
- Brown & Williamson Tobacco Memo (1969)
- Imperial Oil Global Warming Research (1991)
- Project Pigeon (1960)

### Document Pages Created:
- simple-sabotage.html
- acoustic-kitty.html
- operation-northwoods.html  
- gay-bomb.html

**Note:** More document pages can be created following the same pattern.

## 🔧 Technical Notes

- **YouTube Embeds:** Should work when hosted (may not work locally)
- **PDF Downloads:** Direct links to PDF files
- **GIF Optimization:** All GIFs are sized appropriately for web
- **Accessibility:** Keyboard navigation and screen reader support included
- **Print Friendly:** CSS includes print styles

## 🎨 Design Philosophy

- **Usability First:** Simple navigation, clear links
- **90s Academic:** Library/university website aesthetic
- **Classical Architecture:** Capitol building imagery, columns, civic themes
- **Muted Palette:** Earth tones, sepia filters, academic colors
- **Pixelated GIFs:** Authentic 90s web graphics

## 📚 Legal Notes

All documents are:
- Declassified through FOIA requests
- Available in public archives  
- Shared for educational purposes
- Properly attributed to source agencies

---

## 🏛️ Ready to Deploy!

Just upload the files to your hosting service and you're live!

*Made with 90s academic energy and modern web standards*