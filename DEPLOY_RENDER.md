# Deploy on Render

This project is ready to deploy to Render as a public web service with a free `onrender.com` subdomain.

## What Render requires

Render deploys web services from a Git provider or a public Git repository, and every web service gets a public `onrender.com` subdomain. Render's docs also note that a public web service must bind to host `0.0.0.0`, and the default expected port is `10000`.

Official docs:

- Web services: https://render.com/docs/web-services
- Node/Express deploy: https://render.com/docs/deploy-node-express-app
- MySQL deploy: https://render.com/docs/deploy-mysql
- Blueprint spec: https://render.com/docs/blueprint-spec

## Files added for Render

- `render.yaml`: Blueprint for the Node web service
- `server/index.js`: now trusts the Render proxy for secure production session cookies

## Before you deploy

You need:

1. A Render account
2. A GitHub, GitLab, or Bitbucket repo containing this project
3. A MySQL database reachable by Render

## Recommended setup

### Option A: Use Render web service + external MySQL

This is the simplest way to get a public link fast.

In Render:

1. Push this project to a Git repository
2. In Render, create a new Blueprint or Web Service from that repo
3. Use:
   - Build Command: `npm install`
   - Start Command: `npm start`
4. Set environment variables:
   - `MYSQL_HOST`
   - `MYSQL_PORT=3306`
   - `MYSQL_USER`
   - `MYSQL_PASSWORD`
   - `MYSQL_DATABASE`
   - `GEMINI_API_KEY`
5. Deploy

### Option B: Add MySQL inside your Render workspace

Render's MySQL docs currently describe deploying MySQL as a private Docker-based service with a persistent disk. The Node app should then connect to that internal MySQL hostname from the same region.

From the docs, MySQL private services should use:

- Mount path: `/var/lib/mysql`
- Environment variables for MySQL:
  - `MYSQL_DATABASE`
  - `MYSQL_USER`
  - `MYSQL_PASSWORD`
  - `MYSQL_ROOT_PASSWORD`

Docs: https://render.com/docs/deploy-mysql

## After deploy

Your public URL will look like:

`https://your-service-name.onrender.com`

Render's docs say every web service gets a unique `onrender.com` subdomain.

## Important note

I prepared the project for Render, but I cannot complete the final launch by myself from this machine because:

- Git is not installed here
- there is no linked Git provider account available
- Render deployment requires your Render account/dashboard access

Once your repo is on GitHub or another supported provider, this project is ready for the Render web-service setup above.
