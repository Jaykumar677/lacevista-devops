# LaceVista DevOps

LaceVista is an e-commerce website for shoes, built by a student team with Node.js, Express and MongoDB. This repository holds the application and the Jenkins pipeline that builds, tests, scans, deploys and releases it. I was the team lead on this project.

## Pipeline
The `Jenkinsfile` defines six stages. Each run goes through them in order.

| Stage | What it does |
|---|---|
| Build | Builds the Docker image from the `Dockerfile` |
| Test | Installs dependencies and runs the Mocha tests with `npm test`, saving the results as JUnit XML |
| Code Quality | Runs a SonarCloud scan with the sonar-scanner Docker image |
| Security | Runs a Snyk scan of the dependencies |
| Deploy | Starts the web app and MongoDB with Docker Compose |
| Release | Tags the build as `v1.0.<build number>` and creates a GitHub release |

The SonarCloud, Snyk and GitHub tokens are stored as Jenkins credentials, not in the code. The latest release is v1.0.34.

## Application
- Shop with a product catalogue, a cart and a checkout form that collects shoe measurements
- Signup and login with sessions and hashed passwords
- Order management and an admin view of submitted orders
- LaceBot, a chatbot that answers questions about shipping, returns and prices

## Project structure
- `controllers/`, `routes/`, `models/` (cart, order, product, user): the MVC application code
- `views/`: EJS templates
- `public/`: stylesheets, scripts and images
- `Test/` and `E2E-Tests/`: Mocha and Chai tests and the test case document
- `cypress/`: Cypress browser tests
- `app.js`: server entry point

## Run locally
1. Install Docker.
2. Run `docker compose up --build`.
3. Open http://localhost:3000.

Docker Compose starts the web app and a MongoDB database with a saved data volume.

## Limitations
- The Snyk step reports problems but does not stop the build.
- The deploy stage starts the application on the machine that runs Jenkins. It does not deploy to a cloud service.

## Tech
Node.js, Express, MongoDB, Mongoose, EJS, Materialize CSS, express-session, bcrypt, Nodemailer, Socket.IO, Docker, Docker Compose, Jenkins, SonarCloud, Snyk, Mocha, Chai, Cypress
