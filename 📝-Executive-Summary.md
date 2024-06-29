# Executive Summary
![IMG_1290](https://github.com/Yaremadzulynsky/AeroRadarGeneral/assets/60479922/162c4ccd-7f7e-451e-92e6-bc8a4383dfcb)

With AeroDrone's team located overseas and operating in different time zones, I needed to take ownership of the project. I was given a rough idea of the desired functionality for the final product and took on the full responsibility of ideation, design, prototyping, and software development. With the support of my manager, Dmytro Shymkiv, I was able to independently navigate every aspect of this project, from the initial concept to the final product.

The Advanced Blackbox System (ABS) project is a comprehensive data streaming initiative designed to enhance drone operations through robust data logging, real-time tracking, and global communication capabilities. This project integrates multiple hardware and software components to create a modular and scalable solution that addresses the critical needs of drone telemetry.

The Blackbox system not only logs and stores flight data but also livestreams telemetry data for real-time monitoring. I developed a flexible and user-friendly website that allows the addition and management of multiple Blackboxes attached to drones, making it possible to monitor and control fleets of drones simultaneously. The website provides detailed visualizations, including real-time tracking on Google Maps, and allows users to configure settings and analyze flight logs.

Key hardware components include the Arduino MKR WiFi 1010 for connectivity, Pixhawk 6C for autopilot capabilities, and the Iridium 9602N satellite modem for global communication. The system also utilizes custom 3D printed housings for protecting the hardware.

On the software side, Firebase is used for data management, while the Google Maps API enables real-time location tracking. The Rock 7 platform is employed for registering and configuring the satellite modem.

Furthermore, the Blackbox communication module has the potential to enable satellite-based drone control, opening up new possibilities for remote and autonomous drone operations. This project demonstrates a modular and scalable approach, allowing easy integration and replacement of components to future-proof the system.

Overall, this initiative provides a robust solution for enhancing drone operations, making it ideal for applications requiring comprehensive data analysis, real-time monitoring, and global communication capabilities.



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


