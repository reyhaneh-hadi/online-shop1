# 🛍️ RTL Fashion Store – Responsive E-Commerce Template

A fully responsive **RTL (Right-to-Left)** e-commerce front-end template designed for modern fashion and clothing stores.  
Built with **HTML, CSS, Bootstrap 5, JavaScript, jQuery (only for Owl Carousel)** and includes clean UI sections and modern components.

---

## ✨ Features

- 📱 Fully responsive layout  
- 🌐 RTL support (Persian / Arabic)  
- 🎞️ Hero slider with text overlays  
- 🛒 Product grid with hover effects  
- 🎨 Animated category banners  
- ⏳ Countdown event section  
- 🎠 Special products carousel (Owl Carousel)   
- 🧩 Reusable components  
- 🔤 Includes Persian font **Vazirmatn**

---

## 🧰 Technologies Used

- 🧱 HTML5  
- 🎨 CSS3  
- 🟦 Bootstrap 5  
- ⚡ JavaScript  
- 🧩 jQuery  
- 🎠 Owl Carousel  
- ⭐ Font Awesome  

---

## 📦 Installation & Usage

Clone the repository:

```bash
git clone https://github.com/reyhaneh-hadi/rtl-fashion-store-template.git
```


> 🚀 No build tools required — static front-end template.

---

## 🗂️ Main Components

### 🔝 Navbar  
Responsive navigation bar with icons and offcanvas menu.

### 🎞️ Hero Slider  
Large homepage slider with promotional text.

### 🛍️ Product Section  
Grid layout featuring:  
- Prices  
- Discounts  
- Wishlist icon  
- Hover interaction  

### 🗃️ Category Banners  
Interactive banners for:  
- Women  
- Men  
- Kids  
- Accessories  

### ⏳ Countdown Event  
Special promotional box with a JavaScript timer.

### 🎠 Specials Carousel  
Horizontal sliding product showcase using **Owl Carousel**.

### 📸 Instagram Section  
12-image responsive gallery styled like Instagram.

### 🧭 Footer  
Includes:  
- Contact details  
- Link columns  
- Email subscription  
- Currency & language dropdowns  

---

## 🧩 Included Scripts

### ⏱️ Countdown Timer  
File path:

```
Js/timer.js
```

Initialize:

```javascript
countdown("06/24/2026 06:14:07 AM");
```

---

### 🎠 Owl Carousel Initialization

```javascript
$(".owl-carousel").owlCarousel({
    rtl: true,
    loop: true,
    margin: 20,
    dots: false,
    responsive: {
        0: { items: 1, nav: false },
        700: { items: 2, nav: true },
        1000: { items: 4, nav: true }
    }
});
```

---
