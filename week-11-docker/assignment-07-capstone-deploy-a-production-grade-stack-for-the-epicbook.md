# Assignment 7 — Capstone: Deploy a Production-Grade Stack for The EpicBook

Part of the DevOps Micro Internship (DMI) with Agentic AI

---

## Purpose

In this assignment, you will deploy the EpicBook application as a production-oriented Docker Compose stack on a cloud VM. You will use optimized container images, isolated networks, health checks, persistent MySQL storage, a selected reverse proxy, logging, backup and restore testing, and reliability procedures.

---

# Task 0 — App Discovery and Architecture

## Goal

Review the EpicBook repository and design the intended application architecture.

### Evidence

#### Screenshot 1 — EpicBook Project Structure

Add a terminal screenshot showing the EpicBook project structure after cloning the repository.

![output ](screenshots/A7Screenshot1.png)

---

#### Screenshot 2 — Architecture Diagram

Add a screenshot of your architecture diagram showing:

- Public user
- Reverse proxy
- Frontend
- Backend
- Database
- Docker networks
- Public and private ports
- Persistent database storage

Add your full name inside the diagram or as a clear caption below it.

![output ](screenshots/A7Screenshot2.png)

---

#### Screenshot 3 — Environment Variables and Ports Document

Add a screenshot showing the contents of:

```text
docs/02-env-and-ports.md
```

It must document environment-variable names, internal ports, persistent-data details, and the health-check method. Do not expose real credentials or values.

![output ](screenshots/A7Screenshot3.png)

---

# Task 1 — Create Production Docker Images

## Goal

Create optimized production images for the EpicBook backend and frontend.

### Evidence

#### Screenshot 4 — Backend Dockerfile

Add a screenshot showing `backend/Dockerfile`, including:

- Dependency stage
- Minimal runtime stage
- Production startup command
- Internal backend port
- Non-root user configuration

![output ](screenshots/A7Screenshot4.png)

---

#### Screenshot 5 — Frontend Dockerfile

Add a screenshot showing `frontend/Dockerfile`, including:

- Nginx runtime image
- Static frontend files copied to the Nginx web root

![output ](screenshots/A7Screenshot5.png)

---

#### Screenshot 6 — Docker Ignore Files

Add a screenshot showing both:

```text
backend/.dockerignore
frontend/.dockerignore
```

![output ](screenshots/A7Screenshot6.png)

---

#### Screenshot 7 — Docker Image Builds and Size Comparison

Add a terminal screenshot showing successful builds of:

- Baseline backend image
- Optimized backend image
- Frontend image

The screenshot must also show the baseline and optimized backend image-size comparison.

![output ](screenshots/A7Screenshot7.png)

---

#### Screenshot 8 — Backend Running as Non-Root User

Add a terminal screenshot showing the optimized backend container running as a non-root user.

![output ](screenshots/A7Screenshot8.png)

---

### Notes

Write a short note covering:

- Baseline and optimized backend image sizes
- The image-size reduction achieved
- One Docker layer-caching optimization used
- The security benefit of running the backend as a non-root user

The optimized EpicBook backend Docker image has a size of 289 MB. The baseline image size is yet to be measured, so the exact image-size reduction will be calculated after the comparison.

The optimization uses a multi-stage Docker build and installs only production dependencies with npm ci --omit=dev.

One layer-caching optimization is copying package.json and package-lock.json before copying the application source code. This allows Docker to reuse the dependency installation layer when application code changes but dependencies remain unchanged.

The backend also runs as a non-root user (node), reducing the potential damage an attacker could cause if the application were compromised.
---

# Task 2 — Create the Docker Compose Stack and Networks

## Goal

Create one Docker Compose stack containing the reverse proxy, frontend, backend, and MySQL database.

### Evidence

#### Screenshot 9 — Docker Compose Services

Add a screenshot showing `docker-compose.yml` with all four services:

```text
reverse-proxy
frontend
backend
database
```

![output ](screenshots/A7Screenshot9.png)

---

#### Screenshot 10 — Networks and Named Volume

Add a screenshot showing:

- `front-tier` network
- `back-tier` network
- `db_data` named volume

