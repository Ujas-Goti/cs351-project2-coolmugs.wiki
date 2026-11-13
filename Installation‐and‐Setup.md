# Installation and Setup

This guide explains how to set up and run Cool Mugs locally.

## Requirements

Install the following before starting:

- Node.js
- npm
- A MongoDB Atlas account
- Git

## 1. Clone the Repository

```bash
git clone https://github.com/Ujas-Goti/cs351-project2-coolmugs.git
cd cs351-project2-coolmugs
```

## 2. Configure Environment Variables

Create a file named `.env` inside the `server` folder.

Add the following variables using your own MongoDB Atlas connection string and a long random session secret:

```env
MONGODB_URI=your_mongodb_connection_string
MONGODB_DB=coolmugs
SESSION_SECRET=your_long_random_secret
PORT=3000
```

**Important:** Never commit your `.env` file or share your actual credentials.

## 3. Install and Start the Server

Open a terminal in the project folder:

```bash
cd server
npm install
node seed.js
node server.js
```

The seed script loads the 25 mug products into MongoDB Atlas and creates unique indexes for usernames and email addresses.

The Express server runs on port 3000 by default.

## 4. Install and Start the Client

Open a second terminal in the project folder:

```bash
cd client
npm install
npm run dev
```

## 5. Open the Website

Visit:

http://localhost:5173/

The React frontend communicates with the Express backend through the `/api` routes.

## Troubleshooting

- **MongoDB connection error:** Check your MongoDB URI and Atlas network access settings.
- **Vite not recognized:** Run `npm install` inside the `client` folder.
- **Port already in use:** Stop the other process using the port before restarting.
- **Products not appearing:** Make sure the server is running and the seed script has completed successfully.