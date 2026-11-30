# nodejs_apprunner

A minimal Express service for [AWS App Runner](https://aws.amazon.com/apprunner/). It returns "Hello World from App Runner!" on `/` and listens on the port in the `PORT` environment variable (App Runner sets it; the default is 8080).

## Files

| File | Purpose |
|---|---|
| `app.js` | Express app with one route |
| `package.json` | Dependencies and `npm start` |
| `apprunner.yaml` | App Runner source-code build and run configuration |
| `Dockerfile` | Container image, for image-based deployment |

## Run locally

```bash
npm install
npm start
# http://localhost:8080
```

## Deploy to App Runner

- **From source:** connect this repository in App Runner and choose "Use a configuration file". App Runner reads `apprunner.yaml`, runs `npm install` and starts `node app.js` on port 8080.
- **From an image:** build the `Dockerfile`, push it to Amazon ECR and create the service with port **8080**.
