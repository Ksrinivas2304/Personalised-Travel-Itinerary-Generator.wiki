---

>  # **Project Documentation: Personalised Travel Itinerary Generator**

## **Introduction**

The **Personalised Travel Itinerary Generator** is a React-based web application designed to generate custom travel itineraries based on user inputs. The application uses several technologies to provide a seamless user experience, including Google OAuth for authentication, Google Gemini API for generating travel plans, and Firebase for data storage. The project is deployed on Vercel and can be accessed [here](https://srinivas-travel-itinerary-generator.vercel.app/).

## **Architecture Overview**

The application is built using the following key components:

1. **Frontend**: Developed with React, utilizing Tailwind CSS for styling and Vercel for deployment. The frontend includes:
   - **Header Component**: Manages user authentication and profile display.
   - **Hero Component**: Provides an introductory section and call-to-action for users to get started.
   - **Itinerary Generator**: Interacts with the backend to fetch and display personalized travel itineraries.

2. **Backend**: Utilizes Google Gemini API for generating travel plans and Firebase for data management.
   - **Google Gemini API**: Handles the generation of travel itineraries based on user inputs.
   - **Firebase**: Manages user data and authentication.

3. **Authentication**: Google OAuth is used for user authentication, ensuring secure access to personalized features.

4. **Deployment**: The project is deployed on Vercel, ensuring scalability and performance.

## **Key Decisions**

- **React**: Chosen for its efficient rendering and component-based architecture, making it suitable for building interactive UIs.
- **Google Gemini API**: Selected for its advanced capabilities in generating personalized travel itineraries.
- **Firebase**: Used for its robust authentication and real-time database features, facilitating secure data management and user authentication.
- **Vercel**: Deployed on Vercel for its ease of use and seamless integration with GitHub for continuous deployment.

## **Implementation Details**

### **User Interaction**

1. **Landing Page**: Users are greeted with a Hero component that introduces the application and prompts them to get started.
2. **Authentication**: Users can sign in using their Google account via the Header component. This allows the application to access user information and provide a personalized experience.
3. **Itinerary Generation**: After signing in, users can generate travel itineraries by providing their travel preferences. The application communicates with the Google Gemini API to fetch and display relevant travel plans.

### **Code Functionality**

- **Header Component**: Manages user login and logout using Google OAuth. It displays the user's profile picture and provides options for signing in and out.
- **Hero Component**: Displays a welcoming message and a button to start generating itineraries.
- **Google Gemini API Integration**: Sends requests to the API to generate travel itineraries based on user preferences.
- **Firebase Integration**: Stores user data and handles authentication.

### **Inputs**

- **Travel Preferences**: Users provide information such as location, budget, and travel duration to generate a personalized itinerary.
- **User Authentication**: Google account credentials are used to authenticate users.

## **Challenges and Resolutions**

- **API Integration**: Initially faced issues with API integration. Resolved by referring to API documentation and adjusting the request parameters.
- **Authentication Issues**: Encountered problems with user authentication. Addressed by implementing proper error handling and ensuring correct API keys were used.

## **Suggestions for Improvement**

- **Enhanced UI/UX**: Improve user interface and experience with more interactive elements and better visual design.
- **Additional Features**: Include features such as saving and sharing itineraries, and adding more customization options for travel plans.
- **Performance Optimization**: Optimize application performance by reducing load times and improving responsiveness.

## **GitHub and Project Links**

- **GitHub Repository**: [Personalised Travel Itinerary Generator](https://github.com/Ksrinivas2304/Personalised-Travel-Itinerary-Generator)
- **Project URL**: [Travel Itinerary Generator](https://srinivas-travel-itinerary-generator.vercel.app/)
- **Portfolio**: [Linktree](https://linktr.ee/Ksrinivas2304)

The project is successfully deployed on Vercel, offering users a scalable and responsive web application for generating personalized travel itineraries.

---
![Screenshot 2024-08-27 202015](https://github.com/user-attachments/assets/a3a4fb1d-a322-41e8-9ac5-6d7874a9850b)


