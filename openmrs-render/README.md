# OpenMRS on Render

This project allows you to deploy OpenMRS on Render using Docker.

## Steps to Deploy

1. Download the latest OpenMRS WAR from [OpenMRS Downloads](https://openmrs.org/download/) and place it in this folder as `openmrs.war`.
2. Push this repo to GitHub.
3. On Render:
   - Go to **Web Services → New Web Service → Connect GitHub Repo**
   - Environment: **Docker**
   - Port: **8080**
   - Plan: **Free**
4. Wait for Render to build and deploy the container.
5. Open the provided URL in your browser and complete the OpenMRS setup wizard.
