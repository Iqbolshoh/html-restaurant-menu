# 🍝 Gusto Restaurant — Online Menu

A one-page online menu for **Gusto**, a restaurant in Samarkand. 🍽️ Guests can browse dishes by category, see today's offers, read about the restaurant and find its address, phone numbers and opening hours on a map. The interface is in **Uzbek** (new Latin alphabet), with a light and a dark theme. 🌙

Plain **HTML, Tailwind CSS (CDN) and JavaScript**. No build step and no backend. ⚡

<p align="left">
  <img src="https://img.shields.io/badge/HTML5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/Tailwind_CSS-%2306B6D4.svg?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/JavaScript-%23F7DF1C.svg?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Font_Awesome-%23528DD7.svg?style=for-the-badge&logo=fontawesome&logoColor=white" alt="Font Awesome">
  <img src="https://img.shields.io/badge/UI-Uzbek-blue.svg?style=for-the-badge" alt="Uzbek UI">
  <img src="https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge" alt="MIT License">
</p>

## 📚 Table of Contents

- [✨ Features](#-features)
- [📸 Screenshots](#-screenshots)
- [🧭 How to Use](#-how-to-use)
- [🚀 Getting Started](#-getting-started)
- [🍲 Editing the Menu](#-editing-the-menu)
- [🗂 Structure](#-structure)
- [🛠 Tech Stack](#-tech-stack)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [📬 Connect with Me](#-connect-with-me)

## ✨ Features

- 📋 **12 dishes in 4 categories:** national dishes, fast food, drinks and desserts, plus an "all" view.
- 🔎 **One-click category filter** that redraws the menu grid instantly.
- 🏷️ **Badges on the cards:** popular 🔥, new ✨ and a discount percentage worked out from the old price.
- ⭐ **Rating stars**, a short description and the price in so'm on every card.
- 🛍️ **Add to cart:** the bag counter in the navbar goes up and a toast shows the dish and its price.
- 🎁 **Today's offers** section: quality, fast delivery and a guarantee.
- 📍 **Contacts:** address with a landmark, two phone numbers, emails, opening hours and an embedded Google map.
- 🌗 **Light and dark theme**, remembered in `localStorage`; the switch also works from the keyboard.
- 🧭 **Sticky navbar** that highlights the section you are reading.
- 📱 **Responsive** from 390 px phones (slide-in menu) to wide desktops.

## 📸 Screenshots

### 🏠 Home

| Light theme | Dark theme |
| :---: | :---: |
| ![Hero, light theme](./screenshots/hero.webp) | ![Hero, dark theme](./screenshots/hero-dark.webp) |

### 📋 Menu

| All dishes | All dishes, dark theme |
| :---: | :---: |
| ![Full menu](./screenshots/menu-all.webp) | ![Full menu, dark theme](./screenshots/menu-dark.webp) |

| National dishes | Fast food |
| :---: | :---: |
| ![National dishes](./screenshots/menu-national.webp) | ![Fast food](./screenshots/menu-fastfood.webp) |

| Drinks | Desserts |
| :---: | :---: |
| ![Drinks](./screenshots/menu-drinks.webp) | ![Desserts](./screenshots/menu-desserts.webp) |

### 🛍️ Add to cart

![Cart counter and toast after adding a dish](./screenshots/add-to-cart-toast.webp)

### 🎁 Offers and about

| Today's offers | About the restaurant |
| :---: | :---: |
| ![Offers](./screenshots/specials.webp) | ![About](./screenshots/about.webp) |

### 📍 Contacts and footer

| Contacts with map | Contacts, dark theme |
| :---: | :---: |
| ![Contacts](./screenshots/contact.webp) | ![Contacts, dark theme](./screenshots/contact-dark.webp) |

![Footer](./screenshots/footer.webp)

### 💻 Tablet (820 px)

| Home | Menu |
| :---: | :---: |
| <img src="./screenshots/tablet-hero.webp" alt="Tablet home" width="360"> | <img src="./screenshots/tablet-menu.webp" alt="Tablet menu" width="360"> |

### 📱 Mobile (390 px)

| Home | Slide-in menu | Dish cards | Add to cart |
| :---: | :---: | :---: | :---: |
| <img src="./screenshots/mobile-hero.webp" alt="Mobile home" width="200"> | <img src="./screenshots/mobile-menu-open.webp" alt="Mobile navigation" width="200"> | <img src="./screenshots/mobile-menu-cards.webp" alt="Mobile dish cards" width="200"> | <img src="./screenshots/mobile-add-to-cart.webp" alt="Mobile add to cart" width="200"> |

| Contacts | Home, dark | Desserts, dark |
| :---: | :---: | :---: |
| <img src="./screenshots/mobile-contact.webp" alt="Mobile contacts" width="200"> | <img src="./screenshots/mobile-hero-dark.webp" alt="Mobile home, dark theme" width="200"> | <img src="./screenshots/mobile-desserts-dark.webp" alt="Mobile desserts, dark theme" width="200"> |

## 🧭 How to Use

1. 🏠 Open the page and press **Menuni Köriş** to jump to the menu.
2. 🔎 Pick a category: **Barçasi**, **Milliy**, **Fast Food**, **Içimliklar** or **Şirinliklar**.
3. 🛍️ Press **Savatga qöşiş** on a dish: the bag counter goes up and a toast confirms it.
4. 🌗 Click the sun/moon switch (or focus it and press Enter) to change the theme.
5. 📍 Scroll to **Aloqa** for the address, phones, opening hours and the map.

> ℹ️ The cart is a demo counter: it is not saved and there is no checkout.

## 🚀 Getting Started

### 1️⃣ Clone the repository

```bash
git clone https://github.com/Iqbolshoh/html-restaurant-menu.git
cd html-restaurant-menu
```

### 2️⃣ Run it

Open `index.html` in a browser, or serve the folder with any static web server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

An internet connection is needed for Tailwind CSS, Font Awesome, Google Fonts, the Unsplash photos and the map. It runs as is on GitHub Pages or any static host.

## 🍲 Editing the Menu

The dishes live in the `menuItems` array in [`assets/script.js`](assets/script.js). Each item looks like this:

```js
{
  id: 1,
  name: "Oş",
  description: "An'anaviy özbek oşi, qöy göşti va za'faron bilan",
  price: 65000,
  oldPrice: 75000,     // optional: shows the old price and a discount badge
  image: "https://…",
  category: "national", // national | fastfood | drinks | desserts
  rating: 4.9,
  popular: true,
  isNew: false,
}
```

To add a category, add a button with `handleCategoryFilter('<key>', this)` in `index.html` and use the same key in the items.

## 🗂 Structure

```
html-restaurant-menu/
├── index.html        # the whole page: navbar, hero, menu, offers, about, contacts, footer
├── assets/
│   ├── style.css     # theme variables (light/dark), cards, badges, toast, mobile menu
│   └── script.js     # theme switch, mobile menu, menu data, filter, cart counter
├── screenshots/      # images used in this README
├── LICENSE
└── README.md
```

## 🛠 Tech Stack

- 🧱 **HTML5**, one page
- 🎨 **Tailwind CSS** (Play CDN) + a small custom stylesheet with CSS variables
- ⚙️ **Vanilla JavaScript**
- 🔣 **Font Awesome 6** icons
- 🔤 **Google Fonts:** Playfair Display, Inter, Dancing Script
- 🗺️ **Google Maps** embed, **Unsplash** photos

## 🤝 Contributing

Contributions are welcome! 💡 A few ideas:

- 🧾 a real cart panel with quantities and a total;
- 📅 a table booking form;
- 🌍 Russian and English versions of the page.

1. Fork the repository.
2. Create a branch: `git checkout -b feature/my-idea`.
3. Commit, push and open a pull request.

## 📄 License

[MIT](LICENSE) © 2026 Iqbolshoh Ilhomjonov. Photos are from [Unsplash](https://unsplash.com).

## 📬 Connect with Me

💬 I love meeting new people and discussing tech, business, and creative ideas. Let's connect! You can reach me on these platforms:

<div align="center">

[![Website](https://img.shields.io/badge/Website-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://iqbolshoh.uz)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:iilhomjonov777@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/iqbolshoh)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/iqbolshoh)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/+998997799333)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/998997799333)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/iqbolshoh.dev)
[![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/iqbolshoh_dev)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@iqbolshoh_dev)

</div>
