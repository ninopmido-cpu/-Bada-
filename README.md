# BIDA BUILD

Single-file Node.js storefront with SQLite, product upload, customer orders, and admin panel.

## Run locally

1. Install Node.js 18+.
2. In this folder run: `npm install`
3. Set admin credentials and session secret as environment variables (examples below).
4. Run: `npm start`
5. Open `http://localhost:3000`

### Environment variables

- `ADMIN_EMAIL`: admin email
- `ADMIN_PASSWORD`: initial admin password (only used when admin is first created)
- `SESSION_SECRET`: long random secret
- `PORT`: server port (optional)

Do not publish secrets or database files. For deployment use a host that supports persistent disk storage and Node.js. GitHub Pages does not run Node servers.
