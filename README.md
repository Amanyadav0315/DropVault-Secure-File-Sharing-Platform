# DropVault - Secure File Sharing Platform

DropVault is a full-stack secure file sharing app built with React, Express, and MongoDB. It lets users upload files, protect them with a password or expiry, and share secure download links.

Live demo: https://file-sharing-application-sigma.vercel.app/

## Overview

### What it does
- Upload single or multiple files
- Share secure download links
- Protect files with passwords
- Set automatic expiration dates
- Track download counts
- Show file previews, metadata, and QR codes

### Security and reliability
- File size validation up to 25 MB
- Dangerous file type filtering
- Optional SHA-256 password protection
- Automatic cleanup for expired files
- CORS support for approved origins

## Tech Stack

- Frontend: React, Vite, Axios, qrcode.react
- Backend: Node.js, Express, Multer, Mongoose
- Database: MongoDB
- Storage: Local filesystem

## Project Structure

```text
DropVault-Secure-File-Sharing-Platform/
├── client/              # React frontend
│   └── src/
│       ├── App.jsx      # Main application component
│       ├── App.css      # Styling
│       └── service/
│           └── api.js   # API service layer
├── server/              # Express backend
│   ├── controller/
│   │   └── image-controller.js  # Upload/download handlers
│   ├── models/
│   │   └── file.js      # MongoDB file schema
│   ├── routes/
│   │   └── routes.js    # API routes
│   ├── utils/
│   │   ├── upload.js    # Multer configuration
│   │   └── cleanup.js   # File cleanup utilities
│   ├── database/
│   │   └── db.js        # MongoDB connection
│   └── server.js        # Express server setup
├── vercel.json
└── README.md
```

## Getting Started

### Prerequisites
- Node.js installed
- MongoDB connection string

### Clone the repository

```bash
git clone <your-repo-url>
cd DropVault-Secure-File-Sharing-Platform
```

### Install dependencies

Backend:

```bash
cd server
npm install
```

Frontend:

```bash
cd ../client
npm install
```

### Environment variables

Create `server/.env`:

```env
MONGO_URI=your_mongodb_connection_string
PUBLIC_BASE_URL=https://your-api.example.com
CORS_ORIGINS=https://your-app.vercel.app,http://localhost:5173
PORT=8000
```

Create `client/.env.local`:

```env
VITE_API_URL=http://localhost:8000
```

## Run the Project

Start the backend:

```bash
cd server
npm run dev
```

Start the frontend:

```bash
cd ../client
npm run dev
```

The backend runs on port `8000` by default, and the frontend runs on the Vite development server.

## How to Use

### Upload files
1. Select files by drag and drop or by browsing your device.
2. Optionally add a password or expiration period.
3. Click Upload Files.
4. Copy the generated link or QR code and share it.

### Download files
1. Open the shared link.
2. Enter the password if the file is protected.
3. Download the file from the page.

## API Endpoints

### Upload file(s)
- `POST /upload`
- Body: `multipart/form-data`
- Fields:
  - `file` - required, supports multiple files
  - `password` - optional
  - `expiresInDays` - optional

### Get file info
- `GET /file/:fileId/info`
- Returns metadata such as name, size, type, download count, and expiration details.

### Download file
- `GET /file/:fileId`
- Query parameter:
  - `password` - optional if the file is protected

## Deployment

This project is designed to deploy the frontend on Vercel and the backend on a host with persistent storage such as Render, Railway, Fly, or a VM.

### Backend
- Root directory: `server`
- Build command: `npm install`
- Start command: `node server.js`
- Environment variables: `MONGO_URI`, `PUBLIC_BASE_URL`, `CORS_ORIGINS`, and optionally `PORT`

### Frontend
- Root directory: `client`
- Build command: `npm run build`
- Output directory: `dist`
- Environment variable: `VITE_API_URL`

## Maintenance

Expired and orphaned files can be cleaned with the utilities in `server/utils/cleanup.js`.

Example usage:

```js
import { cleanupExpiredFiles, cleanupOrphanedFiles } from './utils/cleanup.js';

await cleanupExpiredFiles();
await cleanupOrphanedFiles();
```

To run cleanup on a schedule, use a cron job such as:

```bash
0 2 * * * node /path/to/server/utils/cleanup.js
```

## Future Improvements

- User authentication and accounts
- File versioning and history
- Advanced search and filtering
- Cloud storage integration like S3 or Cloudinary
- Virus scanning for uploaded files
- Rate limiting to prevent abuse

## Notes

- The frontend includes `qrcode.react` for QR code generation.
- Local storage works well for development, but cloud storage is recommended for production.