![output ](screenshots/A7Screenshot10.png)

---

#### Screenshot 11 — Docker Compose Validation

Add a terminal screenshot showing successful Docker Compose validation without exposing environment-variable values or secrets.

![output ](screenshots/A7Screenshot11.png)

---

# Task 3 — Configure Health Checks and Startup Dependencies

## Goal

Configure health checks and ensure services start only after their dependencies are healthy.

### Evidence

#### Screenshot 12 — Backend Health Endpoint

Add a screenshot showing the backend application configuration for the `/health` endpoint.

![output ](screenshots/A7Screenshot12.png)

---

#### Screenshot 13 — MySQL and Backend Health Checks

Add a screenshot showing `docker-compose.yml` with health checks for MySQL and the backend.

![output ](screenshots/A7Screenshot13.png)

---

#### Screenshot 14 — Frontend and Reverse-Proxy Health Checks

Add a screenshot showing:

- Frontend health check
- Reverse-proxy health check
- `depends_on` conditions using `service_healthy`

![output ](screenshots/A7Screenshot14.png)

---

#### Screenshot 15 — Running Healthy Services

Add a terminal screenshot showing Docker Compose service status. The database, backend, frontend, and reverse proxy must be running successfully.

![output ](screenshots/A7Screenshot15.png)

---

#### Screenshot 16 — Public Health Endpoint

Add a terminal screenshot showing a successful response from the public application health endpoint through the reverse proxy.

![output ](screenshots/A7Screenshot16.png)

---

#### Screenshot 17 — Health-Check and Startup-Order Document

Add a screenshot showing the contents of:

```text
docs/03-healthchecks-and-depends-on.md
```

Explain the health-check method for each service and the startup dependency order.

![output ](screenshots/A7Screenshot17.png)

---

# Task 4 — Configure the Reverse Proxy and Same-Origin Routing

## Goal

Use either Nginx or Traefik as the only public entry point for the EpicBook application.

### Evidence

#### Screenshot 18 — Selected Reverse-Proxy Configuration

Add a screenshot showing the configuration for your selected reverse proxy.

It must show routes for:

- Static frontend assets
- Application pages
- API requests
- Health endpoint

![output ](screenshots/A7Screenshot18.png)

---

#### Screenshot 19 — Only Reverse Proxy Publishes Port 80

Add a screenshot of `docker-compose.yml` showing that only the `reverse-proxy` service publishes port 80.

![output ](screenshots/A7Screenshot19.png)

---

#### Screenshot 20 — Reverse-Proxy Route Testing

Add a terminal screenshot showing successful requests through the selected reverse proxy to:

- Application page
- One API endpoint
- One static asset
- Health endpoint

![output ](screenshots/A7Screenshot20.png)

---

#### Screenshot 21 — EpicBook Application Through Public IP

Add a browser screenshot showing the EpicBook application loaded through the VM public IP address.

Add your full name as a clear caption below the screenshot.

![output ](screenshots/A7Screenshot21.png)

---

#### Screenshot 22 — Proxy Routing and CORS Document

Add a screenshot showing the contents of:

```text
docs/04-proxy-routing-and-cors.md
```

Explain the proxy routes and state whether CORS was required and why.

![output ](screenshots/A7Screenshot22.png)

---

# Task 5 — Prove Data Persistence, Backup, and Restore

## Goal

Verify MySQL persistence and perform a controlled backup and restore drill.

### Evidence

#### Screenshot 23 — MySQL Volume Configuration

Add a terminal screenshot showing the `db_data` named volume and its MySQL mount configuration.

![output ](screenshots/A7Screenshot23.png)

---

#### Screenshot 24 — Test Data Before Backup

Add a terminal screenshot showing the selected test data before the backup and restore drill.

![output ](screenshots/A7Screenshot24.png)

---

#### Screenshot 25 — Successful Backup Creation

Add a terminal screenshot showing successful backup creation and the backup file stored in the host backup directory.

![output ](screenshots/A7Screenshot25.png)

---

#### Screenshot 26 — Controlled Data-Loss Test

Add a terminal screenshot showing that the selected test record was removed during the controlled data-loss test.

