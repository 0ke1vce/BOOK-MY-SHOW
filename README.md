<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:05070c,50:0070f3,100:06b6d4&height=120&text=Movie%20Ticket%20Booking%20System&fontColor=ffffff&fontSize=32&fontAlignY=55" width="100%" alt="BookMyShow Clone Banner" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Stack-MERN-05070C?style=for-the-badge&logo=mongodb&logoColor=06B6D4" />
  <img src="https://img.shields.io/badge/Backend-Express%204-05070C?style=for-the-badge&logo=express&logoColor=FFFFFF" />
  <img src="https://img.shields.io/badge/Database-MongoDB%20%2F%20Mongoose-05070C?style=for-the-badge&logo=mongodb&logoColor=0070F3" />
  <img src="https://img.shields.io/badge/Auth-JWT%20%2B%20bcryptjs-05070C?style=for-the-badge&logo=jsonwebtokens&logoColor=06B6D4" />
</p>

## Overview

A full-stack **movie ticket booking platform** inspired by BookMyShow, built with **Node.js**, **Express**, **MongoDB (Mongoose)**, **JWT authentication**, and a dedicated client interface (`client/`).

## Architecture

```mermaid
flowchart LR
    Client["client/\n(Web UI)"] -->|"REST API + JWT"| Server["server.js\n(Express API)"]
    Server --> Routes["routes/"]
    Routes --> Models["models/\n(Mongoose Schemas)"]
    Models --> DB[("MongoDB")]
```

## Features

- User authentication powered by **bcryptjs** password hashing and **JWT** tokens
- Modular **Express** routes and **Mongoose** data models
- Movie catalog & asset helper (`download-images.js`, `data/`, `public/`)
- Concurrent full-stack dev workflow (`npm run dev:full`)

## Getting Started

```bash
npm install
cd client && npm install && cd ..

# Run server and client concurrently
npm run dev:full
```

Create a `.env` file with your MongoDB connection string and JWT secret before starting the server.

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:05070c,50:0070f3,100:06b6d4&height=80&section=footer" width="100%" />
</p>
