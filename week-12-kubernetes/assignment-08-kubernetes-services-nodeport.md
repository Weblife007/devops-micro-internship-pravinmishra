# Assignment 8 — Kubernetes Services (NodePort)

Part of the DevOps Micro Internship (DMI) with Agentic AI

---

## Purpose

Create a healthy NGINX Deployment, expose it through a NodePort Service, test access using a node IP and NodePort, and observe how the Service behaves when a backend Pod is replaced.

---

# Task 1 — Set Up Your Lab Directory

## Goal

Create and enter a dedicated directory for the NodePort Service lab.

### Evidence

#### Screenshot 1 — Terminal showing that you are working inside `~/k8s-labs/services/nodeport`

![output ](screenshots/A8Screenshot1.png)

### Notes

**1. What is the difference between ClusterIP and NodePort?**

ClusterIP exposes a Service using a stable internal IP address that is accessible within the Kubernetes cluster.

NodePort exposes a Service on a static port on each Kubernetes node, allowing external users to access the application using the node IP address and the assigned NodePort, provided the network permits access.

**2. What does a NodePort Service allow users to do?**

A NodePort Service allows users to access applications running inside a Kubernetes cluster from outside the cluster using a node's IP address and an assigned port.

It forwards incoming requests to the matching ready Pods without requiring a cloud-based LoadBalancer.
Do you like this personality?

---

# Task 2 — Create a Healthy NGINX Deployment

## Goal

Create a healthy NGINX Deployment that can act as the backend for the NodePort Service.

### Evidence

#### Screenshot 2 — Completed `00-nginx-deploy.yaml` manifest

![output ](screenshots/A8Screenshot2.png)

---

#### Screenshot 3 — Output showing successful rollout and two ready NGINX Pods

![output ](screenshots/A8Screenshot3.png)

### Notes

**1. Which label will the NodePort Service use to find the NGINX Pods?**

The NodePort Service will use the label app: nginx to identify and select the matching NGINX Pods.

**2. Why must the Pods be ready before they can receive Service traffic?**

Pods must be ready to ensure that the application is healthy and capable of handling incoming requests. Kubernetes uses readiness probes to prevent traffic from being sent to unhealthy or unready Pods.

**3. What port does the NGINX container listen on?**

The NGINX container listens on port 80 (HTTP).

---

# Task 3 — Create the NodePort Service

## Goal

Create a NodePort Service that exposes the NGINX application through a port on every cluster node.

### Evidence

#### Screenshot 4 — Completed `01-nginx-svc-nodeport.yaml` manifest

![output ](screenshots/A8Screenshot4.png)

---

#### Screenshot 5 — Output showing the NodePort Service and its endpoints or EndpointSlices

![output ](screenshots/A8Screenshot5.png)

### Notes

**1. What is the purpose of `type: NodePort`?**

The purpose of type: NodePort is to expose a Kubernetes Service through a static port on each cluster node. It allows users outside the cluster to access the application using the node IP address and assigned NodePort, provided the network permits access.

**2. What is the difference between `port`, `targetPort`, and `nodePort`?**

- port: The port on which the Kubernetes Service is exposed internally.
- targetPort: The port on which the application inside the container listens.
- nodePort: The port exposed on each Kubernetes node for external access.
In our configuration, both port and targetPort are set to 80, while Kubernetes automatically assigns the NodePort.

**3. What NodePort was assigned or selected in your environment?**

NodePort that was assigned is 30380

**4. Why do Service endpoints need ready Pods?**

Service endpoints need ready Pods to ensure that incoming requests are forwarded only to application instances that are prepared to handle traffic.

If a Pod fails its readiness probe, Kubernetes normally stops routing Service traffic to that Pod, helping maintain application reliability and availability.

---

# Task 4 — Find a Node IP and Test the NodePort

## Goal

Find a reachable node IP and access the NodePort Service.

### Evidence

#### Screenshot 6 — Output of `kubectl get nodes -o wide`

![output ](screenshots/A8Screenshot6.png)

---

#### Screenshot 7 — Output showing the `tester` Pod running

![output ](screenshots/A8Screenshot7.png)

---

#### Screenshot 8 — Successful NodePort response from the laptop or the `tester` Pod

If neither route is supported by your environment, include the failed request output and ready endpoint evidence, and explain the limitation in your Notes.

![output ](screenshots/A8Screenshot8.png)

### Notes

**1. Which node IP and NodePort did you test?**

I tested the Minikube node using its internal IP address and the NodePort assigned to the NGINX Service.
- Node IP: 192.168.49.2
- NodePort: 30380
Initially, I used the wrong IP address, which caused the connection to time out. After correcting the IP address, the NGINX application responded successfully.

**2. Was your laptop able to reach the NodePort directly? Explain your result.**

Yes. After using the correct node IP address and NodePort, I was able to access the NGINX application directly from my laptop.

Initially, the connection timed out because I was using the wrong IP address. Once I corrected the address, the NodePort successfully routed the request to the NGINX application.

**3. Why can external NodePort access behave differently in Minikube, kind, Docker Desktop, and cloud clusters?**

NodePort accessibility depends on how each Kubernetes environment handles networking.
- Minikube: The node may run inside a virtual machine or container, making direct access dependent on the networking driver.
- kind: Kubernetes nodes run inside Docker containers, so additional port mapping may be required.
- Docker Desktop: Kubernetes networking is managed by Docker Desktop, which may handle external access differently.
- Cloud clusters: Nodes run on cloud infrastructure, and external access depends on public IP addresses, security groups, firewall rules, and routing configuration.
Conclusion: Although NodePort exposes a Service on a port across Kubernetes nodes, external accessibility depends on the underlying infrastructure and network configuration.