![output ](screenshots/A7Screenshot26.png)

---

#### Screenshot 27 — Restore Verification

Add a terminal screenshot showing successful restore and verification that the deleted test record is available again.

![output ](screenshots/A7Screenshot27.png)

---

#### Screenshot 28 — Persistence After Down/Up Cycle

Add a terminal screenshot showing that database data remains available after a non-destructive Docker Compose down/up cycle.

Do not use `docker compose down -v`.

![output ](screenshots/A7Screenshot28.png)

---

#### Screenshot 29 — Persistence and Backup Document

Add a screenshot showing the contents of:

```text
docs/05-persistence-and-backup.md
```

Include the backup plan and restore procedure.

![output ](screenshots/A7Screenshot29.png)

---

# Task 6 — Configure Logging and Observability

## Goal

Configure useful reverse-proxy and backend logs without exposing sensitive information.

### Evidence

#### Screenshot 30 — Logging Configuration

Add a screenshot showing:

- Configuration for the selected reverse proxy
- Proxy log format
- Docker Compose host log-directory bind mount

![output ](screenshots/A7Screenshot30.png)

---

#### Screenshot 31 — Persistent Proxy Logs and Backend Logs

Add a terminal screenshot showing:

- Selected reverse-proxy logs available from the host directory after a proxy restart
- Backend logs displayed through Docker Compose

![output ](screenshots/A7Screenshot31.png)

---

### Notes

Write a short note covering:

- The selected reverse proxy
- Host path used for reverse-proxy logs
- How backend logs are viewed
- Whether JSON or standard text logs were used
- Why passwords, tokens, headers, and database connection strings must not appear in logs

  **Selected reverse proxy:** Nginx was selected as the reverse proxy for The EpicBook application.
  **Host log directory:** Reverse-proxy logs are stored on the host machine in `logs/proxy/`. This directory is bind-mounted to `/var/log/nginx` inside the reverse-proxy container. The access and error logs are therefore available outside the container.
  **Backend logs:** Backend application logs are written to the container's standard output and error streams. They can be viewed using:

  ```bash
  docker compose logs backend
  ```

  **Log format:** Standard timestamped text logs were used with a custom Nginx access-log format. The logs record request details such as the timestamp, request method, URI, HTTP status, response size and request duration.
  **Protection of sensitive information:** Passwords, authentication tokens, authorization headers, session identifiers and database connection strings must not appear in logs. Logging this information could expose credentials, allow unauthorized access, compromise user accounts or reveal sensitive application and database details. Logs should contain only the information needed to monitor and troubleshoot the application.

---

# Task 7 — Deploy and Verify the Stack on a Cloud VM

## Goal

Deploy the completed Docker Compose stack on an AWS or Azure VM and verify public access.

### Evidence

#### Screenshot 32 — VM Public IP and Inbound Rules

Add a cloud-console screenshot showing:

- VM public IP address
- SSH port 22 restricted to your IP address
- HTTP port 80 allowed from Anywhere

![output ](screenshots/A7Screenshot32.png)

---

#### Screenshot 33 — Cloud VM Stack Verification

Add a VM terminal screenshot showing:

- Docker Compose service status
- Successful public health or API response
- No published database, frontend, or backend ports

![output ](screenshots/A7Screenshot33.png)

---

#### Screenshot 34 — EpicBook Application on Cloud VM

Add a browser screenshot showing the EpicBook application loaded through the VM public IP address.

Add your full name as a clear caption below the screenshot.

![output ](screenshots/A7Screenshot34.png)

---

### Notes

Write a short note covering:

- Cloud provider used
- VM operating system
- Public port exposed
- Security rules configured
- Confirmation that the application and backend API worked through the reverse proxy

The EpicBook application was deployed on Amazon Web Services (AWS) using an Ubuntu 24.04 LTS EC2 virtual machine.

The deployment exposes only port 80 (HTTP) publicly through an Nginx reverse proxy. The security rules were configured to allow SSH (port 22) only from my IP address and HTTP (port 80) from anywhere. The frontend, backend API, and MySQL database ports remain private and are not directly exposed to the internet.

