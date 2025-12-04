# TravelGuide - Personalized Travel Tour Platform

  

> **Note to Recruiters:** This is a proprietary project currently in commercial development. As such, the source code is private. This repository serves to demonstrate the **system architecture**, **feature set**, and **technical implementation** details.

-----

## 📱 Project Demo

*User journey from city and tour selection to navigation.*

https://github.com/user-attachments/assets/1b01ec58-490d-45b7-bd29-cf6050a06993

-----

## 📖 Overview

**TravelGuide** is a mobile-first app designed to help users discover new cities through structured walking tours with detailed historical context for every location. Once a tour is chosen, the app provides navigation with automatic location information update. This project demonstrates a full-stack mobile application, combining a React Native frontend with a scalable serverless backend on AWS.

-----

## 🛠 Tech Stack

### Frontend (Mobile)
*   **Framework:** React Native with [Expo](https://expo.dev/) (SDK 54)
*   **Language:** TypeScript
*   **Maps:** @rnmapbox/maps (Mapbox SDK) - navigation API with consistent cross-platform visuals
*   **State Management:** @tanstack/react-query (Server State) - fetching and caching data from AWS, React Context (Local State) - storing current tour progress
*   **UI/Animations:** React Native Reanimated, Gesture Handler, Expo Linear Gradient, Expo Blur
*   **Navigation:** Expo Router

### Backend (Serverless)
*   **Infrastructure:** AWS Serverless Application Model (SAM)
*   **API:** Amazon API Gateway (REST API)
*   **Compute:** AWS Lambda (Python 3.11)
*   **Database:** Amazon DynamoDB (Single-table design patterns)
*   **Benefits:** Great for early prototyping and eventual scalability

## 🏗️ Architecture

The application follows a serverless architecture pattern for high scalability and low maintenance.

<img src="./TravelGuide_graph.png" alt="TravelGuide Architecture" width="800">

**Key Features:**
*   **City Discovery:** Browse available cities and their tour offerings.
*   **Interactive Tours:** Guided walking tours with ordered locations.
*   **Rich Content:** Detailed historical descriptions and images for each stop.
*   **Navigation:** Real-time map navigation using Mapbox, with route tracking and location geofencing for progressing the tour.
*   **Offline-First Design:** Efficient data caching using React Query for seamless experiences.
*   **Premium UI/UX:** Smooth animations (Reanimated), gesture controls, and a modern design system.

-----

## 📬 Contact

If you have questions about the architecture or implementation of this project, I would love to discuss them in an interview.

  * **Name:** [Andrej Tibensky]
  * **LinkedIn:** [www.linkedin.com/in/andrej-tibensky]
  * **E-mail:** [andrej.tibensky77@gmail.com]

-----








