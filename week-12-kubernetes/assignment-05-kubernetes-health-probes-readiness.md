# Assignment 5 — Kubernetes Health Probes (Readiness)

Part of the DevOps Micro Internship (DMI) with Agentic AI

---

## Purpose

In this assignment, you will configure and test a Kubernetes readiness probe. You will create a baseline NGINX Deployment, add an HTTP readiness probe, intentionally break it, observe a stalled rollout, and restore the working configuration.

You will also demonstrate how readiness probes protect rolling updates.

---

# Task 0 — Prepare the Lab Environment

## Goal

Confirm that you are connected to your learning cluster and remove the previous assignment’s HPA and NGINX Deployment before starting this lab.

No screenshot or written notes are required for this pre-check.

---

# Task 1 — Set Up Your Lab Directory

## Goal

Create and enter a dedicated directory for the readiness-probe lab.

### Evidence

#### Screenshot 1 — Terminal showing that you are working inside `~/k8s-labs/health-probes-readiness`

![output ](screenshots/A5Screenshot1.png)

---

### Notes

**1. What is the purpose of a readiness probe?**

A readiness probe is a health check used by Kubernetes to determine whether a container is ready to accept application traffic. It helps ensure that traffic is only sent to Pods whose applications are functioning and ready to serve requests. If a readiness probe fails, Kubernetes marks the Pod as NotReady and stops sending traffic to it through Services until it passes the check again.

**2. Why is a Pod being Running not always enough to confirm it can serve traffic?**

A Pod being Running only means its containers have started successfully. It does not necessarily mean the application inside is fully initialized or ready to handle requests. For example, an application may still be loading configuration, connecting to a database, or performing startup operations. A readiness probe helps Kubernetes distinguish between a running container and an application that is actually ready to serve traffic.

---

# Task 2 — Create a Baseline Deployment Without Probes

## Goal

Create a baseline NGINX Deployment with two replicas and no readiness probe.

### Evidence

#### Screenshot 2 — Completed `00-nginx-deploy-baseline.yaml` manifest

![output ](screenshots/A5Screenshot2.png)

---

#### Screenshot 3 — Output showing a successful rollout and two running NGINX Pods

![output ](screenshots/A5Screenshot3.png)

---

#### Screenshot 4 — Relevant output from `kubectl describe deployment nginx-deployment`

![output ](screenshots/A5Screenshot4.png)

---

### Notes

**1. How many replicas does this Deployment maintain?**

The Deployment maintains two replicas (Pods) as specified by replicas: 2 in the Deployment manifest. Kubernetes continuously works to ensure that two NGINX Pods are running.

**2. What does `maxUnavailable: 0` mean during a rolling update?**

maxUnavailable: 0 means Kubernetes must not allow any of the desired replicas to become unavailable during a rolling update. It ensures that the existing Pods remain available while new Pods are created and become ready before old Pods are removed.

**3. Is a readiness probe configured in this baseline Deployment?**

No. A readiness probe is not explicitly configured in the baseline Deployment. Kubernetes uses its default readiness behavior, which generally considers a container ready when it is running. We will introduce an HTTP readiness probe in the next task to give Kubernetes a specific health check.

---

# Task 3 — Add a Readiness Probe

## Goal

Add an HTTP readiness probe so Kubernetes checks whether each NGINX container is ready to accept requests.

### Evidence

#### Screenshot 5 — Completed `01-nginx-deploy-readiness.yaml` manifest showing the readiness probe

![output ](screenshots/A5Screenshot5.png)

---

#### Screenshot 6 — Output of the successful rollout and ready Pods

![output ](screenshots/A5Screenshot6.png)

---

#### Screenshot 7 — Pod description showing readiness conditions and readiness probe details

![output ](screenshots/A5Screenshot7.png)

---

### Notes

**1. What path and port does the readiness probe check?**

The readiness probe sends an HTTP GET request to the root path / on port 80 of the NGINX container. It checks whether the NGINX web server can successfully respond to HTTP requests.

**2. What does `initialDelaySeconds: 2` do?**

It tells Kubernetes to wait for 2 seconds after the container starts before performing the first readiness probe. This gives the application a little time to initialize.

**3. What does `periodSeconds: 5` do?**

It tells Kubernetes to perform the readiness check every 5 seconds. This allows Kubernetes to regularly monitor whether the application is ready to receive traffic.

**4. What must happen before Kubernetes considers this Pod ready?**

The application must successfully respond to the HTTP GET request at / on port 80. The probe must receive a successful HTTP status code (200–399). Kubernetes then marks the Pod as Ready, allowing it to receive traffic through matching Services.

---

# Task 4 — Break and Restore Readiness

## Goal

Intentionally fail the readiness probe, observe the NotReady behavior, and then restore the working probe configuration.

### Evidence

#### Screenshot 8 — `02-nginx-readiness-broken.yaml` showing `/does-not-exist`

![output ](screenshots/A5Screenshot8.png)

---

#### Screenshot 9 — Output showing the rollout timeout or incomplete rollout

![output ](screenshots/A5Screenshot9.png)

---

#### Screenshot 10 — Pod details showing `Ready: False` or readiness-probe failure events

![output ](screenshots/A5Screenshot10.png)

---

#### Screenshot 11 — Output showing successful rollout and ready Pods after the fix

![output ](screenshots/A5Screenshot11.png)

---

### Notes

**1. Why did the readiness probe fail?**

The readiness probe failed because I intentionally changed the HTTP check path from / to /does-not-exist. Since NGINX did not have that resource, it returned an HTTP 404 (Not Found) response. Kubernetes interpreted this as a failed readiness check.