Deployment was successfully verified: the EpicBook application loaded in the browser, books were displayed, and the backend API responded successfully through the Nginx reverse proxy. This confirmed that the reverse proxy could route requests to the application services correctly.

---

# Task 8 — Automate Deployment with CI/CD (Optional)

## Goal

Optionally automate image build, image push, and deployment through GitHub Actions or Azure Pipelines.

### Optional Evidence

#### Optional Screenshot — Successful CI/CD Pipeline Run

Add a screenshot showing a successful pipeline run with build, image push, deployment, and verification stages.

![output ](screenshots/A7ScreenshotOPT.png)

---

### Optional Notes

Write a short note covering:

- CI/CD platform used
- Image-tagging method
- Registry used
- Deployment trigger
- Manual approval or secret-handling approach

 CI/CD Platform: GitHub Actions was used to automate the building, publishing and deployment of EpicBook Docker images.Image-Tagging Method: Docker images were tagged using the Git commit SHA (${{ github.sha }}), allowing each image to be traced to a specific code revision.Container Registry: GitHub Container Registry (GHCR) was used to store the backend and frontend Docker images.Deployment Trigger: The pipeline automatically runs whenever new changes are pushed to the main branch. AWS Systems Manager (SSM) executes the deployment commands on the EC2 instance. Manual Approval and Secret Handling: Deployment is fully automated without manual approval. GitHub OIDC was used to authenticate with AWS and obtain temporary credentials through an IAM role, eliminating the need to store long-lived AWS access keys in GitHub. GitHub Actions also uses its built-in GITHUB_TOKEN to authenticate with GHCR.

---

# Task 9 — Perform Reliability Tests and Create an Operations Runbook

## Goal

Test controlled service failures and document safe operating procedures.

### Evidence

#### Screenshot 35 — Backend Failure and Recovery

Add a terminal screenshot showing:

- Backend failure test
- Expected unavailable response through the reverse proxy
- Backend restart
- Successful health-check recovery

![output ](screenshots/A7Screenshot35.png)

---

#### Screenshot 36 — Database Failure and Recovery

Add a terminal screenshot showing:

- Database outage test
- Failed database-dependent request
- Database restart
- Successful application recovery

![output ](screenshots/A7Screenshot36.png)

---

### Notes

Write a short operations runbook covering:

- Safe restart procedure for reverse proxy, frontend, backend, and database
- Backup and restore procedure
- Secret-rotation approach
- Database recovery procedure
- What to check when the application returns an error
- Results of backend and database reliability tests

 EpicBook Operations Runbook

  1. Starting and Stopping the Stack

Start all services:

```bash
sudo docker compose up -d
```

Stop safely without deleting data:

```bash
sudo docker compose stop
```

Check service health:

```bash
sudo docker compose ps
```

 2. Safe Service Restart

Restart services individually when necessary:

```bash
sudo docker compose restart reverse-proxy
sudo docker compose restart frontend
sudo docker compose restart backend
sudo docker compose restart database
```

Check health after restarting. Never use `docker compose down -v` during normal operations because it can delete database volumes.

 3. Backup and Restore

**Backup:**

```bash
mkdir -p backups
sudo docker compose exec -T database sh -c \
'exec mysqldump -u"$MYSQL_USER" -p"$MYSQL_PASSWORD" "$MYSQL_DATABASE"' \
> backups/epicbook-backup.sql
```

Store backups securely outside the EC2 instance.

**Restore:** After verifying the backup and target database, restore with:

```bash
cat backups/epicbook-backup.sql | \
sudo docker compose exec -T database sh -c \
'exec mysql -u"$MYSQL_USER" -p"$MYSQL_PASSWORD" "$MYSQL_DATABASE"'
```

 4. Secret Rotation

Generate new database and application secrets, update the protected environment configuration, restart affected services, and verify functionality. Revoke old secrets after successful verification. Never commit secrets to GitHub.

 5. Database Recovery

1. Check service status and database logs.
2. Start MySQL:

```bash
sudo docker compose start database
```

3. Wait until MySQL becomes healthy.
4. If the backend remains in a restart loop, restart it:

```bash
sudo docker compose restart backend
```

