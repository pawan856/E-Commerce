
This project is a full-stack eCommerce application built using ASP.NET Core and React, demonstrating modern web development practices.

## Project structure

The project is structured in two main folders: backend and frontend:

![Architecture Overview](https://user-images.githubusercontent.com/62616436/197303811-70e17fc6-2030-4d35-acd6-b39e260deeba.jpg)

The backend architecture follows Clean Architecture and DDD principles:

![Backend Architecture](https://user-images.githubusercontent.com/62616436/197306704-176f824a-eccb-4bd1-bb5d-8247e9c532d6.png)

The frontend is organized as follows:

![Frontend Structure](https://user-images.githubusercontent.com/62616436/197306979-3078cec2-441a-44f5-bda5-e2d2ea64c43a.png)

## Backend

Built using ASP.NET Core. To run:
1. Navigate to the `API` directory.
2. Run `dotnet restore`.
3. Run `dotnet watch run`.

### Backend Technologies

- ASP.NET Core
- MediatR
- NWebsec
- Generic Repository Patterns
- Unit of Work Pattern
- Sqlite (Development)
- Mysql (Production)
- Swagger
- Automapper
- Hosted Services
- SignalR
- EntityFramework Core
- Identity
- Redis Distributed Cache

## Frontend

Generated with [Vite](https://vitejs.dev/guide/). To run:
1. Navigate to the `frontend` folder.
2. Run `npm i` to install packages.
3. Run `npm run dev` to start the development server.

### Frontend Technologies

- React
- Typescript
- TailwindCSS
- React Query
- Formik
- MobX
- Axios

### Mobile UX

This project is fully responsive and mobile-friendly, utilizing custom TailwindCSS configurations for a premium UI experience.
