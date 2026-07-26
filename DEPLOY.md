# Step-by-Step Deployment Guide

This guide will help you quickly deploy the static site to Render in under 5 minutes.

## Prerequisites
- Docker installed on your machine.
- A Render account.

## Steps to Deploy

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd <repository-directory>
   ```

2. **Build the Docker image**
   ```bash
   docker build -t scholarships-site .
   ```

3. **Run the Docker container**
   ```bash
   docker run -d -p 80:80 --name scholarships-site scholarships-site
   ```

4. **Push to Render**
   - Go to your Render dashboard.
   - Create a new web service.
   - Connect your GitHub repository.
   - Follow the prompts to configure and deploy.

Congratulations! Your site should now be live.