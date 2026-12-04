# Customer Helpdesk System

Independent MERN application with JWT authentication, rotating refresh tokens, role-based authorization, Mongoose models, REST CRUD, search/filter/pagination, notifications, tests, seed data and CI.

## Roles
- Admin
- Support Manager
- Support Agent
- Customer

## Models
User, Notification, RefreshToken, Ticket, TicketMessage, Category, Assignment, Activity.

## Start
Copy `server/.env.example` to `server/.env`, run `npm install` in server and client, then `npm run dev` in both.
