# Next.js + tRPC + React Query Boilerplate

A full-stack TypeScript boilerplate with authentication, database integration, and a beautiful UI. Built with the latest technologies for rapid development.

## 🚀 Tech Stack

- **Framework**: [Next.js 15](https://nextjs.org/) with App Router
- **Type Safety**: [TypeScript](https://www.typescriptlang.org/)
- **API Layer**: [tRPC](https://trpc.io/) for end-to-end type safety
- **State Management**: [TanStack React Query](https://tanstack.com/query) for server state
- **Authentication**: [Better Auth](https://better-auth.dev/) with secure session management
- **Database**: [PostgreSQL](https://www.postgresql.org/) with [Prisma](https://prisma.io/) ORM
- **Styling**: [Tailwind CSS](https://tailwindcss.com/) with [shadcn/ui](https://ui.shadcn.com/) components
- **Form Handling**: [React Hook Form](https://react-hook-form.com/) with [Zod](https://zod.dev/) validation
- **Code Quality**: [Biome](https://biomejs.dev/) for linting and formatting
- **Icons**: [Lucide React](https://lucide.dev/)

## ✨ Features

- 🔐 **Complete Authentication System**
  - Email/password authentication
  - Session management
  - Protected routes
  - User registration and login forms
- 🎨 **Beautiful UI Components**
  - Fully accessible components from shadcn/ui
  - Dark/light theme support
  - Responsive design
  - Form validation with error handling
- 🔄 **Type-Safe API**
  - End-to-end type safety with tRPC
  - Optimistic updates
  - Caching and background refetching
  - Error boundaries
- 📊 **Database Ready**
  - PostgreSQL with Prisma
  - User, Session, and Account models
  - Database migrations
  - Type-safe database queries

## 🛠️ Getting Started

### Prerequisites

- Node.js 18+
- PostgreSQL database
- npm/yarn/pnpm/bun

### 1. Clone and Install

```bash
git clone <repository-url>
cd nextjs-trpc-template
npm install
```

### 2. Environment Setup

Create a `.env.local` file in the root directory:

```env
# Database
DATABASE_URL="postgresql://username:password@localhost:5432/database_name"

# Better Auth
BETTER_AUTH_SECRET="your-secret-key-here"
BETTER_AUTH_URL="http://localhost:3000"

# Next.js
NEXTAUTH_URL="http://localhost:3000"
```

### 3. Database Setup

```bash
# Generate Prisma client
npm run db:generate

# Run database migrations
npm run db:migrate

# (Optional) Open Prisma Studio
npm run db:studio
```

### 4. Run Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## 📁 Project Structure

```
src/
├── app/                    # Next.js app router
│   ├── (auth)/            # Authentication pages
│   │   ├── login/
│   │   └── signup/
│   ├── api/               # API routes
│   │   ├── auth/          # Better Auth endpoints
│   │   └── trpc/          # tRPC endpoints
│   ├── globals.css        # Global styles
│   ├── layout.tsx         # Root layout
│   └── page.tsx           # Home page
├── components/            # Reusable components
│   └── ui/               # shadcn/ui components
├── features/             # Feature-based modules
│   └── auth/             # Authentication feature
├── hooks/                # Custom React hooks
├── lib/                  # Utility libraries
│   ├── auth.ts           # Better Auth configuration
│   ├── db.ts             # Prisma client
│   └── utils.ts          # Utility functions
└── trpc/                 # tRPC configuration
    ├── client.tsx        # Client-side tRPC
    ├── server.tsx        # Server-side tRPC
    └── routers/          # API routers
```

## 🔧 Available Scripts

```bash
# Development
npm run dev              # Start development server with Turbopack
npm run build            # Build for production
npm run start            # Start production server

# Code Quality
npm run lint             # Run Biome linter
npm run format           # Format code with Biome

# Database
npm run db:generate      # Generate Prisma client
npm run db:migrate       # Run database migrations
npm run db:push          # Push schema changes
npm run db:studio        # Open Prisma Studio
```

## 🔐 Authentication

This boilerplate uses Better Auth for secure authentication:

- **Email/Password**: Traditional authentication
- **Session Management**: Secure session handling
- **Protected Routes**: Route-level protection
- **User Management**: Complete user CRUD operations

### Usage Example

```tsx
import { useSession } from "@/lib/auth-client";

export function Profile() {
  const { data: session, isPending } = useSession();

  if (isPending) return <div>Loading...</div>;
  if (!session) return <div>Please login</div>;

  return <div>Welcome, {session.user.name}!</div>;
}
```

## 📡 tRPC API

Type-safe API calls with full TypeScript integration:

```tsx
import { trpc } from "@/trpc/client";

export function UserProfile() {
  const { data: user, isLoading } = trpc.user.getProfile.useQuery();

  if (isLoading) return <div>Loading...</div>;

  return <div>{user?.name}</div>;
}
```

## 🎨 UI Components

Built with shadcn/ui for consistent, accessible components:

```tsx
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";

export function LoginCard() {
  return (
    <Card>
      <CardHeader>
        <CardTitle>Login</CardTitle>
      </CardHeader>
      <CardContent>
        <Input placeholder="Email" />
        <Button>Login</Button>
      </CardContent>
    </Card>
  );
}
```

## 🚀 Deployment

### Vercel (Recommended)

1. Push your code to GitHub
2. Connect to Vercel
3. Set environment variables
4. Deploy

### Docker

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build
EXPOSE 3000
CMD ["npm", "start"]
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Next.js](https://nextjs.org/) team for the amazing framework
- [tRPC](https://trpc.io/) for type-safe APIs
- [shadcn](https://ui.shadcn.com/) for the beautiful UI components
- [Better Auth](https://better-auth.dev/) for secure authentication
- [Prisma](https://prisma.io/) for the excellent ORM

---

**Happy coding!** 🎉
