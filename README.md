# Next.js + Tailwind CSS Portfolio — Setup Documentation

This guide explains how to create a **Portfolio Website** using **Next.js + Tailwind CSS**.

---

# 1. Create Next.js App

Run the following command:

```bash
npx create-next-app@latest my-portfolio
```

It will ask some questions:

```
TypeScript? → No (or Yes your choice)
ESLint? → Yes
Tailwind CSS? → Yes  (Important)
src/ directory? → Yes
App Router? → Yes
Import alias? → No
```

Move into project folder:

```bash
cd my-portfolio
```

---

# 2. Install Dependencies

If Tailwind selected during setup, dependencies are already installed.

Otherwise install manually:

```bash
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

---

# 3. Tailwind Configuration

Open:

```
tailwind.config.js
```

Update:

```js
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: [
    "./app/**/*.{js,ts,jsx,tsx}",
    "./pages/**/*.{js,ts,jsx,tsx}",
    "./components/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

---

# 4. Add Tailwind to global.css

Open file:

```
app/globals.css
```

Add:

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

---

# 5. Project Structure (Portfolio)

```
my-portfolio
│
├── app
│   ├── page.js
│   ├── layout.js
│   └── globals.css
│
├── components
│   ├── Navbar.jsx
│   ├── Hero.jsx
│   ├── About.jsx
│   ├── Projects.jsx
│   ├── Contact.jsx
│   └── Footer.jsx
```

---

# 6. Example Home Page

Create:

```
app/page.js
```

```jsx
export default function Home() {
  return (
    <main className="min-h-screen bg-gray-100">
      <h1 className="text-4xl font-bold text-center p-10">
        My Portfolio
      </h1>
    </main>
  );
}
```

---

# 7. Create Navbar Component

```
components/Navbar.jsx
```

```jsx
export default function Navbar() {
  return (
    <nav className="flex justify-between p-5 bg-white shadow">
      <h1 className="text-xl font-bold">Portfolio</h1>

      <ul className="flex gap-6">
        <li>Home</li>
        <li>About</li>
        <li>Projects</li>
        <li>Contact</li>
      </ul>
    </nav>
  );
}
```

---

# 8. Import Navbar

Update:

```
app/page.js
```

```jsx
import Navbar from "@/components/Navbar";

export default function Home() {
  return (
    <main>
      <Navbar />
      <h1 className="text-4xl text-center mt-10">
        My Portfolio
      </h1>
    </main>
  );
}
```

---

# 9. Run Project

Install packages:

```bash
npm install
```

Run development server:

```bash
npm run dev
```

Output:

```
Local: http://localhost:3000
```

Open in browser:

```
http://localhost:3000
```

---

# 10. Build Project

Build:

```bash
npm run build
```

Start production:

```bash
npm start
```

---

# 11. package.json Scripts

```json
"scripts": {
  "dev": "next dev",
  "build": "next build",
  "start": "next start",
  "lint": "next lint"
}
```

---

# 12. Portfolio Sections

You can create:

* Hero Section
* About Me
* Skills
* Projects
* Experience
* Contact
* Footer

---

# 13. Hero Section Example

```
components/Hero.jsx
```

```jsx
export default function Hero() {
  return (
    <section className="text-center py-20 bg-gray-100">
      <h1 className="text-5xl font-bold mb-4">
        Hi, I'm Surya
      </h1>

      <p className="text-lg text-gray-600">
        MERN Stack Developer
      </p>

      <button className="mt-6 px-6 py-2 bg-blue-500 text-white rounded">
        View Projects
      </button>
    </section>
  );
}
```

---

# 14. Import Hero

```
app/page.js
```

```jsx
import Navbar from "@/components/Navbar";
import Hero from "@/components/Hero";

export default function Home() {
  return (
    <main>
      <Navbar />
      <Hero />
    </main>
  );
}
```

---

# Done ✅

Your Next.js + Tailwind Portfolio is ready.
