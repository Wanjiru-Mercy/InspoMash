# InspoMash 🎨✨
A playful, public web app that generates unique mood boards from a mix of images, colors, and fonts — all mashed together with creative coding animations.  
Built for fun, practice, and showcasing frontend creativity.

---

## 🚀 Features
- **Image Search** – Fetch inspiration images from the [Unsplash API](https://unsplash.com/developers)
- **Color Palette Generator** – Pull fresh palettes from [Coolors API](https://coolors.co/api) or generate your own
- **Font Suggestions** – Get typography matches from the [Google Fonts API](https://developers.google.com/fonts/docs/developer_api)
- **Mash It!** – Combine results into a visually dynamic mood board
- **Creative Animations** – Smooth transitions and playful interactions using [GSAP](https://greensock.com/)

---

## 🛠 Tech Stack
- **React** – Component-based UI
- **GSAP** – Animation magic ✨
- **Tailwind CSS** – Rapid styling
- **Unsplash / Coolors / Google Fonts APIs** – Data sources
- **Vercel** – Deployment

---

## 📦 Installation
```bash
# 1️⃣ Clone this repo
git clone https://github.com/your-username/inspomash.git
cd inspomash

# 2️⃣ Install dependencies
npm install

# 3️⃣ Create an .env file in the root and add your API keys
echo "REACT_APP_UNSPLASH_KEY=your_unsplash_api_key" >> .env
echo "REACT_APP_COOLORS_KEY=your_coolors_api_key" >> .env
echo "REACT_APP_GOOGLE_FONTS_KEY=your_google_fonts_api_key" >> .env

# 4️⃣ Run the development server
npm start

   
