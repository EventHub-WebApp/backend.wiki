# Backend Documentation

## Main Objective

The main objective of this project is to develop a robust and scalable backend system that powers our event management and ticketing web application. The application aims to provide event organizers with a platform to create, manage, and promote events, while allowing attendees to easily purchase tickets and enroll in specific event activities such as workshops and conferences. The backend system plays a crucial role in delivering a seamless and efficient experience for both event organizers and attendees.

## Team Members

The development of this project involves a dedicated team of professionals. Meet our talented team members:

1. Alaa Souabni - [GitHub Profile](https://github.com/alaasouabni)
   - Role: Backend & Frontend Developer

2. Houssem Ben Salem - [GitHub Profile](https://github.com/houssem-ben-salem)
   - Role: Backend & Frontend Developer

Our team members are highly skilled and committed to delivering a robust and efficient backend system for our event management and ticketing web application.


## Project Idea

The project idea revolves around creating a web application that offers event management and ticketing services. It consists of two main components - one for event organizers and one for attendees.

### Event Organizer Component

The event organizer component empowers organizers to:

- Create new events and provide event details such as name, description, location, date, and price.
- Manage event details, including updating event information, adding activities, and setting ticket prices.
- View statistics and analytics about their events, such as the list of attendees, ticket sales, and enrollment in specific event activities like workshops and conferences.

### Attendee Component

The attendee component enables users to:

- Browse and explore a wide range of available events based on categories, locations, or dates.
- Purchase tickets securely and conveniently for their desired events.
- Enroll in specific event activities like workshops and conferences.
- Receive event-related notifications and updates.

The backend system facilitates smooth communication between the two components, ensuring that event organizers can efficiently manage events while attendees can seamlessly participate and enjoy the events they are interested in.

## Architecture

Our backend follows a microservices architecture, which offers modularity and scalability. The architecture is composed of several independent services that communicate with each other via RESTful APIs. Each service focuses on a specific functionality, such as user management, event management, and activity tracking. This modular approach allows for easier development, testing, and maintenance of the system.

## API Documentation

The API documentation provides detailed information about each API endpoint, including the request and response formats, required parameters, and example requests and responses. It serves as a reference for frontend developers and other consumers of the API.

For more information, please refer to the [API Documentation](https://eventhub-webapp.github.io/doc.github.io/?fbclid=IwAR1dOOlWjbW66MBnX1Fs2XbB6CsPhEhyKhDijmwKNXxNCDecLJbNWMyYXKQ) file.

## Deployment

The backend is deployed on a cloud platform 'Heroku' to ensure scalability, availability, and reliability. The deployment process involves setting up the necessary infrastructure and configuring environment variables. The backend was then deployed to a custom domain name to ensure cookie setting (it was not possible using heroku domain name '*.herokuapp.com' because it is included in the Mozilla Foundation’s Public Suffix List).

Our deployed backend is hosted on the following link : [https://app.evenhub.online/](https://app.evenhub.online/)
