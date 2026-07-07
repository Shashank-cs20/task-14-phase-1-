1. Define the promotion path and gates per stage

feature branch
     ↓ (PR opened)
     ↓ gate: CI passes (build + test + lint)
     ↓ gate: 1 PR approval
main branch
     ↓ (merge triggers auto-deploy)
     ↓ gate: smoke check passes
   DEV
     ↓ (manual or scheduled promotion)
     ↓ gate: smoke + integration checks pass
STAGING
     ↓ (manual approval — human sign-off)
     ↓ gate: smoke + canary health check passes
  PROD

yaml 
 .github/workflows/deploy.yml
name: Deploy Pipeline

on:
  push:
    branches: [main]

jobs:
  deploy-dev:
    environment: dev          # GitHub Environment - no approval gate
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to dev
        run: ./scripts/deploy.sh dev ${{ github.sha }}

  deploy-staging:
    needs: deploy-dev
    environment: staging      # GitHub Environment - can add reviewers here
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to staging
        run: ./scripts/deploy.sh staging ${{ github.sha }}

  deploy-prod:
    needs: deploy-staging
    environment: production   # GitHub Environment - required reviewers = manual gate
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to prod
        run: ./scripts/deploy.sh prod ${{ github.sha }}

2. Add automated smoke/health checks after each deploy

