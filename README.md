# LoanConnect

LoanConnect is a regional loan-request demo built with FastAPI, PostgreSQL,
Docker Compose, and Kubernetes. Loan requests are not approvals or offers.
Use synthetic data only; do not enter real applicant information.

## Supported regions

| Route | Country | Currency | Phone prefix | Maximum request |
| --- | --- | --- | --- | ---: |
| `/in` | India | INR | +91 | 10,000 INR |
| `/us` | United States | USD | +1 | 10,000 USD |
| `/uk` | United Kingdom | GBP | +44 | 10,000 GBP |

## Screenshots

The app-flow captures show the refreshed local Minikube UI. The form and
confirmation use mocked synthetic preview data; no application was submitted.
The AWS screenshot reflects the version currently deployed there and may differ
until the refreshed UI is deployed to AWS.

<details>
<summary>Home, regional landing, loan form, and confirmation</summary>

![Home page](docs/screenshots/home-page.png)
![UK landing page](docs/screenshots/landing-page.png)
![Loan form](docs/screenshots/loan-details-page.png)
![Confirmation](docs/screenshots/loan-success-page.png)

</details>

### Live AWS deployment — [loanconnect.viewdns.net](https://loanconnect.viewdns.net/)

![Live LoanConnect site](docs/screenshots/aws-live-site.png)

## Photo credits

