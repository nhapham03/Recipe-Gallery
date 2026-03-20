# Recipe Gallery

A simple React application that displays a curated collection of recipes using static data and list rendering. Built with Vite.
<img width="1356" height="964" alt="image" src="https://github.com/user-attachments/assets/4a488f8d-30a1-4404-989e-a0440087c60a" />


## Project Overview

This project demonstrates core React concepts:

- **Component-based architecture** — the UI is split into a `RecipeGallery` parent and a `RecipeCard` child component
- **List rendering with `.map()`** — the recipes array is mapped into recipe cards dynamically
- **Props** — recipe data is passed from the parent gallery down to each individual card
- **The `key` prop** — each card uses the recipe's unique `id` as a key so React can track items efficiently

## Features

- Displays 6 recipes: Pad Thai, Salmon Roll, Curry Rice, Pho, and Korean Fried Chicken
- Each card shows the recipe image, title, and ingredient tags
- Warm brown aesthetic theme using Playfair Display and Lato fonts
- Subtle hover animations on cards and images
- Fully responsive flex layout
- Inline test cases that run in the browser console on load

## Project Structure

```
recipe-gallery/
├── public/
├── src/
│   ├── assets/              # Local recipe images
│   ├── App.jsx              # Root component
│   ├── RecipeGallery.jsx    # Gallery + RecipeCard + data
│   └── main.jsx             # Vite entry point
├── index.html
├── package.json
└── README.md
```

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/nhapham03/Recipe-Gallery.git
   ```

2. Navigate into the project folder:

   ```bash
   cd recipe-gallery
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open your browser and visit `http://localhost:5173`

## Built With

- [React](https://react.dev/)
- [Vite](https://vitejs.dev/)
- [Playfair Display & Lato](https://fonts.google.com/) — via Google Fonts

## License

This project was created for educational purposes.

## YouTube Demo:

[\[ https://youtu.be/JQdCfPOCJmE \]](https://youtu.be/JQdCfPOCJmE)
