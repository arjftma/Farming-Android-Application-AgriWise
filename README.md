# Agriwise Android Application

Agriwise is a platform designed to assist farmers in the agricultural process, from planting to harvest. It leverages modern technology to provide valuable insights and recommendations to optimize crop yield and enhance farming efficiency.

## Setup & Installation

To run this project on a local machine or a physical device (like a Pixel 6a), you must configure your own API keys as they are excluded from version control for security.

1. **Clone the Repository**: Download the project files to your local machine.
2. **Configure API Keys**: Create a file named `local.properties` in the root directory and add your keys:
   ```properties
   MAPS_API_KEY=AIzaSyDmXC1dzjNAHYSsFNZxT7qmn-eLVrIbaKo
   WEATHER_API_KEY=c7a20ac4125d0dd8c322b907189ba812
3. **Build Settings**:
    - The project has been updated to Target SDK 33 (Android 13) for modern device compatibility.
    - Click "Sync Now" in Android Studio to allow Gradle to inject the keys into the Manifest.
4. **Backend Connectivity**:
    - The original ngrok backend server is currently offline.
    - **Login Bypass**: The Login screen has been bypassed; clicking the "Login" button will navigate directly to the Home Dashboard for evaluation.
    - **Weather URL**: The app is configured to use the OpenWeatherMap API: https://api.openweathermap.org/data/2.5/.

## Features

- **Soil Analysis**: Determine soil quality and availability for farming based on comprehensive analysis.
- **Crop Recommendation**: Get personalized crop recommendations based on soil type, temperature, humidity, and season.
- **Disease Detection**: Detect plant diseases through image recognition for timely intervention.
- **Community Platform**: Join a vibrant community of farmers to share experiences and seek advice.
- **Consulting Services**: Connect with agricultural experts for paid consulting and personalized guidance.

## Technologies Used

- **Kotlin**: The primary programming language used for developing the Agriwise Android application.
- **Android SDK**: The Android Software Development Kit provides a set of tools and libraries to develop Android applications.
- **Retrofit**: Used for efficient networking and API communication with the backend server.
- **Google Maps API**: Integrated for location-based features and mapping functionality.
- **Weather API**: Weather API to retrieve weather data, such as temperature and humidity

## Development Process

- **Language**: app developed using the Kotlin. Kotlin is a modern, concise, and expressive language that is fully compatible with Java, making it a popular choice for Android development.
- **IDE**: Android Studio is the preferred IDE for developing Android applications. It provides a comprehensive set of tools, including code editors, debuggers, emulators, and more.
- **Network Communication**: Retrofit, a widely-used networking library, simplifies the process of making API calls, handling responses, and processing data in a type-safe manner.
- **Weather Data**: The Agriwise app integrates with a Weather API to provide accurate weather information for auto-filling and precise recommendations based on the user's location.
- **Camera Integration**: The app integrates the device's camera functionality to allow users to capture and upload photos. This feature is particularly useful for disease detection, as users can take pictures of       affected plants and send them to the backend for analysis.
- **User Interface**: The app incorporates intuitive and user-friendly interfaces using Android's built-in UI components and layouts. It focuses on providing a seamless experience for farmers to access features such     as soil analysis, crop recommendations, and community engagement.

## Screenshots

Here are some screenshots from the Agriwise app:


## 📱 App Screenshots

| Onboarding | Login/Register | Home |
|---|---|---|
| <img src="screenshots/onboardingscreen.png.jpeg" width="250"> | <img src="screenshots/loginregistor.png.jpeg" width="250"> | <img src="screenshots/home.png.jpeg" width="250"> |

| Crop Recommendation | Soil Classification | Fertilizer |
|---|---|---|
| <img src="screenshots/croprecommend.png.jpeg" width="250"> | <img src="screenshots/soilclassification.png.jpeg" width="250"> | <img src="screenshots/soilfertilizer.png.jpeg" width="250"> |