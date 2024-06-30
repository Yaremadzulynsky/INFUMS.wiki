# Executive Summary
![IMG_1290](https://github.com/Yaremadzulynsky/AeroRadarGeneral/assets/60479922/162c4ccd-7f7e-451e-92e6-bc8a4383dfcb)

For my first co-op at the University of Waterloo, I worked as an engineering intern at AeroDrone, a drone technology company based in Ukraine. During my 4 months at AeroDrone, I was tasked with developing an integrated system, including designing proprietary hardware, writing custom software and orchestrating cloud services, which would allow live monitoring of autonomous drone fleets (including 2 way communication). The project included both the programming elements and the design and construction of a proprietary UAV blackbox which would stream telemetry data via satellite connection. This data was to be displayed graphically live on a secure website to allow central monitoring of drone fleets. 

With AeroDrone's team located overseas and operating in different time zones, and limited financial resources or other support resources, I needed to take full ownership of all aspects of the project. I was given a rough idea of the desired functionality for the final product and was then responsible for ideation, design, prototyping, and software development. With the support of my manager, [Dmytro Shymkiv](https://forumkyiv.org/en/speakers/dmitro-shimkiv-2022) (former General Manager of Microsoft Ukraine & former Deputy Head of the Presidential Administration of Ukraine), I was able to independently navigate every aspect of this project, from the initial concept to the final product. 

Project INFUMS not only logs and stores flight data but also livestreams telemetry data for real-time monitoring. I developed a flexible and user-friendly website that allows the addition and management of multiple blackboxes attached to drones, making it possible to monitor drone fleets. The website provides detailed visualizations, including real-time tracking on Google Maps, and allows users to configure settings and analyze flight logs.  

Key hardware components include the Arduino MKR WiFi 1010 for connectivity, Pixhawk 6C for telemetry data, and the Iridium 9602N satellite modem for global communication (early versions also included wifi and cellular connectivity). The project also utilizes custom 3D printed housings to protect the hardware.

On the software side, Firebase is used for data management, while the Google Maps API enables real-time location visualization. The Rock 7 platform is employed to register and configure the satellite modem.

In addition to monitoring, the blackbox communication module has the potential to enable satellite-based drone control, opening up new possibilities for remote and autonomous drone operations. 

Overall, this project provides a robust solution for enhancing drone operations, making it ideal for applications requiring comprehensive data analysis, real-time monitoring, and global communication capabilities. It is also modular and scalable, allowing easy integration and replacement of components to future-proof the system.

Note: After completing my internship with AeroDrone, I was given the incredible opportunity to continue this project personally, allowing me to continue development on my own time.

## Objectives and Goals

- Develop a reliable Blackbox system for drones that ensures real-time data transmission and global connectivity.
- Implement detailed flight logging and playback features to facilitate thorough analysis and reporting.
- Design a modular architecture to allow easy integration and replacement of components for future scalability.
- Provide a user-friendly interface for monitoring and managing drone telemetry data.

## System Architecture
<img width="1032" alt="Screenshot 2023-04-30 at 4 00 19 PM" src="https://user-images.githubusercontent.com/60479922/235373774-931c5e4f-babc-4ec3-9313-546d6e9a727d.png">

The system leverages a combination of serial, satellite, and HTTP/API communication mediums to ensure seamless data transmission. Key components include the Arduino MKR WiFi 1010, the Pixhawk 6C, and the Iridium 9602N satellite modem for global communication. The system also utilizes custom designed 3D printed housings and overall enclosure of the hardware components.

## Key Features

- **Global Connectivity:** Utilizes the Iridium satellite network to provide reliable communication even in remote areas.
- **Flight Logging and Playback:** Captures detailed flight data for post-flight analysis and reporting.
- **Live Flight Tracking:** Provides real-time tracking of drone location and status.
- **Modular Design:** Ensures easy scalability and integration of new components.

## Software and Integration

- **Firebase:** Used for storing and managing telemetry data, with functions for real-time updates and data retrieval.
- **Google Maps API:** Integrated for displaying real-time drone paths and locations.
- **Rock 7 Platform:** Used for 2 way communication with each blackbox.

## Front-End Implementation

The front-end application, built using React and TypeScript, provides an intuitive interface for users to interact with the system. Key features include:
- **Global State Management:** Managed using a global provider for consistent state across the application.
- **Data Visualization:** Displays flight data and mission logs in a user-friendly format.
- **User Authentication:** Ensures secure access to the application.
- **Settings and Configuration:** Allows users to customize and configure system settings.

## Operational Workflow

1. **Modem Registration and Configuration:** Contact Ground Control to link the modem to the Aerodrone Rock 7 account and configure it for data delivery.
2. **Firebase Setup:** Map device IDs to drone IDs for efficient identification and management of telemetry data.

## Future Enhancements

- Develop a more cost-effective data collection method using generic sensor arrays and microcontrollers.
- Design and produce a custom PCB to streamline production.
- Implement advanced data visualization tools using Chartly.js for better graphical representations of flight data.


