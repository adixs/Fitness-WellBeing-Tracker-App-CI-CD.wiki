Welcome to the Fitness-WellBeing-Tracker-App-CI-CD wiki!
Adithya Abeysekara
ITBNM-2211-0101

Full document - 
[Fitness WellBeing Tracker App Documentation.pdf](https://github.com/user-attachments/files/19824321/Fitness.WellBeing.Tracker.App.Documentation.pdf)

Firebase Host
https://fitness-app-586a8.web.app/ 

Demo Link
https://youtu.be/CLFqpkoQ7PU?si=l6TLRShS8EZk70YL 



This is a fitness tracking Micro SaaS app built using React Native (Expo) and Firebase. It helps users log workouts, track their fitness progress, and view stats like calories burned and total workout time. The app is deployed using Firebase Hosting, and updates are automated using GitHub Actions.

**Firebase Setup**
* Enable Authentication (Email/Password or Google)
* Enable Firestore and Hosting
* Add your Firebase config to firebaseConfig.js

Architecture Overview
I followed the C4 Model to design this app's architecture:

**Context**
This app is built for
* University students
* Remote workers
* Personal trainers

They can log in using email or Google, track workouts, monitor stats, and upload progress photos. The app is accessible via mobile or web and hosted on Firebase Hosting.

![image](https://github.com/user-attachments/assets/8fa46d0d-463f-4134-9770-4d705a83d705)

Components
* Authentication – User login, signup, and session management
* Workout Tracker – Displays exercise list and tracks progress
* Image Uploader – Lets users upload progress photos
* Stats Tracker – Monitors time spent, workouts completed, calories burned
* Context API – Manages global app state
* Firestore – Stores structured data for each user and session

**CI/CD Pipeline**
I set up CI/CD using GitHub Actions and Firebase CLI

Workflow File
.github/workflows/deploy.yml

What It Does
Installs dependencies (npm ci)
Builds app for web (expo export --platform web)
Deploys output (dist/) to Firebase Hosting

Firebase hosting Link: https://fitness-app-586a8.web.app/

**Deployment & Hosting**
To simulate multiple environments I used Firebase Hosting Preview Channels:
* Dev: Local testing via expo start
* Staging: firebase hosting:channel:deploy staging
* Production: Automatically deployed via GitHub Actions on push to main

Blue-Green Strategy
I tested each version in staging before going live, which helped avoid bugs in production

CDN & Caching
I added cache control headers in firebase.json to speed up delivery using Google CDN

