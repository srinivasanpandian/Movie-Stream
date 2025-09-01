# MovieStream - Netflix-Inspired Movie Streaming App

A modern, responsive movie streaming web application built with React.js, featuring a Netflix-inspired dark theme and rich typography. The app integrates with the TMDB API to provide access to a vast collection of movies and TV shows.

## ✨ Features

- **Netflix-Inspired UI**: Dark theme with rich typography and smooth animations
- **Responsive Design**: Fully responsive across all devices (desktop, tablet, mobile)
- **Movie Discovery**: Browse trending, popular, top-rated, and upcoming movies
- **Search Functionality**: Advanced search with filtering and sorting options
- **Movie Details**: Comprehensive movie information with similar movie recommendations
- **Smooth Navigation**: React Router for seamless page transitions
- **Modern Animations**: Hover effects, transitions, and loading states

## 🎨 Design Features

- **Dark Theme**: Elegant dark color scheme (#0a0a0a, #1a1a1a)
- **Rich Typography**: Google Fonts (Inter + Playfair Display)
- **Netflix Red Accent**: #e50914 brand color
- **Glassmorphism**: Subtle backdrop blur effects
- **Responsive Grid**: Adaptive layouts for all screen sizes
- **Smooth Transitions**: CSS animations and hover effects

## 🚀 Getting Started

### Prerequisites

- Node.js (version 14 or higher)
- npm or yarn package manager
- TMDB API key

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd movie-streaming-app
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Get TMDB API Key**
   - Visit [TMDB](https://www.themoviedb.org/)
   - Create an account and request an API key
   - Copy your API key

4. **Configure API Key**
   - Open the following files and replace `YOUR_TMDB_API_KEY` with your actual API key:
     - `src/components/Home.js`
     - `src/components/MovieDetail.js`
     - `src/components/SearchResults.js`

5. **Start the development server**
   ```bash
   npm start
   ```

6. **Open your browser**
   - Navigate to `http://localhost:3000`
   - Enjoy your Netflix-inspired movie streaming app!

## 📱 Responsive Breakpoints

- **Desktop**: 1024px and above
- **Tablet**: 768px - 1023px
- **Mobile**: 480px - 767px
- **Small Mobile**: Below 480px

## 🎯 Key Components

### Home Component
- Hero section with featured movie
- Multiple movie rows (Trending, Popular, Top Rated, Upcoming)
- Responsive movie poster grid

### MovieRow Component
- Horizontal scrolling movie lists
- Hover effects with movie information
- Loading and error states

### MovieDetail Component
- Comprehensive movie information
- Similar movies recommendations
- Responsive layout with poster and details

### SearchResults Component
- Advanced search functionality
- Sorting options (Relevance, Popularity, Rating, Release Date)
- Pagination for large result sets

### Navbar Component
- Fixed navigation with scroll effects
- Search functionality
- Responsive menu

## 🛠️ Technologies Used

- **Frontend**: React.js 18
- **Routing**: React Router DOM
- **HTTP Client**: Axios
- **Styling**: CSS3 with custom properties
- **Fonts**: Google Fonts (Inter, Playfair Display)
- **API**: TMDB (The Movie Database)

## 📁 Project Structure

```
movie-streaming-app/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── Home.js
│   │   ├── Home.css
│   │   ├── MovieRow.js
│   │   ├── MovieRow.css
│   │   ├── MovieDetail.js
│   │   ├── MovieDetail.css
│   │   ├── SearchResults.js
│   │   ├── SearchResults.css
│   │   ├── Navbar.js
│   │   └── Navbar.css
│   ├── App.js
│   ├── App.css
│   ├── index.js
│   └── index.css
├── package.json
└── README.md
```

## 🎨 Customization

### Colors
The app uses CSS custom properties for easy color customization:

```css
:root {
  --primary-color: #e50914;
  --background-dark: #0a0a0a;
  --background-light: #1a1a1a;
  --text-primary: #ffffff;
  --text-secondary: rgba(255, 255, 255, 0.8);
}
```

### Typography
- **Primary Font**: Inter (for body text and UI elements)
- **Display Font**: Playfair Display (for headings and titles)

## 📱 Mobile-First Design

The app is built with a mobile-first approach, ensuring optimal performance and user experience across all devices:

- Touch-friendly interactions
- Optimized layouts for small screens
- Responsive images and grids
- Adaptive navigation

## 🚀 Performance Features

- **Lazy Loading**: Images load as needed
- **Optimized Images**: TMDB provides multiple image sizes
- **Smooth Scrolling**: CSS-based smooth scroll behavior
- **Efficient Rendering**: React optimization techniques

## 🔧 Available Scripts

- `npm start` - Start development server
- `npm build` - Build for production
- `npm test` - Run tests
- `npm eject` - Eject from Create React App

## 🌟 Future Enhancements

- User authentication and profiles
- Watchlist functionality
- Movie trailers integration
- Advanced filtering options
- Dark/light theme toggle
- Offline support with PWA features

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📞 Support

If you encounter any issues or have questions, please open an issue on the repository.

---

**Built with ❤️ using React.js and TMDB API**
