# DevOps and SRE interview questions

Questions from 78 DevOps and SRE interviews at 43 companies, grouped by topic, from junior to senior and production scenarios.

This repository is a free preview: 20 topics and 1,420 questions in the full guides. Each topic below shows sample questions. Read full answers, with a one-line answer, an analogy, the technical detail, a scenario and best practices, on the website.

**Free answers:** [store.omjaju.com/interview-questions](https://store.omjaju.com/interview-questions/)

**Complete guides (all answers):** [DevOps / SRE Interview Guide](https://store.omjaju.com/services/devops-interview-guide/)

## How to answer an interview question

Give the one-line answer first. Then go deeper when the interviewer asks: a real-world analogy, the technical detail, a production scenario and the best practice.

## Topics

| Topic | Questions | Junior | Mid | Senior | Scenarios |
|---|---|---|---|---|---|
| [Kubernetes](https://store.omjaju.com/interview-questions/kubernetes/) | 82 | 22 | 20 | 20 | 20 |
| [Docker](https://store.omjaju.com/interview-questions/docker/) | 80 | 23 | 20 | 18 | 19 |
| [Linux](https://store.omjaju.com/interview-questions/linux/) | 78 | 21 | 20 | 18 | 19 |
| [AWS](https://store.omjaju.com/interview-questions/aws/) | 74 | 20 | 20 | 18 | 16 |
| [Azure](https://store.omjaju.com/interview-questions/azure/) | 77 | 20 | 20 | 18 | 19 |
| [Terraform](https://store.omjaju.com/interview-questions/terraform/) | 73 | 20 | 20 | 17 | 16 |
| [CI/CD & GitHub Actions](https://store.omjaju.com/interview-questions/ci-cd-github-actions/) | 74 | 20 | 20 | 17 | 17 |
| [Jenkins](https://store.omjaju.com/interview-questions/jenkins/) | 66 | 23 | 19 | 11 | 13 |
| [ArgoCD](https://store.omjaju.com/interview-questions/argocd/) | 71 | 20 | 20 | 15 | 16 |
| [Ansible](https://store.omjaju.com/interview-questions/ansible/) | 69 | 20 | 19 | 14 | 16 |
| [Git](https://store.omjaju.com/interview-questions/git/) | 69 | 20 | 20 | 16 | 13 |
| [Networking](https://store.omjaju.com/interview-questions/networking/) | 68 | 20 | 20 | 14 | 14 |
| [Python](https://store.omjaju.com/interview-questions/python/) | 71 | 20 | 20 | 15 | 16 |
| [SRE](https://store.omjaju.com/interview-questions/sre/) | 73 | 20 | 19 | 16 | 18 |
| [Observability](https://store.omjaju.com/interview-questions/observability/) | 72 | 20 | 20 | 17 | 15 |
| [GCP](https://store.omjaju.com/interview-questions/gcp/) | 68 | 20 | 20 | 15 | 13 |
| [GitLab CI/CD](https://store.omjaju.com/interview-questions/gitlab-ci-cd/) | 70 | 21 | 19 | 15 | 15 |
| [OpenShift](https://store.omjaju.com/interview-questions/openshift/) | 54 | 21 | 14 | 9 | 10 |
| [Shell Scripting](https://store.omjaju.com/interview-questions/shell-scripting/) | 66 | 20 | 18 | 12 | 16 |
| [AI + DevOps](https://store.omjaju.com/interview-questions/ai-devops/) | 65 | 20 | 20 | 13 | 12 |

## Kubernetes interview questions

[Read free Kubernetes answers](https://store.omjaju.com/interview-questions/kubernetes/)

**Junior**

- What is Kubernetes and why do we need it?
- What are Pods, and why doesn't Kubernetes schedule containers directly?
- What is the difference between a Deployment, a ReplicaSet, and a Pod?

**Mid-level**

- How do resource requests and limits actually affect scheduling and runtime behavior?
- How does the Horizontal Pod Autoscaler (HPA) work end-to-end?
- What is a PodDisruptionBudget and why does it matter during maintenance?

**Senior**

- How would you design a multi-cluster strategy, and what are the tradeoffs between active-active and active-passive approaches?
- How do you approach etcd backup and restore strategy for a production cluster at scale?
- How would you design pod security standards and admission control for a multi-tenant cluster?

**Production scenarios**

- A Pod is stuck in CrashLoopBackOff. Walk through your debugging process.
- A Deployment's Pods are all stuck in Pending and never get scheduled. How do you investigate?
- Users report intermittent DNS resolution failures for a service from within the cluster. How do you troubleshoot?

## Docker interview questions

[Read free Docker answers](https://store.omjaju.com/interview-questions/docker/)

**Junior**

- What is Docker and why do we use it?
- What is the difference between a Docker image and a Docker container?
- What is a Dockerfile and what does it actually do?

**Mid-level**

- What is a multi-stage build, and why would you use one?
- How does Docker's build cache actually decide when to reuse a layer versus rebuild it?
- What are the different Docker network modes, and when would you use each?

**Senior**

- How would you design a container security hardening strategy at an organizational level, beyond just running as non-root?
- How would you design supply chain security for container images across an entire organization?
- How would you design a CI pipeline for building Docker images at scale, across many teams and repositories?

**Production scenarios**

- A container exits immediately after starting, even though the image builds fine. How do you troubleshoot it?
- Your machine says 'no space left on device' even though you haven't installed much. What's usually causing this with Docker, and how do you fix it?
- A container can't reach the internet, even though the host machine itself has a working internet connection. How do you debug it?

## Linux interview questions

[Read free Linux answers](https://store.omjaju.com/interview-questions/linux/)

**Junior**

- What is Linux, and why is it so widely used for servers and DevOps work?
- What is the Linux file system hierarchy, and what do folders like /etc, /var, and /home actually store?
- What is a shell, and what's the difference between a shell and a terminal?

**Mid-level**

- How does systemd manage services, and how do you check why a service failed to start?
- How do cron jobs work, and what are some common reasons a cron job silently doesn't run?
- What are setuid, setgid, and the sticky bit, and when would you actually encounter them?

**Senior**

- How would you approach kernel tuning (sysctl settings) for a production server under heavy load?
- How would you design a centralized logging strategy for a large fleet of Linux servers?
- What are Linux namespaces and cgroups, and how do they relate to what makes containers possible?

**Production scenarios**

- A server is running out of disk space, and you need to quickly find what's actually taking up all the room. Walk through your approach.
- A server's load average is unusually high, but you're not sure if it's actually a real problem. How do you investigate?
- You notice a growing number of zombie or defunct processes on a server. What causes this, and is it actually a problem?

## AWS interview questions

[Read free AWS answers](https://store.omjaju.com/interview-questions/aws/)

**Junior**

- What is AWS, and what does it actually mean to say it offers services across IaaS, PaaS, and SaaS?
- What are AWS regions and availability zones, and why does the distinction actually matter?
- What is EC2, and what are the basic decisions you make when launching an instance?

**Mid-level**

- How is an IAM policy actually structured, and what do the key fields like Effect, Action, and Resource actually mean?
- What is VPC peering, and what are its actual limitations compared to something like a Transit Gateway?
- What's the difference between a NAT Gateway and an Internet Gateway?

**Senior**

- What is the AWS Well-Architected Framework, and how would you actually use it in practice?
- How would you design a multi-account strategy (a 'landing zone') for a large organization adopting AWS at scale?
- What are IAM permission boundaries, and how are they different from Service Control Policies?

**Production scenarios**

- You can't SSH into an EC2 instance that was working fine before. How do you troubleshoot it?
- An application suddenly gets 'access denied' trying to read from an S3 bucket that was working fine before. What do you check?
- A Lambda function experiences a noticeable delay on its first invocation after being idle, but responds quickly afterward. How do you address this?

## Azure interview questions

[Read free Azure answers](https://store.omjaju.com/interview-questions/azure/)

**Junior**

- What is Azure, and what's the difference between IaaS, PaaS, and SaaS?
- What are Azure regions and availability zones, and why do they matter?
- What is a resource group, and why does Azure organize everything around them?

**Mid-level**

- What is VNet peering, and how is it different from connecting networks with a VPN Gateway?
- What's the difference between a Network Security Group and Azure Firewall?
- What are the different Azure Storage redundancy options, like LRS, ZRS, and GRS, and how do you choose between them?

**Senior**

- How would you design a landing zone for a large organization adopting Azure at scale?
- How would you design a hub-and-spoke network topology for a large Azure environment, and why is it commonly preferred over a flat network?
- How would you approach cost optimization for Azure at an organizational scale, beyond just resizing individual resources?

**Production scenarios**

- You can't RDP or SSH into an Azure virtual machine that was working fine before. How do you troubleshoot it?
- A Network Security Group change unexpectedly blocks traffic that was previously working fine. How do you identify exactly what changed and fix it?
- An application suddenly gets 'access denied' trying to read from a storage account that was working fine before. What do you check?

## Terraform interview questions

[Read free Terraform answers](https://store.omjaju.com/interview-questions/terraform/)

**Junior**

- What is Terraform, and what problem does Infrastructure as Code actually solve?
- What is a Terraform provider, and why does almost every Terraform configuration start by declaring one?
- What is a resource block in Terraform, and how does it actually describe something you want created?

**Mid-level**

- What is a remote state backend, and why does almost every real team use one instead of local state?
- What is state locking, and what problem does it actually prevent?
- How do you create a reusable Terraform module, and what should typically go inside one?

**Senior**

- How would you design a module architecture strategy for a large organization with many teams using Terraform?
- How would you approach securing access to Terraform state files at an organizational scale?
- How would you use policy as code (like Sentinel or OPA) to enforce organizational rules across Terraform configurations?

**Production scenarios**

- You run terraform apply and it hangs, reporting the state is locked, even though you're not aware of anyone else currently running an apply. How do you investigate and resolve it?
- A terraform plan shows unexpected changes to a resource you're confident you haven't actually touched. How do you investigate?
- You accidentally run terraform apply against production while intending to target staging. What do you do, and how do you prevent this from happening again?

## CI/CD & GitHub Actions interview questions

[Read free CI/CD & GitHub Actions answers](https://store.omjaju.com/interview-questions/ci-cd-github-actions/)

**Junior**

- What is CI/CD, and why do teams rely on it instead of deploying manually?
- What is GitHub Actions, and how does it fit into GitHub as a whole?
- What does a basic GitHub Actions workflow file look like, and where does it actually live?

**Mid-level**

- How do you make one job wait for another job to complete using needs, and why would you want to?
- What is a reusable workflow in GitHub Actions, and what problem does it solve?
- What is a composite action, and how is it different from a reusable workflow?

**Senior**

- How would you design CI/CD architecture and governance for a large organization with many teams and repositories?
- How would you design a strategy for governing and vetting third-party GitHub Actions across an entire organization?
- How would you design an autoscaling self-hosted runner infrastructure to handle variable CI workload at scale?

**Production scenarios**

- A workflow unexpectedly runs on a branch you didn't intend it to trigger on. How do you investigate and fix it?
- A secret you know is configured correctly isn't available inside a workflow run triggered by a pull request from a fork. Why, and how do you handle it?
- A workflow appears to succeed, but you later discover it deployed using stale, outdated cached dependencies instead of the actual latest ones. How do you investigate and fix it?

## Jenkins interview questions

[Read free Jenkins answers](https://store.omjaju.com/interview-questions/jenkins/)

**Junior**

- What is Jenkins, and what problem does it solve?
- What is the difference between a Freestyle project and a Pipeline in Jenkins?
- What is a Jenkinsfile, and what are the two syntax styles it can use?

**Mid-level**

- How does Jenkins' distributed build architecture handle load balancing across multiple agents?
- How would you design a Jenkins setup using the Kubernetes plugin for dynamic agent provisioning, and why choose it over static agents?
- How does Jenkins Configuration as Code (JCasC) change how you manage a Jenkins instance, and what problem does it solve?

**Senior**

- How would you design a Jenkins platform strategy for an organization with 100+ teams, balancing team autonomy with centralized governance?
- How do you architect Jenkins for high availability, and what are the real trade-offs versus a single-controller setup?
- How would you approach a security incident where a Jenkins controller was found to be compromised, given that it likely holds credentials for many downstream systems?

**Production scenarios**

- A Jenkins pipeline that was working fine suddenly fails every run with 'no space left on device' on a specific agent. Walk through your troubleshooting steps.
- A Jenkins job has been stuck in the build queue for over 30 minutes, showing 'waiting for next available executor.' How do you investigate?
- After a Jenkins plugin update, several previously-working pipelines fail with cryptic Groovy errors referencing methods that used to work. What's your investigation process?

## ArgoCD interview questions

[Read free ArgoCD answers](https://store.omjaju.com/interview-questions/argocd/)

**Junior**

- What is ArgoCD, and what is GitOps, the broader concept it's built around?
- What's the practical difference between a push-based and a pull-based deployment model?
- What is an Application in ArgoCD, and what are its main required pieces?

**Mid-level**

- What is an ApplicationSet, and what specific problem does it solve compared to the basic App of Apps pattern?
- What are sync hooks, and how do PreSync, Sync, and PostSync hooks actually differ from each other?
- What are some commonly used sync options in ArgoCD, beyond just Prune and SelfHeal?

**Senior**

- How would you design ArgoCD architecture for a large organization managing many teams and many clusters?
- How would you design a repository structure for GitOps at scale — mono-repo versus multiple separate repositories?
- How would you set up ArgoCD itself for high availability, so a failure of the ArgoCD instance doesn't affect your ability to actually manage deployments?

**Production scenarios**

- An Application stays stuck showing OutOfSync indefinitely, even though the live resources actually appear to match your Git manifests exactly. How do you investigate?
- An Application shows as Healthy, but users report the actual application itself is genuinely broken. How do you reconcile this apparent contradiction?
- A sync fails because a PreSync hook — like a database migration Job — itself fails. How do you troubleshoot it?

## Ansible interview questions

[Read free Ansible answers](https://store.omjaju.com/interview-questions/ansible/)

**Junior**

- What is Ansible, and what problem does configuration management actually solve?
- Why is Ansible described as agentless, and what does that actually mean in practice?
- What is an inventory in Ansible, and what does a basic one actually look like?

**Mid-level**

- What is a dynamic inventory, and why would a team actually need one instead of a simple static file?
- How does Ansible's variable precedence actually work, and why does it matter when the exact same variable is defined in more than one place?
- How do conditionals work in Ansible using the when clause, and what's a common practical use for one?

**Senior**

- How would you design a role and repository structure for Ansible at a large organization with many teams and many different environments?
- How would you scale Ansible to reliably manage thousands of hosts, beyond just increasing the fork count?
- How would you design a secrets management strategy for Ansible at an organizational scale, beyond just using Ansible Vault for a single project?

**Production scenarios**

- Running the exact same playbook twice produces a genuinely different result the second time, even though nothing about the actual target hosts should have changed. How do you investigate?
- A playbook run fails to connect to a large number of hosts at once with SSH-related errors, though these hosts were reachable just yesterday. How do you troubleshoot it?
- A handler you expected to run after a configuration change genuinely never actually fires. How do you debug it?

## Git interview questions

[Read free Git answers](https://store.omjaju.com/interview-questions/git/)

**Junior**

- What is Git, and what problem does version control actually solve?
- What is a Git repository, and what's actually inside one?
- What's the difference between git init and git clone?

**Mid-level**

- What's the practical difference between rebasing and merging, and when would you actually choose one over the other?
- What is interactive rebase, and what can you actually do with it?
- What does git cherry-pick actually do, and what's a genuine practical use for it?

**Senior**

- How would you design a branching strategy for a large team with many developers working simultaneously?
- How would you decide between a monorepo and multiple separate repositories for a large organization?
- How would you manage Git at scale for a repository that's grown genuinely very large, with a long history and many large files?

**Production scenarios**

- You accidentally committed a sensitive file (like an API key) and haven't pushed yet. How do you fix it before it ever reaches the remote?
- You've already pushed a commit containing a sensitive secret to a shared remote. How do you respond?
- You're resolving a merge conflict, but the conflict markers themselves seem to be causing further confusion in the file. How do you make sure you've actually resolved it correctly?

## Networking interview questions

[Read free Networking answers](https://store.omjaju.com/interview-questions/networking/)

**Junior**

- What is TCP/IP, and why is it described as the foundation almost everything else on the internet is actually built on?
- What is the OSI model, and why is it still commonly referenced even though real systems don't strictly follow it layer by layer?
- What is an IP address, and what's the difference between a public and a private one?

**Mid-level**

- What is the TCP three-way handshake, and why does a connection actually need this specific process before any real data is sent?
- What are the common HTTP methods, and what's the actual conventional difference between PUT and PATCH?
- What's the practical difference between HTTP/1.1, HTTP/2, and HTTP/3?

**Senior**

- How would you design network architecture for a microservices application with many internal services communicating with each other?
- What is a service mesh, at a working level of understanding, and what specific problems does it actually solve?
- How would you design networking for an application spanning multiple geographic regions, considering the real latency between them?

**Production scenarios**

- A user can't reach your website, but the server itself appears to be running completely fine. How do you troubleshoot it?
- DNS resolution works intermittently — sometimes a domain resolves correctly, and sometimes it fails entirely. How do you investigate?
- A load balancer's health check keeps marking a genuinely healthy server as unhealthy, repeatedly removing it from rotation. How do you troubleshoot it?

## Python interview questions

[Read free Python answers](https://store.omjaju.com/interview-questions/python/)

**Junior**

- Why is Python such a common language choice for DevOps and automation work?
- What are the core data types in Python — lists, tuples, dictionaries, and sets — and when would you use each one?
- What's the practical difference between a mutable and an immutable object in Python, and why does it actually matter?

**Mid-level**

- What's the difference between a shallow copy and a deep copy in Python, and when does the difference actually matter?
- What is a generator in Python, and why would you use one instead of just returning a full list?
- What is a context manager, and how does the with statement actually relate to it?

**Senior**

- How would you design a proper internal CLI tool used by many engineers across an organization, rather than a quick, personal script?
- How would you structure a large Python automation codebase used by multiple teams, to keep it maintainable as it grows?
- How would you design a robust retry strategy for a script that regularly calls external cloud or network APIs, which can occasionally fail transiently?

**Production scenarios**

- A script works perfectly on your own machine but fails when run in a CI pipeline. How do you troubleshoot it?
- An infrastructure automation script gets accidentally run twice, and it creates duplicate resources instead of safely detecting they already exist. How do you fix this going forward?
- A script calling a cloud provider's API starts failing with rate limit errors under increased usage. How do you fix it?

## SRE interview questions

[Read free SRE answers](https://store.omjaju.com/interview-questions/sre/)

**Junior**

- What is Site Reliability Engineering, and how is it actually different from traditional system administration?
- What's the practical difference between SRE and DevOps as terms?
- What is an SLI, and why does it matter that it's measured from something the user actually experiences?

**Mid-level**

- How do you actually calculate error budget burn rate, and why does it matter more than just checking whether the SLO is currently being met?
- How would you actually go about designing an SLO for a brand new service that has no historical performance data yet?
- What do incident severity levels (like SEV1, SEV2, SEV3) actually mean, and why does having a clear definition for each level matter?

**Senior**

- How would you approach building an SRE practice from scratch in an organization that's never had one before?
- How would you design an error budget policy that actually has teeth, rather than just being a number nobody references in real decisions?
- How would you design an incident management process for a large organization with many teams, ensuring consistency without becoming overly bureaucratic?

**Production scenarios**

- The exact same root cause keeps showing up in multiple postmortems, but it never actually gets fixed. How do you address this?
- Your on-call team is showing clear signs of burnout, but incident volume hasn't obviously changed. What might actually be going on, and how do you investigate?
- You review old postmortems and find that most of the action items were never actually completed. How do you fix this going forward?

## Observability interview questions

[Read free Observability answers](https://store.omjaju.com/interview-questions/observability/)

**Junior**

- What is observability, and how is it actually different from monitoring?
- What are the three pillars of observability — metrics, logs, and traces — and what does each one actually tell you?
- What is Prometheus, and what specific role does it play in a typical monitoring setup?

**Mid-level**

- What's the practical difference between rate(), irate(), and increase() in PromQL, and when would you use each?
- What is cardinality in the context of Prometheus, and why can high cardinality genuinely become a serious problem?
- What is Alertmanager, and how does it actually relate to the alerts Prometheus itself defines?

**Senior**

- How would you design an observability strategy for a large microservices architecture with many independently deployed services?
- How would you design a highly available, scalable Prometheus architecture for a company running at genuinely significant scale?
- How would you approach designing SLOs and error budgets for a company adopting SRE practices for the very first time?

**Production scenarios**

- Prometheus's memory usage suddenly spikes and it eventually crashes with an out-of-memory error. How do you investigate?
- An alert fires and shows as resolved in Alertmanager's own history, but nobody actually received a notification or a page for it. How do you troubleshoot it?
- A Grafana dashboard panel shows 'No data' even though you're confident the underlying metric is currently actually being collected. How do you debug it?

## GCP interview questions

[Read free GCP answers](https://store.omjaju.com/interview-questions/gcp/)

**Junior**

- What is GCP, and what are its main service categories at a high level?
- What is a GCP project, and why is it the fundamental organizing unit for almost everything in GCP?
- What is Compute Engine, and what are the basic decisions you make when creating a virtual machine instance?

**Mid-level**

- What is GKE, and how does it actually relate to standard, open-source Kubernetes?
- What is a managed instance group, and how does it actually provide autoscaling for Compute Engine?
- How would you decide between Cloud Functions, Cloud Run, and App Engine for deploying an application?

**Senior**

- How would you design a multi-project GCP architecture (a landing zone equivalent) for a large organization?
- What's the difference between GKE Autopilot and GKE Standard, and how would you decide between them?
- How would you design for high availability across zones and regions in GCP?

**Production scenarios**

- You can't SSH into a Compute Engine instance that was working fine before. How do you troubleshoot it?
- An application suddenly gets 'access denied' trying to read from a Cloud Storage bucket that was working fine before. What do you check?
- A GKE Pod is stuck in Pending state and never actually gets scheduled. How do you troubleshoot it?

## GitLab CI/CD interview questions

[Read free GitLab CI/CD answers](https://store.omjaju.com/interview-questions/gitlab-ci-cd/)

**Junior**

- What is GitLab CI/CD, and what is a .gitlab-ci.yml file?
- What are stages and jobs in a GitLab pipeline?
- What is a GitLab Runner?

**Mid-level**

- How does GitLab CI/CD caching actually work under the hood, and why does a cache sometimes not get used even when you expect it to?
- How do parent-child pipelines work, and when would you use them over a single monolithic pipeline?
- How do you implement a canary deployment strategy using GitLab CI/CD?

**Senior**

- How would you design a CI/CD platform strategy for an organization with 50+ teams on GitLab, balancing autonomy with governance?
- How do you architect CI/CD for a compliance-heavy environment (e.g. finance, healthcare) using GitLab, where every production deployment needs a full audit trail?
- How would you design a rollback strategy for a GitLab CI/CD pipeline deploying to production Kubernetes, where a bad deploy needs to be reverted within minutes?

**Production scenarios**

- A production deploy job suddenly starts failing with 'permission denied' errors, but nothing in the pipeline configuration changed. Walk through your troubleshooting steps.
- Your pipeline was working fine yesterday, but today every job fails immediately with a YAML syntax error, even though nobody touched .gitlab-ci.yml. What's going on?
- A critical deploy job that was working fine starts hanging indefinitely with no output, eventually timing out after an hour. How do you investigate?

## OpenShift interview questions

[Read free OpenShift answers](https://store.omjaju.com/interview-questions/openshift/)

**Junior**

- What is OpenShift, and how is it different from plain Kubernetes?
- What is a Route in OpenShift, and how is it different from a Kubernetes Ingress?
- What is a Project in OpenShift, and how does it relate to a Kubernetes Namespace?

**Mid-level**

- How would you design a multi-tenant OpenShift cluster shared by multiple teams, using Projects and quotas effectively?
- How does OpenShift's approach to routing and TLS termination (via Routes) compare to using a full Kubernetes Ingress controller, in terms of operational trade-offs?
- How would you troubleshoot a Pod that's stuck in a CrashLoopBackOff state specifically due to an OpenShift SCC restriction, versus an application-level bug?

**Senior**

- How would you design an OpenShift platform strategy for a large enterprise with dozens of teams, balancing self-service developer experience with centralized security and compliance requirements?
- How do you evaluate the trade-off between OpenShift's stronger default security posture and opinionated tooling versus the flexibility of a more minimal, vanilla Kubernetes distribution for a new enterprise platform decision?
- How would you architect disaster recovery for a critical OpenShift-based application, accounting for both the application layer and OpenShift-specific platform components (like BuildConfigs, ImageStreams, and Routes)?

**Production scenarios**

- A Pod fails to start with a 'container has runAsNonRoot and image has non-numeric user' error immediately after deploying to a new OpenShift cluster, though it worked fine before. Walk through your troubleshooting steps.
- An application's Route suddenly stops working, returning a 503 error, even though the underlying Pods appear healthy and running. How do you investigate?
- A BuildConfig that was working fine suddenly starts failing with an image pull error during the build process, and nobody changed the BuildConfig itself. What would you investigate?

## Shell Scripting interview questions

[Read free Shell Scripting answers](https://store.omjaju.com/interview-questions/shell-scripting/)

**Junior**

- What is a shell script, and why do DevOps engineers still write them?
- What is the shebang line, and what happens if you leave it out?
- What is the difference between sh, bash, and dash?

**Mid-level**

- What does set -euo pipefail do, and what are its limits?
- How does trap work, and what do you use it for?
- How do you parse options like -f and --verbose properly?

**Senior**

- How do you decide between bash, Python, and a tool like Ansible or Terraform?
- How would you set coding standards for shell scripts across many teams?
- How do you test shell scripts properly?

**Production scenarios**

- A backup script runs fine by hand but produces nothing when cron runs it. How do you troubleshoot it?
- A script has set -e, but a failed step did not stop it and bad data reached production. Why?
- A cleanup script deleted far more than it should have. The line was rm -rf "$DIR/"*. What happened, and how do you prevent it?

## AI + DevOps interview questions

[Read free AI + DevOps answers](https://store.omjaju.com/interview-questions/ai-devops/)

**Junior**

- What is an LLM inference server, and why can't you just run a model with a simple Python script in production?
- What is the difference between running an LLM on a GPU versus a CPU, and why does it matter so much for production?
- What is model quantization, and what trade-off does it involve?

**Mid-level**

- How does continuous batching in inference servers like vLLM actually improve throughput compared to naive batching?
- How would you design an autoscaling strategy for GPU-based LLM inference on Kubernetes, given that GPU nodes are expensive and slow to provision?
- How do you design a cost-effective model routing strategy across multiple LLMs of different sizes and prices?

**Senior**

- How would you architect a multi-region LLM serving strategy for a global application, given GPU availability constraints and data residency requirements?
- How would you design cost governance for an organization where dozens of teams are independently building LLM-powered features with wildly inconsistent cost efficiency?
- How do you approach security and compliance auditing for an LLM system that has tool-calling/function-calling capability to interact with internal systems?

**Production scenarios**

- Your GPU infrastructure costs spiked 5x overnight with no corresponding increase in user traffic. Walk through your investigation steps.
- Your production LLM API integration suddenly starts returning garbled, nonsensical responses for a subset of requests. How do you investigate?
- Your RAG-based support chatbot keeps giving customers outdated information, even though the underlying documentation was updated weeks ago. How do you debug this?

## Free troubleshooting scenarios

- [Production troubleshooting scenarios with full answers](https://store.omjaju.com/free-devops-interview-questions/)
- [How to prepare for a DevOps/SRE interview](https://store.omjaju.com/devops-interview-preparation/)
- [What 78 interviews asked](https://store.omjaju.com/blog/78-devops-sre-interviews/)

## Author

Om Jaju, Site Reliability Engineer (ex-Morgan Stanley). [omjaju.com](https://omjaju.com/) · [LinkedIn](https://www.linkedin.com/in/omjaju/)