---

# Task 5 — Optional: Test the Label-Selector Contract

## Goal

Break the Service selector, observe that usable endpoints disappear, and restore the correct selector.

Complete the Evidence and Notes below only if you attempted this optional task.

### Evidence

#### Screenshot 9 — `02-nginx-svc-selector-broken.yaml` showing the incorrect selector

![output ](screenshots/A8Screenshot9.png)

---

#### Screenshot 10 — Empty endpoints or EndpointSlice output after applying the broken selector

![output ](screenshots/A8Screenshot10.png)

---

#### Screenshot 11 — Restored endpoints or EndpointSlices after applying the original Service manifest

![output ](screenshots/A8Screenshot11.png)

### Notes

**1. Why did the Service endpoints become empty?**

The Service endpoints became empty because I changed the selector from app: nginx to app: does-not-match.

Since none of the NGINX Pods had the new label, Kubernetes could not find any matching backend Pods. The Pods were still running, but the Service could no longer route traffic to them.

**2. Why is NodePort only useful when matching ready Pods exist?**

NodePort exposes a Service on a port across the Kubernetes nodes. However, the Service needs matching, ready backend Pods to process incoming requests.

Without usable endpoints, the Service has nowhere to forward traffic, resulting in connection failures or timeouts.

**3. How did you restore the backend connectivity?**

I restored the original Service manifest using:
    <kubectl apply -f 01-nginx-svc-nodeport.yaml>


This changed the selector back to app: nginx, allowing Kubernetes to discover the NGINX Pods again.

I verified that the endpoints returned and repeated the NodePort request to confirm that connectivity was restored.
---

# Task 6 — Observe Resilience During Pod Churn

## Goal

Delete one NGINX Pod and observe its replacement while the Service continues routing traffic to available Pods.

### Evidence

#### Screenshot 12 — Output of the Pod deletion command

![output ](screenshots/A8Screenshot12.png)

---

#### Screenshot 13 — Output showing the replacement Pod and two running, ready Pods

![output ](screenshots/A8Screenshot13.png)

### Notes

**1. What happened after you deleted one Pod?**

After I deleted one of the NGINX Pods, Kubernetes terminated the selected Pod while the remaining healthy Pod continued running.

A replacement Pod was automatically created. Once the replacement became ready, the Deployment returned to its desired state of two running and ready Pods.

**2. Which Kubernetes resource created the replacement Pod?**

The ReplicaSet created the replacement Pod.

The ReplicaSet is managed by the Deployment and ensures that the desired number of Pod replicas is maintained. Since my Deployment was configured to run two replicas, the ReplicaSet automatically created another Pod when one was deleted.

**3. Why can the NodePort Service continue working during Pod churn?**

A NodePort Service can continue routing traffic during Pod churn because Kubernetes automatically updates the Service's EndpointSlices as Pods become unavailable or new Pods become ready.

The remaining healthy Pod can continue receiving traffic while the replacement Pod is being created. Once the replacement becomes ready, it is added to the available endpoints and can also receive traffic.

Note: During my test, direct NodePort access from WSL timed out, so I used the tester Pod to verify continued connectivity through the internal Service DNS.

---

# Task 7 — Share Your NodePort Learning on LinkedIn

## Goal

Share what you learned about NodePort Services, backend Pods, and network access in your Kubernetes environment.

### Evidence

#### Screenshot 14 — Published LinkedIn post about your NodePort Service lab

![output ](screenshots/A8LinkedInPost.png)

#### Linkedin post link

https://lnkd.in/p/eM6NJYCS

---

# Submission Instructions

- Include the completed YAML manifests created during the lab.
- Add all required screenshots: Screenshots 1–8 and 12–14.
- Include Screenshots 9–11 only if you attempted optional Task 5.
- Complete the Notes for Tasks 1–4 and Task 6.
- Complete Task 5 Notes only if you attempted that task.
- Use clear, readable screenshots showing the relevant commands and outputs.
- Ensure your full name is visible in the required screenshots.
- If NodePort access is restricted by your environment, include the failed request output, ready endpoint evidence, and an explanation.
- Do not expose passwords, access tokens, private keys, kubeconfig contents, or account IDs.

---

# Completion Checklist

- [ ] Created and entered `~/k8s-labs/services/nodeport` (Screenshot 1)
- [ ] Created and applied the NGINX Deployment manifest (Screenshot 2)
- [ ] Confirmed successful rollout and two ready NGINX Pods (Screenshot 3)
- [ ] Created the NodePort Service manifest (Screenshot 4)
- [ ] Verified the Service and its endpoints or EndpointSlices (Screenshot 5)
- [ ] Recorded the assigned or selected NodePort
- [ ] Identified a node IP (Screenshot 6)
- [ ] Confirmed that the `tester` Pod is running (Screenshot 7)
- [ ] Tested NodePort access, or documented the environment limitation with evidence (Screenshot 8)
- [ ] Optional: Tested and restored the Service selector (Screenshots 9–11)
- [ ] Deleted one NGINX Pod (Screenshot 12)
- [ ] Confirmed the replacement Pod and two running, ready Pods (Screenshot 13)
- [ ] Completed all required Notes
- [ ] Published the LinkedIn post (Screenshot 14)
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
