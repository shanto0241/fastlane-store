# 🛍️ Fatlane Store | Modern E-Commerce Platform

A full-stack e-commerce platform built with NextJS 15 and React 19, inspired by TEMU's design. This project demonstrates modern web development practices and an end-to-end e-commerce experience.

## 🌟 Features

- 🚀 Built with Next.js 15 and React 19
- 💎 Type-safe development with TypeScript
- 🎨 Design with TailwindCSS
- 🗄️ PostgreSQL database with Prisma ORM
- 🔐 User authentication and authorization
- 🛒 Real-time product fetching for live updates
- 📊 Sanity Studio dashboard for product management
- ⚡ Optimized performance with server-side rendering

## 🚀 Quick Start

### Prerequisites

- npm or yarn
- Git

### Installation

1. Clone the repository

2. Install dependencies

```bash
npm install
# or
yarn install
```

3. Set up environment variables

```bash
cp .env.example .env
```

Fill in your environment variables in the `.env` file:

```env
DATABASE_URL="postgresql://..."
# etc..
```

4. Set up the database

```bash
npx prisma db push
npx prisma generate
```

5. Run the development server

```bash
npm run dev
# or
yarn dev
```

Visit `http://localhost:3000` to see your application running.

## 🏗️ Tech Stack

- **Frontend**

  - Next.js 15
  - React 19
  - TypeScript
  - TailwindCSS

- **Backend**

  - Next.js Server Actions & API Endpoints
  - Prisma ORM
  - PostgreSQL

- **Deployment**
  - Vercel
  - PostgreSQL (Your preferred provider)