5. Verify all services and test the application. Never delete the database volume during recovery.

    6. Application Error Troubleshooting

Check service status and logs:

```bash
sudo docker compose ps
sudo docker compose logs --tail=50
```

Common HTTP responses:

- `404` — Route or resource not found.
- `500` — Application error.
- `502` — Reverse proxy cannot reach an upstream service.
- `503` — Service temporarily unavailable.

Check database connectivity, service health, and application logs before restarting services.

   7. Reliability Test Results

**Backend test:**

- Stopped the backend container.
- Reverse proxy returned HTTP 502.
- Restarted the backend.
- Backend became healthy and the homepage returned HTTP 200.
- Result: Successful recovery.

**Database test:**

- `/api/cart` initially returned HTTP 200.
- Stopped MySQL; the backend entered a restart loop due to database connection errors (`EAI_AGAIN`).
- Restarted MySQL; backend and reverse proxy recovered.
- Result: All four services returned to healthy status.

No named volumes or persistent database data were deliberately deleted.

---

# Final Public Application URL

**EpicBook URL:** `http://3.234.140.184/`

Replace the placeholder with your working public URL.

---

# GitHub Repository URL

**Your Fork or Repository URL:** `https://github.com/Weblife007`

---

# LinkedIn Requirement

## Goal

Create a professional LinkedIn post of 6–10 lines about your EpicBook capstone deployment.

Your post must include:

- The architectural decision that most improved reliability
- Your biggest image-size reduction, with numbers
- Key production-hardening lessons
- A deployment verification image

### Evidence

**LinkedIn Post URL:** `https://lnkd.in/p/ejw_Acnd`

#### LinkedIn Post Screenshot

![output ](screenshots/A7LinkedPost.png)


---

# Submission Checklist

- [ ] EpicBook repository reviewed and architecture diagram created
- [ ] Environment variables, ports, persistence, and health-check details documented
- [ ] Backend and frontend production Dockerfiles created
- [ ] Backend runs as a non-root user
- [ ] Docker image-size comparison completed
- [ ] Docker Compose stack includes reverse proxy, frontend, backend, and database
- [ ] `front-tier` and `back-tier` networks configured
- [ ] `db_data` named volume configured
- [ ] MySQL, backend, frontend, and reverse-proxy health checks configured
- [ ] Startup dependencies use `service_healthy`
- [ ] Nginx or Traefik selected as the only public reverse proxy
- [ ] Only reverse-proxy port 80 is publicly published
- [ ] Same-origin routing configured and CORS used only when required
- [ ] Backup, restore, and persistence testing completed
- [ ] Reverse-proxy and backend logs verified
- [ ] Cloud VM deployment verified through the public IP
- [ ] Backend and database reliability tests completed
- [ ] Screenshots 1–36 included
- [ ] Required notes completed
- [ ] LinkedIn post URL and screenshot included
- [ ] Full name visible in required screenshots or captions
- [ ] No passwords, tokens, private keys, account IDs, or other sensitive information exposed

---

## 📌 About DMI & CloudAdvisory

DevOps Micro Internship (DMI) is a project-based DevOps program run by Pravin Mishra (The CloudAdvisory) focused on real-world execution, systems thinking, and career readiness.

It helps learners build strong DevOps foundations with hands-on experience.

---

## 📌 Resources

- 🌐 DMI Official Website: https://dmi.pravinmishra.com?utm_source=github&utm_medium=readme  
- 🎓 University: https://university.pravinmishra.com?utm_source=github&utm_medium=readme  
- 💬 Discord Community: https://discord.pravinmishra.com?utm_source=github&utm_medium=readme  
- 📝 Blog: https://dmi.pravinmishra.com/blog?utm_source=github&utm_medium=readme  
- ▶️ YouTube Playlist: https://www.youtube.com/playlist?list=PLFeSNDtI4Cho  
- 🔗 Pravin Mishra (LinkedIn): https://www.linkedin.com/in/pravin-mishra-aws-trainer/  
- 🏢 CloudAdvisory (LinkedIn): https://www.linkedin.com/company/thecloudadvisory/

---

*This submission is part of DevOps Micro Internship (DMI) — Agentic AI Track.*
