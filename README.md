# 🌹 SFAAF Multi Brand — Website

**Premium Pakistani Eastern Clothing Brand**  
Stitched & Unstitched Suits | Eid Collection | Winter Collection | Men | Kids

---

## 🚀 Live on GitHub Pages

**Your website URL:** `https://YOUR-GITHUB-USERNAME.github.io/sfaaf-multibrand/`

---

## 📁 File Structure

```
sfaaf/
├── index.html          ← Homepage
├── shop.html           ← Shop page (all collections + filters)
├── about.html          ← About Us page
├── contact.html        ← Contact page
├── README.md           ← This guide
├── css/
│   └── style.css       ← All styling (edit colors, fonts here)
└── js/
    ├── products.js     ← ⭐ EDIT PRODUCTS HERE
    └── main.js         ← Cart, filters, modal logic
```

---

## ✏️ How to Edit Products (Most Important!)

Open `js/products.js` and find the `PRODUCTS` array. Each product looks like:

```javascript
{
  id: 1,                        // ← Unique number (never repeat!)
  name: "Zari Embroidered Suit",// ← Product name
  price: 4500,                  // ← Price in PKR (numbers only)
  originalPrice: null,          // ← Old price for sale (or null)
  image: "images/product1.jpg", // ← Image path or URL
  category: "women",            // ← women / men / kids
  tags: ["new", "women", "unstitched"], // ← Any combo of tags below
  stitched: "Unstitched",       // ← "Stitched" or "Unstitched"
  description: "Beautiful suit...", // ← Product description
  sizes: ["S", "M", "L", "XL"], // ← Available sizes
  colors: ["Pink", "Blue"]      // ← Available colors
}
```

### Available Tags:
| Tag | Used For |
|-----|----------|
| `new` | New Arrivals section |
| `sale` | Sale section + % badge |
| `eid` | Eid Collection |
| `winter` | Winter Collection |
| `women` | Women's filter |
| `men` | Men's filter |
| `kids` | Kids' filter |
| `stitched` | Stitched filter |
| `unstitched` | Unstitched filter |

A product can have **multiple tags**: `["eid", "women", "new"]`

---

## 🖼️ How to Add Product Images

### Option A: Use Real Photos (Recommended)
1. Create an `images/` folder inside your project
2. Upload your product photo as `product1.jpg`, `product2.jpg`, etc.
3. In `products.js`, set: `image: "images/product1.jpg"`

### Option B: Use a Cloud Image URL
1. Upload your photo to Google Drive, Imgur, or Cloudinary
2. Copy the direct image link
3. Set: `image: "https://your-image-link.com/photo.jpg"`

---

## 🏪 How to Edit Store Info

At the top of `js/products.js`, find `STORE_INFO`:

```javascript
const STORE_INFO = {
  name: "SFAAF Multi Brand",
  tagline: "Elegance Rooted in Tradition",
  phone: "+92 300 0000000",      // ← Your real phone
  email: "sfaafbrand@gmail.com", // ← Your real email
  address: "Main Market, Lahore", // ← Your address
  whatsapp: "+92 300 0000000"    // ← WhatsApp number (for orders)
};
```

---

## 🎨 How to Change Colors

Open `css/style.css` and edit the `:root` variables at the top:

```css
:root {
  --burgundy: #6B1E2E;    /* ← Main dark red color */
  --gold: #B8892A;        /* ← Gold accent color */
  --ivory: #FAF6EF;       /* ← Background cream color */
}
```

---

## 🌐 Publishing to GitHub Pages (Step by Step)

### First Time Setup:
1. Create a free account at [github.com](https://github.com)
2. Click **"New Repository"**
3. Name it: `sfaaf-multibrand`
4. Make it **Public**
5. Click **"Create Repository"**

### Upload Your Files:
1. On your new repo page, click **"Upload files"**
2. Drag ALL files (index.html, shop.html, about.html, contact.html, css/, js/)
3. Click **"Commit changes"**

### Enable GitHub Pages:
1. Go to your repo → **Settings**
2. Click **"Pages"** in the left sidebar
3. Under "Source" select **"Deploy from a branch"**
4. Choose **main** branch → **/ (root)** folder
5. Click **Save**

Your site will be live in 2–3 minutes at:  
`https://YOUR-USERNAME.github.io/sfaaf-multibrand/`

### Updating Your Site Later:
1. Edit files on your computer
2. Go to the file in GitHub → click the ✏️ pencil icon
3. Paste updated content → click **"Commit changes"**
4. Wait 1–2 minutes for changes to go live!

---

## 📱 Features Included

- ✅ **Homepage** with hero, collections grid, new arrivals, Eid collection, testimonials
- ✅ **Shop page** with live filters (New, Eid, Winter, Sale, Women, Men, Kids, Stitched/Unstitched)
- ✅ **Sort by price** (low to high / high to low)
- ✅ **Product quick-view modal** with size & color selection
- ✅ **Shopping cart drawer** (saves in browser)
- ✅ **WhatsApp checkout** — sends full order to your WhatsApp
- ✅ **About Us page** with story, values, stats
- ✅ **Contact page** with WhatsApp message form
- ✅ **Mobile responsive** — works on all phones & tablets
- ✅ **Sale badges** with automatic % calculation
- ✅ **Fully editable** — change any product, price, image, color in minutes

---

## 📞 WhatsApp Order Flow

When a customer clicks **"Order via WhatsApp"**, they are automatically sent to WhatsApp with a pre-filled message containing:
- Product names, sizes, colors, quantities
- Total price
- Their request for confirmation

You receive the order and confirm availability + delivery details!

---

*Website designed for SFAAF Multi Brand | Made with ♥ in Pakistan*
