# Frontend Application Wiki

## Introduction
The frontend application is a user interface component of our application: EventHub.

## Technologies Used
The frontend application is developed using the following technologies:

- HTML: Markup language for structuring the application's web pages.
- CSS: Styling language used for designing and formatting the application's user interface.
- JavaScript: Programming language used to add interactivity and dynamic behavior to the application.
- React: JavaScript library for building user interfaces.
- Axios: JavaScript library for making HTTP requests to the backend API.

## Project Structure
The frontend application follows a modular project structure for better organization and maintainability. The main folders and files in the project structure are:

- **src**: Contains the application's source code.
  - **components**: Contains UI components used throughout the application. Every component folder contains a javascript file and a css file.
  - **App.js**: The main entry point of the application.
  - **index.js**: Initializes and renders the application.
- **public**: Contains static assets and the HTML file for the application.
- **procfile**: Contains the code necessary for the application to be deployed on heroku.

## Installation and Setup
To set up the frontend application locally, follow these steps:

1. Clone the repository from [GitHub link](https://github.com/EventHub-WebApp/frontend).
2. Ensure that Node.js and npm are installed on your system.
3. Open a terminal and navigate to the project's root directory.
4. Run the command `yarn` to install the project dependencies.
5. Once the installation is complete, run the command `yarn dev` to start the development server.
6. Open a web browser and visit `http://localhost:3000` to access the application.

## Features
The frontend application provides the following features:

1. User Authentication: Allows users to sign up, log in, and log out of the system.
3. Marketplace: Contains the events available in our website.
4. Data Visualization: Presents data in graphical form using charts and graphs.
5. Search Functionality: Enables users to search and filter data based on specific criteria.
6. Created Events: The frontend application provides a "Created Events" section where users can manage events they have created, including attendee check-in, event statistics, and activity-specific check-ins. This enables efficient event management and attendee tracking.
7. My Tickets: Contains the bought tickets for the logged-in user.

## How to Contribute
Contributions to the frontend application are welcome! If you want to contribute, please follow these guidelines:

1. Fork the repository and create a new branch for your feature or bug fix.
2. Write clear and concise commit messages.
3. Make your changes and ensure they are properly tested.
4. Submit a pull request, explaining the changes and the problem they solve.
5. Participate in the code review process and address any feedback received.
6. Once approved, your changes will be merged into the main codebase.

## Troubleshooting
If you encounter any issues while running the frontend application, here are a few common problems and their solutions:

- **Issue**: Application does not start or shows error messages.
  - **Solution**: Ensure that all dependencies are installed correctly by running `yarn` again and check for any error messages in the console.


## Deployment
The frontend was deployed on Heroku platform and then redeployed on a custom domain to allow setting cookies.
You can find the deployed app in this link: [https://www.evenhub.online](https://www.evenhub.online)

## Conclusion
The frontend application serves as the user-facing component of the software system, providing an intuitive and interactive interface for users to interact with the system's features. By following the installation instructions and utilizing the outlined features and guidelines for contribution, developers can effectively work on and improve the frontend application. If any issues arise, the troubleshooting section provides solutions to common problems.