smoke-check-dev:
    needs: deploy-dev
    runs-on: ubuntu-latest
    steps:
      - name: Wait for service to be ready
        run: sleep 10

      - name: Health check
        run: |
          response=$(curl -s -o /dev/null -w "%{http_code}" \
            https://dev.placemux.com/health)
          if [ "$response" != "200" ]; then
            echo "Smoke check FAILED — got HTTP $response"
            exit 1
          fi
          echo "Smoke check passed — HTTP $response"

      - name: Verify version matches commit
        run: |
          deployed=$(curl -s https://dev.placemux.com/version | jq -r '.sha')
          if [ "$deployed" != "${{ github.sha }}" ]; then
            echo "Wrong version running — expected ${{ github.sha }}, got $deployed"
            exit 1
          fi

3. Use canary or blue-green for the prod step

BLUE  = currently live (v1)
GREEN = new version   (v2)

1. Deploy v2 to GREEN (currently receives no traffic)
2. Run smoke checks on GREEN directly
3. Switch load balancer: 100% traffic → GREEN
4. BLUE stays warm as instant rollback target
5. After confidence period → decommission BLUE
Deploy v2 alongside v1:
  Step 1: 5% traffic → v2,  95% → v1   (watch error rates)
  Step 2: 25% traffic → v2, 75% → v1   (still healthy?)
  Step 3: 100% traffic → v2            (full rollout)

Kubernetes implementation (canary via replicas):
yaml 
 v1 deployment — 9 replicas = 90% traffic
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-v1
spec:
  replicas: 9

---
 v2 deployment — 1 replica = 10% traffic (canary)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-v2
spec:
  replicas: 1
Scale v2 up / v1 down as confidence grows:
kubectl scale deployment my-app-v2 --replicas=5   # 50/50
kubectl scale deployment my-app-v2 --replicas=10  # 100% v2
kubectl scale deployment my-app-v1 --replicas=0   # v1 idle (rollback ready)

4. Wire automated rollback on failed verification

deploy-and-verify-prod:
    needs: deploy-staging
    environment: production
    runs-on: ubuntu-latest
    steps:
      - name: Record previous version
        id: previous
        run: |
          prev=$(kubectl get deployment my-app \
            -o jsonpath='{.spec.template.spec.containers[0].image}')
          echo "image=$prev" >> $GITHUB_OUTPUT

      - name: Deploy new version
        run: |
          kubectl set image deployment/my-app \
            my-app=yourusername/my-app:${{ github.sha }}
          kubectl rollout status deployment/my-app --timeout=120s

      - name: Smoke check
        id: smoke
        run: |
          response=$(curl -s -o /dev/null -w "%{http_code}" \
            https://prod.placemux.com/health)
          echo "status=$response" >> $GITHUB_OUTPUT
          [ "$response" = "200" ]
        continue-on-error: true    # don't fail here — let rollback step handle it

      - name: Rollback on failure
        if: steps.smoke.outputs.status != '200'
        run: |
          echo "Smoke check failed — rolling back to ${{ steps.previous.outputs.image }}"
          kubectl set image deployment/my-app \
            my-app=${{ steps.previous.outputs.image }}
          kubectl rollout status deployment/my-app
          echo "Rollback complete"
          exit 1    # fail the pipeline so the failure is visible

Publish build outputs to a registry with clear versions. 2. Use immutable, traceable tags (not just 'latest'). 3. Promote the same artifact across environments. 4. Set retention to keep rollback targets. 5. Verify you can pull and run a prior version. 6. Document the artifact/versioning scheme.

Synthesized artifact versioning and environment promotion strategies
Synthesized artifact versioning and environment promotion strategies
This step is about artifact management — making sure every build you produce is uniquely identified, traceable back to a commit, promotable across environments, and rollback-able when something goes wrong. Let's go through it.

1. Publish build outputs to a registry with clear versions
Your CI pipeline (from the last step) already builds the image — now extend it to push that image to a registry automatically on every successful build.

Add a publish job to your ci.yml:

yaml
  publish:
    runs-on: ubuntu-latest
    needs: test              # only publish if tests pass
    if: github.ref == 'refs/heads/main'   # only publish from main
    steps:
      - uses: actions/checkout@v4

      - name: Log in to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          push: true
          tags: yourusername/my-app:${{ github.sha }}
This means every merge to main that passes tests automatically produces a published, versioned artifact. No manual docker push needed.

2. Use immutable, traceable tags (not just 'latest')
latest is the most dangerous tag in Docker — it silently moves every time you push, meaning:

You can never be sure what version is actually running
Rollback becomes guesswork
Two environments pulling latest at different times may get different code
Instead, tag with things that are immutable and meaningful:

yaml
      - name: Generate tags
        id: tags
        run: |
          echo "sha=$(git rev-parse --short HEAD)" >> $GITHUB_OUTPUT
          echo "date=$(date +'%Y%m%d')" >> $GITHUB_OUTPUT

      - name: Build and push with multiple tags
        uses: docker/build-push-action@v5
        with:
          push: true
          tags: |
            yourusername/my-app:${{ github.sha }}
            yourusername/my-app:${{ steps.tags.outputs.date }}-${{ steps.tags.outputs.sha }}
This gives you tags like:

yourusername/my-app:a1b2c3d          ← full commit SHA (most precise)
yourusername/my-app:20240702-a1b2c3d ← date + SHA (human-readable + precise)
Every tag permanently points to exactly one build, forever. That's what "immutable" means here.

3. Promote the same artifact across environments
The golden rule: build the image once, run it everywhere. Never rebuild the same code for staging/prod — promote the exact image that passed in dev/CI.

dev/CI  →  build + test image:a1b2c3d
              ↓  (passed)
staging →  pull + run image:a1b2c3d  (same binary, new config)
              ↓  (approved)
prod    →  pull + run image:a1b2c3d  (same binary, new config)
In practice, promotion means updating an environment's config to point to the new tag — not rebuilding:

bash
 Staging deploy — just change the image tag, not the code
kubectl set image deployment/my-app my-app=yourusername/my-app:a1b2c3d -n staging

 After staging approval, promote same tag to prod
kubectl set image deployment/my-app my-app=yourusername/my-app:a1b2c3d -n prod
Environment-specific differences (DB URLs, API keys) are handled via Kubernetes secrets/configmaps or .env files — not by building a different image. The image itself is identical.

4. Set retention to keep rollback targets
You don't want to keep every image forever (storage costs), but you also don't want to delete the last 3 versions right before you need to rollback to one.

Simple retention policy to document and implement:

markdown
- Keep last 10 images by commit SHA
- Keep any image tagged as a release (v1.0.0, v1.1.0, etc.) indefinitely
- Delete untagged/dangling images automatically after 7 days
On Docker Hub, set this under repository settings. On AWS ECR:

json
{
  "rules": [{
    "rulePriority": 1,
    "description": "Keep last 10 images",
    "selection": {
      "tagStatus": "tagged",
      "countType": "imageCountMoreThan",
      "countNumber": 10
    },
    "action": { "type": "expire" }
  }]
}
On GCP Artifact Registry:

bash
gcloud artifacts repositories set-cleanup-policies my-repo \
  --policy='{"keepCount": {"keepCount": 10}}'
5. Verify you can pull and run a prior version
This is the rollback test — and like the backup restore test from earlier, you must actually run it, not just assume it would work.

bash
 Simulate: something is broken in latest deploy
 Find the previous known-good commit SHA from git log
git log --oneline -5
 a1b2c3d  feat: add login page  ← current (broken)
 f4e5d6c  fix: resolve auth bug ← this one was fine

 Pull and run the previous version explicitly
docker pull yourusername/my-app:f4e5d6c
docker run -p 3000:3000 yourusername/my-app:f4e5d6c

 Verify it's actually running the older version
curl http://localhost:3000/version
In Kubernetes:

bash
 Roll back to a specific image
kubectl set image deployment/my-app my-app=yourusername/my-app:f4e5d6c

 Confirm rollout completed
kubectl rollout status deployment/my-app

 Verify pods are running the correct image
kubectl describe pod <pod-name> | grep Image
If you can pull, run, and hit the prior version end-to-end, rollback is real. If the image was cleaned up, or latest is the only tag you ever pushed, rollback is an illusion.

6. Document the artifact/versioning scheme
Add to docs/versioning.md or your main README:

markdown
## Artifact & Versioning Scheme

### Tags
Every successful CI build on main produces:
  my-app:<full-git-sha>         e.g. my-app:a1b2c3d4e5f6...
  my-app:<date>-<short-sha>     e.g. my-app:20240702-a1b2c3d

Never rely on latest for deploys — always reference a specific SHA tag.

### Promotion Path
Build once in CI → promote the same image tag:
  CI (build + test) → staging (verify) → prod (promote)

### Registry
Docker Hub: https://hub.docker.com/r/yourusername/my-app
AWS ECR:    123456789.dkr.ecr.ap-south-1.amazonaws.com/my-app

### Retention
- 10 most recent tagged images kept at all times
- Release tags (v*.*.*) kept indefinitely
- Untagged images expire after 7 days

### Rollback Procedure
1. Identify last known-good SHA from git log or CI history
2. kubectl set image deployment/my-app my-app=<registry>/my-app:<sha>
3. kubectl rollout status deployment/my-app
4. Confirm version endpoint returns expected SHA
Verification / Definition of Done for this step:

Every merge to main automatically produces a new image in the registry tagged with the commit SHA — visible in Docker Hub/ECR without any manual push.
Tag latest is either absent or explicitly not used in any deploy config.
The same image SHA is running in staging and prod — confirm with kubectl describe pod | grep Image in both namespaces.
Pull an image from 3+ commits ago by its SHA and run it successfully — it should work without rebuilding.
Your registry has no more than your retention limit's worth of images — delete check passes.
Want me to generate the complete updated ci.yml with build + test + publish + tagging all wired together, or set up the ECR/Docker Hub registry config for your specific cloud provider?

Refactor infra into reusable modules. 2. Configure remote state with locking. 3. Parameterise per environment from one codebase. 4. Always review the plan diff before apply. 5. Add drift detection. 6. Document module usage and apply workflow

Synthesized infrastructure best practices into comprehensive guidance
Synthesized infrastructure best practices into comprehensive guidance
This step is about maturing your Terraform setup — moving from "it works" to "it's production-grade, safe, and reusable across environments." Let's go through it.

1. Refactor infra into reusable modules
Right now you probably have one big main.tf file with everything in it. A module is just a folder of Terraform files that does one specific thing, which you can reuse across environments instead of copy-pasting.

Before — everything in one file:

infra/
  main.tf       ← 200 lines of mixed S3, networking, compute all together
After — broken into modules:

infra/
  modules/
    storage/
      main.tf       ← just the S3/storage logic
      variables.tf  ← what it accepts as inputs
      outputs.tf    ← what it exposes to callers
    networking/
      main.tf
      variables.tf
      outputs.tf
  environments/
    dev/
      main.tf       ← calls the modules with dev-specific values
    staging/
      main.tf       ← same modules, different values
    prod/
      main.tf       ← same modules, different values
Example module definition (modules/storage/main.tf):

hcl
variable "bucket_name" {}
variable "environment" {}

resource "aws_s3_bucket" "main" {
  bucket = "${var.bucket_name}-${var.environment}"
  
  tags = {
    Environment = var.environment
  }
}

output "bucket_arn" {
  value = aws_s3_bucket.main.arn
}
Calling it from an environment (environments/dev/main.tf):

hcl
module "storage" {
  source      = "../../modules/storage"
  bucket_name = "placemux-devops"
  environment = "dev"
}
The same module gets called from staging/ and prod/ too — write once, reuse everywhere.

2. Configure remote state with locking
By default, Terraform saves state in a local terraform.tfstate file. Problems:

Teammate runs apply at the same time as you → state corruption
State file gets committed to git → secrets leak
Your laptop dies → state is gone
Remote state stores it in a shared location. Locking prevents two people applying simultaneously.

AWS S3 + DynamoDB backend:

hcl
# First create these manually ONCE (chicken-and-egg):
# - An S3 bucket for state storage
# - A DynamoDB table for locking

terraform {
  backend "s3" {
    bucket         = "placemux-terraform-state"
    key            = "dev/terraform.tfstate"
    region         = "ap-south-1"
    dynamodb_table = "terraform-locks"    # locking table
    encrypt        = true                 # state is encrypted at rest
  }
}
GCP equivalent (Cloud Storage):

hcl
terraform {
  backend "gcs" {
    bucket = "placemux-terraform-state"
    prefix = "dev/state"
  }
}
Verify locking works: open two terminals, run terraform apply in both simultaneously — the second one should say:

Error: Error acquiring the state lock
That error is correct behavior — it means locking is working.

3. Parameterize per environment from one codebase
Each environment (dev/staging/prod) needs slightly different values — different instance sizes, different replica counts, different bucket names — but the same infrastructure logic.

variables.tf — declare what can vary:

hcl
variable "environment" {
  description = "Deployment environment"
  type        = string
}

variable "instance_type" {
  description = "EC2 instance size"
  type        = string
  default     = "t3.micro"
}

variable "replica_count" {
  type    = number
  default = 1
}
Per-environment .tfvars files:

hcl
 environments/dev/dev.tfvars
environment    = "dev"
instance_type  = "t3.micro"
replica_count  = 1

 environments/staging/staging.tfvars
environment    = "staging"
instance_type  = "t3.small"
replica_count  = 2

 environments/prod/prod.tfvars
environment    = "prod"
instance_type  = "t3.medium"
replica_count  = 3
Apply with the right vars file per environment:

bash
 In dev:
terraform apply -var-file="dev.tfvars"

 In prod:
terraform apply -var-file="prod.tfvars"
Same code, different inputs — the module handles the rest.

4. Always review the plan diff before apply
terraform plan is the single most important safety habit in Terraform. It shows you exactly what will be created, changed, or destroyed before anything actually happens.

bash
 Always do this:
terraform plan -var-file="prod.tfvars" -out=tfplan
Read the output carefully — especially anything marked with:

- destroy    ← RED FLAG: something will be deleted
~ update     ← check what's changing
+ create     ← new resource being added
Never run terraform apply directly without reviewing the plan first — especially in prod. Automate this in CI:

yaml
 ci.yml — PR stage: plan only, never auto-apply
  terraform-plan:
    steps:
      - run: terraform plan -var-file="${{ env.ENVIRONMENT }}.tfvars" -out=tfplan
      - name: Show plan output in PR comment
        uses: actions/github-script@v7
        with:
          script: |
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              body: Terraform plan output: \n\`\`\`\n${{ steps.plan.outputs.stdout }}\n\`\`\``
            })
This means every infrastructure PR gets an automatic plan diff posted as a comment — reviewers see exactly what will change before approving.

5. Add drift detection
Drift = reality no longer matches what your code says. Someone clicked in the console, a resource was auto-modified by a cloud service, or a teammate applied changes manually.

Detect drift on a schedule — add a CI job that runs terraform plan automatically and alerts if it finds unexpected changes:

yaml
 .github/workflows/drift-detection.yml
name: Drift Detection

on:
  schedule:
    - cron: '0 8 * * *'    # runs every day at 8am

jobs:
  detect-drift:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Terraform init
        run: terraform init

      - name: Check for drift
        id: plan
        run: |
          terraform plan -detailed-exitcode -var-file="prod.tfvars"
        continue-on-error: true

      - name: Alert if drift found
        if: steps.plan.outcome == 'failure'
        run: |
          echo "DRIFT DETECTED — infrastructure does not match code"
          exit 1
Exit code 2 from terraform plan means "changes detected" (drift). Exit code 0 means "no changes" (clean). Your pipeline treats drift as a failure worth alerting on.

Reconcile drift one of two ways:

bash
 Option A: reality was wrong → fix it (reapply code)
terraform apply -var-file="prod.tfvars"

 Option B: code was wrong → update code to match reality
 Edit .tf files to reflect the intentional change, then commit
6. Document module usage and apply workflow
Add docs/terraform.md:

markdown
 Terraform Infrastructure

### Structure
modules/          → reusable building blocks (storage, networking, compute)
environments/     → per-environment configurations (dev, staging, prod)

### Remote State
State stored in S3: placemux-terraform-state
Locking via DynamoDB: terraform-locks
Never commit .tfstate files — they're managed remotely.

### Apply Workflow
1. Make changes to modules or environment .tfvars
2. Run plan and review BEFORE applying:
   terraform init
   terraform plan -var-file="<env>.tfvars" -out=tfplan
3. Review the plan — check for unexpected destroys
4. Apply only after plan is reviewed:
   terraform apply tfplan
5. Commit the .tf changes — never commit .tfstate

### Adding a New Environment
1. Copy environments/dev/ to environments/<new-env>/
2. Edit <new-env>.tfvars with appropriate values
3. Update backend key to: "<new-env>/terraform.tfstate"
4. Run init + plan + apply

### Drift Detection
Automated drift check runs daily at 8am via GitHub Actions.
If drift is found, the workflow fails and must be investigated.
Never fix drift by clicking in the console — update the code.

### Destroy (careful)
terraform plan -destroy -var-file="<env>.tfvars"
terraform destroy -var-file="<env>.tfvars"
Never run destroy on prod without team sign-off.
Verification / Definition of Done for this step:

The same module is called by at least two environment configs — changing the module once reflects in both.
Two simultaneous terraform apply attempts → second one errors with a lock message.
A PR for an infra change automatically shows the plan diff as a comment — reviewer sees exactly what changes before approving.
Manually change a resource in the AWS/GCP console → drift detection job fires and reports it within 24 hours (or manually trigger the workflow to verify immediately).
terraform apply in staging and prod uses different .tfvars but the same module code — confirm by checking resource names/sizes match the expected per-environment values.
A teammate can follow docs/terraform.md alone to add a new environment and apply it successfully.
Want me to generate the full module structure with variables.tf, outputs.tf, and the S3 backend config for your specific setup?

Convert to multi-stage builds. 2. Strip dev/build dependencies from the final image. 3. Order layers to maximise cache hits. 4. Use a minimal base image. 5. Measure image size and build time before/after. 6. Re-scan the slimmed image for vulnerabilities.

Synthesized Docker optimization strategies comprehensively
Synthesized Docker optimization strategies comprehensively
This step is about shrinking your Docker image — a smaller image builds faster, deploys faster, has fewer vulnerabilities, and costs less to store and transfer. The main tool is multi-stage builds. Let's go through it.

1. Convert to multi-stage builds
A multi-stage build uses multiple FROM statements in one Dockerfile. Each stage is a separate environment — you build in one, then copy only the output into a clean final image. The build tools never make it into production.

Before — single stage (everything in one image):

dockerfile
FROM node:20
WORKDIR /app
COPY package*.json ./
RUN npm install          # includes devDependencies
COPY . .
RUN npm run build
EXPOSE 3000
CMD ["npm", "start"]
After — multi-stage:

dockerfile
# ── Stage 1: Builder ──────────────────────────────────────────
FROM node:20 AS builder
WORKDIR /app

COPY package*.json ./
RUN npm install              # install everything including devDeps

COPY . .
RUN npm run build            # compile/bundle the app

# ── Stage 2: Production ───────────────────────────────────────
FROM node:20-slim AS production
WORKDIR /app

COPY package*.json ./
RUN npm install --omit=dev   # production dependencies only

COPY --from=builder /app/dist ./dist   # copy ONLY the built output

EXPOSE 3000
CMD ["node", "dist/index.js"]
The final image has no compiler, no test tools, no source code — just what's needed to run.

2. Strip dev/build dependencies from the final image
The whole point of multi-stage is that anything used only to build never reaches the final image. Make sure you're actively stripping:

dockerfile
# In the final stage, install ONLY production deps:
RUN npm install --omit=dev      # Node
# or
RUN pip install --no-dev        # Python (Poetry)
# or
RUN mvn package -DskipTests && \
    cp target/app.jar /app/     # Java — copy only the .jar, not Maven itself
What you're removing from the final image:

✗ Test frameworks (Jest, Mocha, pytest)
✗ Compilers and build tools (TypeScript, Babel, webpack)
✗ Dev dependencies (nodemon, eslint, prettier)
✗ Source code (only compiled output goes in)
✗ Package manager caches
Verify what made it in by inspecting the final image:

bash
docker run --rm my-app ls /app
# Should see only: dist/, node_modules/ (prod only), package.json
# Should NOT see: src/, tests/, .ts files, dev tooling
3. Order layers to maximize cache hits
Same principle as before — but now applied across both stages. Things that change rarely go at the top; things that change every commit go at the bottom.

dockerfile
# ── Stage 1: Builder ──────────────────────────────────────────
FROM node:20 AS builder
WORKDIR /app

# 1. Package files first — only changes when deps change
COPY package*.json ./
RUN npm install               # cached unless package.json changes

# 2. Source code last — changes every commit
COPY . .
RUN npm run build

# ── Stage 2: Production ───────────────────────────────────────
FROM node:20-slim AS production
WORKDIR /app

# 1. Prod deps first — cached unless package.json changes
COPY package*.json ./
RUN npm install --omit=dev

# 2. Built output last — changes every commit
COPY --from=builder /app/dist ./dist

EXPOSE 3000
CMD ["node", "dist/index.js"]
The result: on a typical code change (no new dependencies), Docker reuses every layer up to COPY . . — meaning npm install doesn't rerun. Only the last 2-3 layers rebuild.

4. Use a minimal base image
The base image determines the OS and tools baked in by default. Bigger base = more bloat, more attack surface, more vulnerabilities.

Base image size comparison:

node:20              ~1.1 GB   ← full Debian, everything included
node:20-slim         ~230 MB   ← Debian with most extras stripped
node:20-alpine       ~60 MB    ← Alpine Linux, very minimal
distroless/nodejs20  ~110 MB   ← no shell, no package manager at all
Recommendation by use case:

Builder stage:    node:20        ← needs full toolchain to build
Production stage: node:20-slim   ← good balance of small + compatible
Security-critical: distroless    ← no shell means no shell exploits
dockerfile
FROM node:20 AS builder         # full image for building
FROM node:20-slim AS production # slim image for running
A word on Alpine: it uses musl libc instead of glibc — this can cause subtle compatibility issues with some native Node modules. slim is usually the safer choice unless you need the absolute smallest size.

5. Measure image size and build time before/after
You cannot claim this step is done without actual before/after numbers.

bash
# BEFORE — record baseline with your original Dockerfile
docker build -t my-app:before .
docker images my-app:before     # note the SIZE column
time docker build --no-cache -t my-app:before .    # note build time

# AFTER — build the optimized multi-stage Dockerfile
docker build -t my-app:after .
docker images my-app:after
time docker build --no-cache -t my-app:after .
Record the numbers in a table:

markdown
## Image Optimization Results

|
 Metric              
|
 Before       
|
 After        
|
 Improvement  
|
|
---------------------
|
--------------
|
--------------
|
--------------
|
|
 Image size          
|
 1.1 GB       
|
 230 MB       
|
 -79%         
|
|
 Cold build time     
|
 4m 20s       
|
 1m 45s       
|
 -60%         
|
|
 Warm build time     
|
 3m 10s       
|
 12s (cached) 
|
 -94%         
|
|
 Dev deps in image   
|
 Yes          
|
 No           
|
 Removed      
|
|
 Source code in image
|
 Yes          
|
 No           
|
 Removed      
|
Also check what's actually inside:

bash
docker history my-app:after     # shows each layer and its size contribution
This tells you which layer is the biggest — if npm install is still 400MB, something's wrong with your dependency separation.

6. Re-scan the slimmed image for vulnerabilities
A smaller image with fewer packages = fewer things that can have CVEs. Run the same scan you did in the security step, and compare:

bash
# Scan both and compare
trivy image my-app:before
trivy image my-app:after
Or with Docker Scout:

bash
docker scout cves my-app:before
docker scout cves my-app:after
Record the comparison:

markdown
## Vulnerability Scan Results

|
 Severity 
|
 Before 
|
 After 
|
 Change  
|
|
----------
|
--------
|
-------
|
---------
|
|
 Critical 
|
 3      
|
 0     
|
 -3      
|
|
 High     
|
 12     
|
 4     
|
 -8      
|
|
 Medium   
|
 27     
|
 9     
|
 -18     
|
|
 Low      
|
 45     
|
 14    
|
 -31     
|
|
 Total    
|
 87     
|
 27    
|
 -69%    
|
Most vulnerability reduction comes automatically from:

Smaller base image (fewer pre-installed packages to have CVEs)
No dev tools (test frameworks, compilers often have known CVEs)
No source files (can't exploit code that isn't there)
For any remaining high/critical CVEs, check if updating the base image tag fixes them:

dockerfile
# Pin to a specific patched version
FROM node:20.15.1-slim AS production
Complete optimized Dockerfile — everything together:

dockerfile
# ── Stage 1: Builder ──────────────────────────────────────────
FROM node:20 AS builder
WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build

# ── Stage 2: Production ───────────────────────────────────────
FROM node:20-slim AS production
WORKDIR /app

COPY package*.json ./
RUN npm install --omit=dev && \
    npm cache clean --force    # clean cache in same layer = smaller image

COPY --from=builder /app/dist ./dist

RUN useradd --create-home appuser
USER appuser

EXPOSE 3000
CMD ["node", "dist/index.js"]
Verification / Definition of Done for this step:

Run docker exec <container> which npm on the production image → should return "not found" or similar (build tools stripped).
docker images shows the after image is measurably smaller — actual MB numbers, not just "it feels smaller."
Change one line of source code → rebuild → only the last 2 layers rebuild, not npm install (cache working correctly).
docker run on the production image → app actually starts and responds (didn't accidentally strip something it needs to run).
Vulnerability scan shows fewer findings on the slimmed image — with a before/after count to prove it.
Want me to write the equivalent multi-stage Dockerfile for Python, Java, or another stack, or add the size-measurement commands directly into your CI pipeline so every build reports image size automatically?

Define the promotion path and gates per stage. 2. Add automated smoke/health checks after each deploy. 3. Use canary or blue-green for the prod step. 4. Wire automated rollback on failed verification. 5. Run a full promotion and a deliberate-failure test. 6. Document the verified deployment process.

Synthesized deployment pipeline best practices comprehensively
Synthesized deployment pipeline best practices comprehensively
This step is about building a safe, automated deployment pipeline — code doesn't just land in prod the moment it passes tests. It moves through stages with gates, gets verified at each stop, and rolls back automatically if something breaks. Let's go through it.

1. Define the promotion path and gates per stage
A promotion path is the exact route every change must travel before reaching prod — and the conditions it must meet at each stop.

feature branch
     ↓ (PR opened)
     ↓ gate: CI passes (build + test + lint)
     ↓ gate: 1 PR approval
main branch
     ↓ (merge triggers auto-deploy)
     ↓ gate: smoke check passes
   DEV
     ↓ (manual or scheduled promotion)
     ↓ gate: smoke + integration checks pass
STAGING
     ↓ (manual approval — human sign-off)
     ↓ gate: smoke + canary health check passes
  PROD
Define this explicitly in your pipeline — not in someone's head:

yaml
# .github/workflows/deploy.yml
name: Deploy Pipeline

on:
  push:
    branches: [main]

jobs:
  deploy-dev:
    environment: dev          # GitHub Environment - no approval gate
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to dev
        run: ./scripts/deploy.sh dev ${{ github.sha }}

  deploy-staging:
    needs: deploy-dev
    environment: staging      # GitHub Environment - can add reviewers here
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to staging
        run: ./scripts/deploy.sh staging ${{ github.sha }}

  deploy-prod:
    needs: deploy-staging
    environment: production   # GitHub Environment - required reviewers = manual gate
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to prod
        run: ./scripts/deploy.sh prod ${{ github.sha }}
In GitHub: Settings → Environments → production → Required reviewers — add yourself or a teammate. This means prod deploy physically pauses and waits for a human to click "Approve" before continuing.

2. Add automated smoke/health checks after each deploy
A smoke check is a fast, automated "is it even alive?" check that runs immediately after every deploy — before you declare it successful.

yaml
  smoke-check-dev:
    needs: deploy-dev
    runs-on: ubuntu-latest
    steps:
      - name: Wait for service to be ready
        run: sleep 10

      - name: Health check
        run: |
          response=$(curl -s -o /dev/null -w "%{http_code}" \
            https://dev.placemux.com/health)
          if [ "$response" != "200" ]; then
            echo "Smoke check FAILED — got HTTP $response"
            exit 1
          fi
          echo "Smoke check passed — HTTP $response"

      - name: Verify version matches commit
        run: |
          deployed=$(curl -s https://dev.placemux.com/version | jq -r '.sha')
          if [ "$deployed" != "${{ github.sha }}" ]; then
            echo "Wrong version running — expected ${{ github.sha }}, got $deployed"
            exit 1
          fi
This checks two things:

The app is responding (not just "the container started")
The right version is running (not a stale previous deploy)
Add this after every deploy stage — dev, staging, and prod.

3. Use canary or blue-green for the prod step
Instead of switching all traffic to the new version at once, these strategies let you test with real traffic before full rollout.

Blue-Green — two identical environments, swap traffic between them:

BLUE  = currently live (v1)
GREEN = new version   (v2)

1. Deploy v2 to GREEN (currently receives no traffic)
2. Run smoke checks on GREEN directly
3. Switch load balancer: 100% traffic → GREEN
4. BLUE stays warm as instant rollback target
5. After confidence period → decommission BLUE
Canary — gradually shift traffic to the new version:

Deploy v2 alongside v1:
  Step 1: 5% traffic → v2,  95% → v1   (watch error rates)
  Step 2: 25% traffic → v2, 75% → v1   (still healthy?)
  Step 3: 100% traffic → v2            (full rollout)
Kubernetes implementation (canary via replicas):

yaml
# v1 deployment — 9 replicas = 90% traffic
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-v1
spec:
  replicas: 9

---
# v2 deployment — 1 replica = 10% traffic (canary)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-v2
spec:
  replicas: 1
Both deployments sit behind the same Service — Kubernetes naturally load-balances across all pods (10 total = 10% chance of hitting v2).

Scale v2 up / v1 down as confidence grows:

bash
kubectl scale deployment my-app-v2 --replicas=5   # 50/50
kubectl scale deployment my-app-v2 --replicas=10  # 100% v2
kubectl scale deployment my-app-v1 --replicas=0   # v1 idle (rollback ready)
4. Wire automated rollback on failed verification
If the smoke check fails after a deploy, the pipeline should roll back automatically — not wait for someone to notice.

yaml
  deploy-and-verify-prod:
    needs: deploy-staging
    environment: production
    runs-on: ubuntu-latest
    steps:
      - name: Record previous version
        id: previous
        run: |
          prev=$(kubectl get deployment my-app \
            -o jsonpath='{.spec.template.spec.containers[0].image}')
          echo "image=$prev" >> $GITHUB_OUTPUT

      - name: Deploy new version
        run: |
          kubectl set image deployment/my-app \
            my-app=yourusername/my-app:${{ github.sha }}
          kubectl rollout status deployment/my-app --timeout=120s

      - name: Smoke check
        id: smoke
        run: |
          response=$(curl -s -o /dev/null -w "%{http_code}" \
            https://prod.placemux.com/health)
          echo "status=$response" >> $GITHUB_OUTPUT
          [ "$response" = "200" ]
        continue-on-error: true    # don't fail here — let rollback step handle it

      - name: Rollback on failure
        if: steps.smoke.outputs.status != '200'
        run: |
          echo "Smoke check failed — rolling back to ${{ steps.previous.outputs.image }}"
          kubectl set image deployment/my-app \
            my-app=${{ steps.previous.outputs.image }}
          kubectl rollout status deployment/my-app
          echo "Rollback complete"
          exit 1    # fail the pipeline so the failure is visible

5. Run a full promotion and a deliberate-failure test

 Make a real change, push to main
git commit -m "feat: update homepage text"
git push

 Watch in GitHub Actions:
 deploy-dev → smoke-check-dev ✅
 deploy-staging → smoke-check-staging ✅
 [manual approval] → deploy-prod → smoke-check-prod ✅

Confirm the right image SHA is running in prod at the end:
curl https://prod.placemux.com/version
# {"sha": "a1b2c3d", "env": "prod"}

<img width="1536" height="1024" alt="ss1401" src="https://github.com/user-attachments/assets/da699607-f094-4a1d-9f52-aeee483b56d5" />
