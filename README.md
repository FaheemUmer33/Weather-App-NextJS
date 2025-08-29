# Next.js Weather App

A responsive weather application built with Next.js, TypeScript, and OpenWeatherMap API that displays current weather conditions for any city.

## Features

- 🌤️ Current weather conditions for any city worldwide
- 📱 Responsive design that works on desktop and mobile devices
- ⚡ Built with Next.js for optimal performance
- 🎨 Clean and modern UI with weather icons
- 🔍 Search functionality with error handling
- 📊 Detailed weather information including:
  - Temperature and "feels like" temperature
  - Humidity levels
  - Wind speed
  - Atmospheric pressure
  - Visibility

## Tech Stack

- **Framework**: Next.js 14+ with Pages Router
- **Language**: TypeScript
- **Styling**: CSS-in-JS (styled-jsx) and inline styles
- **Icons**: Lucide React
- **HTTP Client**: Axios
- **API**: OpenWeatherMap API

## Prerequisites

Before running this application, make sure you have:

- Node.js 16.0 or higher
- npm or yarn package manager
- A free OpenWeatherMap API key

## Installation

1. Clone the repository or create a new Next.js app:
   ```bash
   npx create-next-app@latest weather-app --typescript
   cd weather-app

   Install dependencies:
npm install axios lucide-react
npm install --save-dev @types/react @types/react-dom @types/node
Get your OpenWeatherMap API key:

Visit OpenWeatherMap

Sign up for a free account

Navigate to the API Keys section

Copy your API key

Set up environment variables:

Create a .env.local file in the root directory


Add your API key:
NEXT_PUBLIC_WEATHER_API_KEY=your_actual_api_key_here
Replace the default files with the provided components:

Copy the provided pages/index.tsx

Copy the provided pages/_app.tsx

Copy the provided pages/api/weather.ts

Copy the provided components/Weather.tsx

Create a styles/globals.css file with the provided CSS

Project Structure
weather-app/
├── components/
│   └── Weather.tsx          # Main weather component
├── pages/
│   ├── api/
│   │   └── weather.ts       # API route for weather data
│   ├── _app.tsx            # Custom App component
│   └── index.tsx           # Home page
├── styles/
│   └── globals.css         # Global styles
├── .env.local              # Environment variables
├── package.json
├── tsconfig.json
└── next.config.ts
Running the Application


Start the development server:
npm run dev


Open your browser and navigate to:
http://localhost:3000
Enter a city name in the search field and click "Get Weather" to see the current weather conditions.

Building for Production

Create a production build:
npm run build


Start the production server:
npm start
API Reference
This application uses the OpenWeatherMap Current Weather Data API:

Endpoint: https://api.openweathermap.org/data/2.5/weather

Parameters:

q: City name

appid: Your API key

units: metric (for Celsius)



Example API call:

https://api.openweathermap.org/data/2.5/weather?q=London&appid=YOUR_API_KEY&units=metric
Customization
Adding New Features
5-Day Forecast: Extend the API route to use the 5-day forecast endpoint

Geolocation: Add browser geolocation to get weather for the user's current location

Temperature Unit Toggle: Add a toggle between Celsius and Fahrenheit

Favorite Cities: Implement local storage to save favorite cities

Styling
The app uses inline styles for components. To modify the styling:

Edit the styles object in components/Weather.tsx

Modify the styled-jsx in pages/index.tsx

Update the global styles in styles/globals.css

Environment Variables
All environment variables should be stored in .env.local and prefixed with NEXT_PUBLIC_ to be exposed to the browser.

Error Handling
The application includes error handling for:

Missing city names

Invalid API responses

Network errors

City not found scenarios

Browser Support
This application supports all modern browsers including:

Chrome (latest)

Firefox (latest)

Safari (latest)

Edge (latest)

Contributing
Fork the repository

Create a feature branch: git checkout -b feature-name

Commit your changes: git commit -m 'Add some feature'

Push to the branch: git push origin feature-name

Submit a pull request

License
This project is open source and available under the MIT License.

Acknowledgments
Weather data provided by OpenWeatherMap

Icons by Lucide

Built with Next.js