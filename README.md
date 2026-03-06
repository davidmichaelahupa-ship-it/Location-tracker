# Location Tracker

## Overview
The Location Tracker is an application designed to help users keep track of their location in real-time and view historical data.

## Features
- Real-time location tracking
- Historical data visualization
- User-friendly interface
- Cross-platform compatibility

## Technology Stack
- **Frontend**: React
- **Backend**: Node.js, Express
- **Database**: MongoDB
- **Real-time communication**: WebSocket

## Setup Instructions
1. **Clone the repository**:
   ```bash
   git clone https://github.com/davidmichaelahupa-ship-it/location-tracker.git
   cd location-tracker
   ```

2. **Install dependencies**:
   - For the server:
     ```bash
     cd server
     npm install
     ```
   - For the client:
     ```bash
     cd client
     npm install
     ```

3. **Environment variables**: Create a `.env` file in the server directory and add the necessary environment variables. Here's an example:
   ```env
   MONGODB_URI=mongodb://localhost:27017/location-tracker
   PORT=5000
   ```

4. **Run the application**:
   - Start the server:
     ```bash
     cd server
     npm start
     ```
   - In a new terminal window, start the client:
     ```bash
     cd client
     npm start
     ```

5. **Open your browser** and navigate to `http://localhost:3000` to view the application.

## Usage Guide
- Users can log in to access their tracking data.
- Upon logging in, the application displays the user's current location on the map.
- Users can switch to the historical view to see where they have been.

## Contributions
Feel free to fork the repository and submit a pull request for any improvements!