Photos are bundled from Pexels under the [Pexels License](https://www.pexels.com/license/):
India — [Patel Ankit](https://www.pexels.com/photo/smiling-mother-with-father-and-daughter-in-car-14124346/);
US — [RDNE Stock project](https://www.pexels.com/photo/a-father-carrying-his-son-8208333/);
UK — [Jacqueline Goncalves](https://www.pexels.com/photo/family-enjoying-view-of-big-ben-in-london-34154999/).
The images are illustrative and do not imply endorsement.

## Architecture

```mermaid
flowchart LR
    Browser[Browser]
    DigiLocker[API Setu / DigiLocker sandbox]

    subgraph Cluster[Kubernetes cluster]
        Stable[Stable gateway Service<br/>port 80 / auto-assigned NodePort]
        Preview[Green preview Service]
        BlueGW[Blue gateway]
        GreenGW[Green gateway]
        BlueAuth[Blue auth service]
        GreenAuth[Green auth service]
        BlueLoan[Blue loan service]
        GreenLoan[Green loan service]
        AuthDB[(Auth PostgreSQL)]
        LoanDB[(Loan PostgreSQL)]
        AuthVolume[(Persistent volume)]
        LoanVolume[(Persistent volume)]

        Stable -->|selector points to active color| BlueGW
        Stable -->|or| GreenGW
        Preview --> GreenGW
        BlueGW --> BlueAuth
        BlueGW --> BlueLoan
        GreenGW --> GreenAuth
        GreenGW --> GreenLoan
        BlueAuth --> AuthDB
        GreenAuth --> AuthDB
        BlueLoan --> LoanDB
        GreenLoan --> LoanDB
        AuthDB --- AuthVolume
        LoanDB --- LoanVolume
    end

    Browser --> Stable
    Browser -->|consent redirect| DigiLocker
    DigiLocker -->|authorization-code redirect| Browser
    Stable -->|server-side token and e-Aadhaar request| DigiLocker
```

The gateway serves regional pages and proxies API requests to the auth and
loan services. Auth owns accounts; loans owns applications. Blue and green
deployments share databases during rollouts.

| Component | Purpose |
| --- | --- |
| `gateway` | Web pages, API proxy, optional DigiLocker flow |
| `auth-service` | Registration, login, JWT validation |
| `loan-service` | Authenticated loan requests and SQL persistence |
| PostgreSQL | Separate account and loan databases |

Key routes: `POST /api/auth/register`, `/api/auth/login`, `/api/auth/logout`,
`GET /api/auth/me`, `POST /api/loans`, and owner-scoped
`GET /api/loans/{application_id}`. Successful submissions show a reloadable
`/{region}/loan-success/{application_id}` confirmation.

## Optional DigiLocker verification

DigiLocker is India-only and optional. The local mock uses synthetic data and
does not verify identity. The AWS Compose deployment disables DigiLocker.
Real API Setu sandbox use requires provider credentials and an exact registered
callback URI; keep credentials private. The demo does not perform production
signature validation or establish a match with the loan form. See the
[API Setu documentation](https://sandbox.api-setu.in/api-collection/digilocker/0#/docs/).

## Prerequisites

- Python 3.12 or Docker with Docker Compose
- For local Kubernetes: Minikube, `kubectl`, and `openssl`
- A running Minikube profile named `minikube` for the commands below

## Build and test

Install dependencies and run the focused validation tests:

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m unittest discover -s tests -v
```

Build the application image:

```sh
docker build -t loanconnect:dev .
```

The same image is used by all three FastAPI services; Kubernetes and Compose
override the container command to start the gateway, auth service, or loan
service.

## Run locally with Docker Compose

Start the full stack:

```sh
cp .env.example .env
docker compose up --build
```

Open [http://localhost:8000](http://localhost:8000), choose a region, and submit
a synthetic test request. Useful commands:

```sh
docker compose ps
docker compose logs -f gateway auth-service loan-service
docker compose down
```

`docker compose down` keeps database volumes. `--volumes` removes them:

```sh
docker compose down --volumes
```

## AWS demo with Docker Compose

The demo runs the gateway, auth and loan services, two PostgreSQL databases,
and Caddy on one Ubuntu EC2 instance. Caddy handles HTTPS; app and database
ports stay private. DigiLocker is disabled. This is not production-ready:
there are no backups or high availability. Use synthetic data only. AWS
charges can exceed credits or budget alerts.

The [CloudFormation template](infra/aws/loanconnect-demo.yaml) creates the VPC,
subnet, firewall rules, and `t3.micro` instance with an encrypted 16-GiB disk.
Only ports 80/443 are public; SSH is restricted to your IP.

### Deploy

1. **Verify AWS CLI identity and region.** Compare this account with the
   intended console account; never deploy with the wrong profile:

   ```sh
   aws sts get-caller-identity --region ap-southeast-2 --query Account --output text
   ```

2. **Create an SSH key** (keep the private key local; import only `.pub`):

   ```sh
   mkdir -p "$HOME/.ssh"
   ssh-keygen -t ed25519 -f "$HOME/.ssh/loanconnect-demo-sydney" -C loanconnect-demo-sydney
   chmod 400 "$HOME/.ssh/loanconnect-demo-sydney"
   aws ec2 import-key-pair --region ap-southeast-2 \
     --key-name loanconnect-demo-sydney \
     --public-key-material "fileb://$HOME/.ssh/loanconnect-demo-sydney.pub"
   ```

   If this key name already exists in Sydney, skip the import.

3. **Validate and deploy.** This creates billable resources:

   ```sh
   aws cloudformation validate-template \
     --template-body file://infra/aws/loanconnect-demo.yaml --region ap-southeast-2

   SSH_CIDR="$(curl -4 -fsS https://checkip.amazonaws.com | tr -d '\n')/32"
   aws cloudformation deploy \
     --template-file infra/aws/loanconnect-demo.yaml \
     --stack-name loanconnect-demo --region ap-southeast-2 \
     --parameter-overrides KeyName=loanconnect-demo-sydney \
       SshCidr="$SSH_CIDR" InstanceType=t3.micro RootVolumeSize=16 \
     --tags Project=LoanConnectDemo
   ```

4. **Point DNS to EC2.** Get the stack outputs and set the hostname's A record
   to `PublicIPv4`:

   ```sh
   aws cloudformation describe-stacks --stack-name loanconnect-demo \
     --region ap-southeast-2 --query 'Stacks[0].Outputs' --output table
   dig +short loanconnect.viewdns.net
   ```

   Wait for DNS to resolve to the EC2 IP. The free hostname may need periodic
   confirmation. The AWS public IP can change after stop/start.

5. **Copy the app and configure secrets.** Set `EC2_HOST` to the stack's
   `PublicDnsName`, then copy the runtime files:

   ```sh
   EC2_HOST="$(aws cloudformation describe-stacks --stack-name loanconnect-demo \
     --region ap-southeast-2 \
     --query 'Stacks[0].Outputs[?OutputKey==`PublicDnsName`].OutputValue | [0]' \
     --output text)"
   ssh -i "$HOME/.ssh/loanconnect-demo-sydney" "ubuntu@$EC2_HOST" \
     'cloud-init status --wait && mkdir -p ~/loanconnect'
   scp -i "$HOME/.ssh/loanconnect-demo-sydney" -r \
     app Dockerfile requirements.txt docker-compose.yml docker-compose.aws.yml Caddyfile \
     "ubuntu@$EC2_HOST:~/loanconnect/"
   ```

   Create `.env.aws` from `.env.aws.example` (do not overwrite an existing
   file), set mode `600`, and put three distinct generated values in
   `JWT_SECRET`, `AUTH_DB_PASSWORD`, and `LOAN_DB_PASSWORD`. Keep the file
   private; it is Git-ignored. Keep `PUBLIC_HOSTNAME=loanconnect.viewdns.net`.

   ```sh
   if [ ! -e .env.aws ]; then cp .env.aws.example .env.aws; fi
   chmod 600 .env.aws
   openssl rand -hex 32 # run 3 times; use distinct outputs
   nano .env.aws
   docker compose --env-file .env.aws \
     -f docker-compose.yml -f docker-compose.aws.yml config --quiet
   scp -i "$HOME/.ssh/loanconnect-demo-sydney" .env.aws \
     "ubuntu@$EC2_HOST:~/loanconnect/.env.aws"
   ```

6. **Start and verify** on EC2:

   ```sh
   ssh -i "$HOME/.ssh/loanconnect-demo-sydney" "ubuntu@$EC2_HOST" \
     'chmod 600 ~/loanconnect/.env.aws &&
      cd ~/loanconnect &&
      docker compose --env-file .env.aws -f docker-compose.yml \
        -f docker-compose.aws.yml up -d --build &&
      docker compose --env-file .env.aws -f docker-compose.yml \
        -f docker-compose.aws.yml ps'
   ```

   Test HTTPS from your Mac:

   ```sh
   curl -fsS https://loanconnect.viewdns.net/health/ready
   curl -fsSI https://loanconnect.viewdns.net/us
   ```

   Caddy issues the certificate after DNS resolves and ports 80/443 are
   reachable. Logs: `docker compose --env-file .env.aws -f docker-compose.yml
   -f docker-compose.aws.yml logs -f caddy gateway`.

### Remove AWS resources

This deletes the EC2 instance, root disk, and demo databases. Back up anything
needed first, then verify deletion and review Billing:

```sh
aws cloudformation delete-stack --stack-name loanconnect-demo --region ap-southeast-2
aws cloudformation wait stack-delete-complete --stack-name loanconnect-demo --region ap-southeast-2
```

The imported key pair is separate and can be deleted from EC2 when no longer needed.

## Deploy to local Minikube

Build the image in Minikube, create credentials, and apply the blue stack:

```sh
minikube status
kubectl config use-context minikube
minikube image build -t loanconnect:dev .
kubectl create namespace loanconnect --dry-run=client -o yaml | kubectl apply -f -
JWT_SECRET="$(openssl rand -hex 32)"
AUTH_DB_PASSWORD="$(openssl rand -hex 16)"
LOAN_DB_PASSWORD="$(openssl rand -hex 16)"
DIGILOCKER_STATE_SECRET="$(openssl rand -hex 32)"
kubectl -n loanconnect create secret generic loanconnect-secrets \
  --from-literal="JWT_SECRET=$JWT_SECRET" \
  --from-literal="AUTH_DB_PASSWORD=$AUTH_DB_PASSWORD" \
  --from-literal="LOAN_DB_PASSWORD=$LOAN_DB_PASSWORD" \
  --from-literal="DIGILOCKER_STATE_SECRET=$DIGILOCKER_STATE_SECRET" \
  --from-literal="AUTH_DATABASE_URL=postgresql+psycopg://auth_user:$AUTH_DB_PASSWORD@auth-db:5432/auth_db" \
  --from-literal="LOAN_DATABASE_URL=postgresql+psycopg://loans_user:$LOAN_DB_PASSWORD@loans-db:5432/loans_db" \
  --dry-run=client -o yaml | kubectl apply -f -
unset JWT_SECRET AUTH_DB_PASSWORD LOAN_DB_PASSWORD DIGILOCKER_STATE_SECRET

kubectl apply -f k8s/minikube.yaml
kubectl get pods -n loanconnect --watch
```

Wait for the five pods to become ready. Start the local tunnel in another
terminal and open its printed URL:

```sh
minikube service gateway -n loanconnect --url
```

Check resources and logs:

```sh
kubectl get pods,deployments,services -n loanconnect
kubectl logs -n loanconnect deployment/loan-service
```

Back up data first. Deleting the namespace also deletes its database claims:

```sh
kubectl delete namespace loanconnect
```

## Blue-green deployment on Minikube

Green has a preview service; both colors share the databases. Roll out and
preview the candidate before switching the stable gateway.

```sh
minikube image build -t loanconnect:green .
kubectl apply -f k8s/minikube-green.yaml
kubectl rollout status deployment/auth-service-green -n loanconnect
kubectl rollout status deployment/loan-service-green -n loanconnect
kubectl rollout status deployment/gateway-green -n loanconnect
```

In another terminal, keep the preview tunnel running:

```sh
kubectl port-forward -n loanconnect \
  service/gateway-green-preview 8001:80
```

Test `http://localhost:8001/health/ready` and a regional route. Promote only
after they pass:

```sh
kubectl patch service gateway -n loanconnect --type=json \
  -p='[{"op":"replace","path":"/spec/selector","value":{"app.kubernetes.io/name":"gateway-green"}}]'
kubectl get endpointslices -n loanconnect \
  -l kubernetes.io/service-name=gateway
```

To roll back while blue is still deployed:

```sh
kubectl patch service gateway -n loanconnect --type=json \
  -p='[{"op":"replace","path":"/spec/selector","value":{"app.kubernetes.io/name":"gateway"}}]'
```

Keep blue until green is verified. If retiring blue, delete only its workloads;
do not delete the stable gateway or databases:

```sh
kubectl delete deployment auth-service gateway loan-service -n loanconnect
kubectl delete service auth-service loan-service gateway-blue-preview -n loanconnect
```

After deleting a color it cannot be selected as a rollback target until
recreated. Use unique image tags for releases. The current Minikube setup has
green active; check the stable Service selector before applying the blue
manifest, which selects blue traffic.

## Deploy to a cloud Kubernetes cluster

Cloud manifests are split by service and resource under `k8s/cloud/`, with
`kustomization.yaml` as the apply entry point. They require two managed
PostgreSQL databases, Kubernetes Secrets, an Ingress controller, and TLS.

Build and push the same app image used by each service:

```sh
docker build -t <registry>/<namespace>/loanconnect:<version> .
docker push <registry>/<namespace>/loanconnect:<version>
```

Set the image in each `*-deployment.yaml` and the hostname in `ingress.yaml`.
Create the namespace and provide the secret keys expected by the manifests:

```sh
kubectl create namespace loanconnect
kubectl -n loanconnect create secret generic loanconnect-secrets \
  --from-literal='JWT_SECRET=<random-secret-at-least-32-characters>' \
  --from-literal='AUTH_DATABASE_URL=postgresql+psycopg://<user>:<password>@<host>:5432/<auth-db>?sslmode=require' \
  --from-literal='LOAN_DATABASE_URL=postgresql+psycopg://<user>:<password>@<host>:5432/<loan-db>?sslmode=require'
kubectl apply -k k8s/cloud
```

Before public launch, add backups, monitoring, rate limits, account
verification, privacy disclosures, and country-specific compliance. For
blue-green releases, validate the candidate before switching traffic and use
backward-compatible database migrations.

## Local development without containers

Install `requirements.txt`, provision PostgreSQL databases, and set
`JWT_SECRET`, `AUTH_DATABASE_URL`, `LOAN_DATABASE_URL`,
`AUTH_SERVICE_URL`, and `LOAN_SERVICE_URL`. Start each ASGI app in a separate
terminal:

```sh
uvicorn app.auth_service.main:app --port 8001
uvicorn app.loan_service.main:app --port 8002
uvicorn app.gateway.main:app --port 8000
```