**2. What happened to the Pod readiness status?**

The affected Pod's readiness status changed to 0/1, meaning its container was running but it was not ready to receive traffic. The Pod remained in the Running state, but Kubernetes did not consider it Ready.

**3. Why did the rollout fail to complete?**

The rollout failed to complete because the new Pods could not pass their readiness probes. With maxUnavailable: 0, Kubernetes kept the existing healthy Pods available while waiting for the replacement Pods to become Ready. Since the new Pods remained NotReady, the Deployment could not complete the rolling update.

**4. How did you restore the Deployment successfully?**

I restored the Deployment by changing the readiness probe path from /does-not-exist back to / in the fixed YAML manifest. I applied the updated configuration using kubectl apply -f 03-nginx-readiness-fixed.yaml, then verified the rollout using kubectl rollout status deployment/nginx-deployment. Finally, I used kubectl get pods -l app=nginx to confirm that both Pods were 1/1 Ready and Running.

---

# Task 5 — See How Readiness Protects Rolling Updates

## Goal

Observe how readiness prevents a bad new Pod from replacing healthy Pods during a rolling update.

### Evidence

#### Screenshot 12 — Successful update command and rollout status

![output ](screenshots/A5Screenshot12.png)

---

#### Screenshot 13 — ReplicaSets and Pods after the successful rolling update

![output ](screenshots/A5Screenshot13.png)

---

#### Screenshot 14 — Completed `04-readiness-broken-patch.yaml`

![output ](screenshots/A5Screenshot14.png)

---

#### Screenshot 15 — Output showing the expected stalled rollout or timeout

![output ](screenshots/A5Screenshot15.png)

---

#### Screenshot 16 — Deployment or Pod output showing the effect of the broken readiness probe

![output ](screenshots/A5Screenshot16.png)

---

#### Screenshot 17 — Successful rollout status after restoring the fixed configuration

![output ](screenshots/A5Screenshot17.png)

---

### Notes

**1. What happened during the successful rolling update?**

During the successful rolling update, I changed the NGINX image from nginx:latest to nginx:1.27-alpine. Kubernetes created a new ReplicaSet and gradually started new Pods using the updated image. It waited for the new Pods to pass their readiness checks before scaling down the old ReplicaSet. The update completed successfully with two healthy Pods running.

**2. Why did Kubernetes create a new ReplicaSet?**

Kubernetes created a new ReplicaSet because changing the container image modified the Deployment's Pod template. A Deployment uses ReplicaSets to manage different versions of its Pods. The new ReplicaSet was responsible for creating and maintaining Pods with the updated configuration.

**3. Why were the new Pods unable to replace the existing healthy Pods after readiness was broken?**

The new Pods could not replace the existing healthy Pods because I changed the readiness probe path to /does-not-exist, which caused NGINX to return HTTP 404. Kubernetes marked the new Pod as NotReady and did not consider it available. Therefore, the rolling update could not proceed normally, and the existing healthy Pods remained running.

**4. How does `maxUnavailable: 0` protect availability during this rollout?**

maxUnavailable: 0 ensures that Kubernetes does not intentionally reduce the number of available Pods below the desired replica count during a rolling update. Since the Deployment requires two replicas, Kubernetes keeps the existing two healthy Pods available while waiting for the new Pod to pass its readiness check. This helps prevent application downtime when a new version is unhealthy.

---

# Task 6 — Share Your Readiness-Probe Learning on LinkedIn

## Goal

Share what you learned about Kubernetes readiness probes and how they protect rolling updates.

### Evidence

#### Screenshot 18 — Published LinkedIn post

![output ](screenshots/A5LinkedInPost.png)

#### Linkedin post link
https://lnkd.in/p/exbweNEC

---

# Submission Instructions

- Add all required screenshots numbered 1–18.
- Ensure your full name is visible in required screenshots.
- Use clear, readable screenshots showing the relevant manifest or output.
- Include the completed baseline and readiness-probe manifests in your repository.
- Answer all Notes questions for Tasks 1–5 in your own words.
- Include evidence of the intentional readiness failure and successful recovery.
- Do not expose tokens, passwords, kubeconfig files, account IDs, or other sensitive information.

---

# Completion Checklist

- [ ] Learning cluster confirmed and previous assignment resources removed where applicable
- [ ] Readiness-probe lab directory created (Screenshot 1)
- [ ] Baseline Deployment created successfully (Screenshot 2)
- [ ] Two baseline Pods running and successful rollout verified (Screenshot 3)
- [ ] Baseline Deployment details reviewed (Screenshot 4)
- [ ] Readiness probe added successfully (Screenshot 5)
- [ ] Successful readiness rollout verified (Screenshot 6)
- [ ] Pod readiness conditions and probe details inspected (Screenshot 7)
- [ ] Broken readiness configuration created (Screenshot 8)
- [ ] Stalled rollout or timeout observed (Screenshot 9)
- [ ] NotReady status or readiness-probe failure events captured (Screenshot 10)
- [ ] Working readiness configuration restored (Screenshot 11)
- [ ] Successful image update completed (Screenshot 12)
- [ ] ReplicaSets and Pods inspected after the update (Screenshot 13)
- [ ] Broken-readiness patch created (Screenshot 14)
- [ ] Stalled rollout observed after the patch (Screenshot 15)
- [ ] Effect of broken readiness captured (Screenshot 16)
- [ ] Final recovery completed (Screenshot 17)
- [ ] LinkedIn post published (Screenshot 18)
- [ ] Notes for Tasks 1–5 completed
- [ ] Required manifests included
- [ ] All screenshots are clear and readable
- [ ] No sensitive data exposed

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
