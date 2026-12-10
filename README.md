# LoanConnect

LoanConnect is a regional loan-request website built with Python, FastAPI,
PostgreSQL, and Kubernetes. It separates the web gateway, authentication, and
loan requests into services. The amount is a user-entered request only; the
application does not make lending or approval decisions.

The website and deployment identifiers use the LoanConnect brand.
Existing Kubernetes resources are not renamed automatically; applying the
updated manifests creates newly named resources and may provision separate
database storage. Migrate or back up existing data before switching. LoanConnect
Lending is a proposed brand name; confirm trademark and domain availability
before a public launch.

## Supported regions

| Route | Country | Currency | Phone prefix | Maximum request |
| --- | --- | --- | --- | ---: |
| `/in` | India | INR | +91 | 10,000 INR |
| `/us` | United States | USD | +1 | 10,000 USD |
| `/uk` | United Kingdom | GBP | +44 | 10,000 GBP |

## Live AWS demo

The public demo is served over HTTPS at
[loanconnect.viewdns.net](https://loanconnect.viewdns.net/). This screenshot
was captured after deployment:

![LoanConnect running at its public AWS hostname](docs/screenshots/aws-live-site.png)

## Family photo credits and licenses

The regional landing pages, home-page collage, and country cards use locally
bundled, optimized photos from Pexels:

| Region | Photographer | Photo source |
| --- | --- | --- |
| India | Patel Ankit | [Family in Sanand, India](https://www.pexels.com/photo/smiling-mother-with-father-and-daughter-in-car-14124346/) |
| United States | RDNE Stock project | [A father carrying his son outdoors](https://www.pexels.com/photo/a-father-carrying-his-son-8208333/) |
| United Kingdom | Jacqueline Goncalves | [Family by Big Ben in London](https://www.pexels.com/photo/family-enjoying-view-of-big-ben-in-london-34154999/) |

All three photos are covered by the [Pexels License](https://www.pexels.com/license/),
which permits free use and does not require attribution. Credits are included
here for transparency. The photos are illustrative only; their subjects and
photographers do not endorse LoanConnect.

## Architecture

```mermaid
flowchart LR
    Browser[Browser]
    DigiLocker[API Setu / DigiLocker sandbox]

    subgraph Cluster[Kubernetes cluster]
        Stable[Stable gateway Service<br/>port 80 / NodePort 30080]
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

Only one of the stable gateway's two color routes is selected at a time. The
gateway serves the regional pages and static assets, and proxies browser API
requests to the matching color's authentication and loan services. The
India-only DigiLocker flow redirects the browser for consent and performs the
token and e-Aadhaar requests server-side. The
authentication service owns its account database; the loan service owns its
application database. Both colors share these databases during a rollout, so
schema changes must remain compatible with both versions while they overlap.

### Services and API

| Service | Port | Responsibility |
| --- | ---: | --- |
| `gateway` | 8000 in Compose; port 80 in Kubernetes | Regional pages, static assets, API proxy, optional DigiLocker OAuth |
| `auth-service` | 8001 | Account registration, login, and JWT validation |
| `loan-service` | 8002 | Authenticated loan requests and SQL persistence |
| `auth-db` | 5432 internally | Account database |
| `loans-db` | 5432 internally | Loan-application database |

The browser uses the gateway:

- `POST /api/auth/register`, `POST /api/auth/login`
- `POST /api/auth/logout`, `GET /api/auth/me`
- `POST /api/loans`
- Owner-scoped `GET /api/loans/{application_id}`

After a successful request, the browser goes to
`/{region}/loan-success/{application_id}`. That page fetches the saved request
through the authenticated, owner-scoped API and can be reloaded.

### Stored data

The authentication database owns the `accounts` table:

| Column | Description |
| --- | --- |
| `id` | UUID primary key |
| `email` | Unique, lowercase email address |
| `password_hash` | Argon2id password hash; the plaintext password is not stored |
| `created_at` | Account creation time |

The loan database owns the `loan_applications` table:

| Column | Description |
| --- | --- |
| `id` | UUID primary key |
| `user_id` | Authenticated account ID |
| `email` | Email from the verified identity token |
| `full_name`, `phone` | Applicant contact details |
| `region` | `in`, `us`, or `uk` |
| `amount` | From 1 to 10,000 in the local currency |
| `currency` | Derived from region: INR, USD, or GBP |
| `purpose` | Selected request purpose |
| `created_at` | Request submission time |

SQLAlchemy creates tables when each service starts. For production schema
evolution, use versioned migrations such as Alembic rather than relying on
`create_all`.

## Optional Aadhaar verification through DigiLocker

The India loan-details form offers an optional **Verify with DigiLocker** flow.
It does not ask applicants to enter an Aadhaar number. The applicant consents
and signs in on DigiLocker/MeriPehchaan; the gateway uses OAuth authorization
code flow with PKCE, exchanges the code server-side, and requests the e-Aadhaar
XML from the API Setu sandbox. The response is checked for a successful KYC
result, UID data, and a signature value. The raw document, Aadhaar number, and
access token are not stored or returned to the browser. Only a short-lived,
encrypted, HttpOnly cookie records the result for the signed-in account. Loan
submission remains optional and does not depend on verification. This flow
does not independently verify the XML signature against a UIDAI trust anchor
or establish a match between document details and the loan form.

### Local mock mode

The local FastAPI mock simulates the authorization-code, PKCE, token, and XML
response steps with synthetic data. It makes no request to DigiLocker and does
not verify anyone's identity. The UI labels its result **Demo only — not real
verification**, and the backend keeps mock completion separate from the real
`verified` status.

The Minikube manifests set `APP_ENV=development` and `DIGILOCKER_MODE=mock`.
The Minikube manifest sets the callback URI to the local port-forward address.
Mock mode needs no API Setu client ID or secret; it only needs the callback URI
and a random state secret.
Generate a state secret locally with `openssl rand -hex 32`. For an existing
Secret, use a merge patch or secret manager to add the state key; do not
replace the Secret because it also contains database and session credentials.
Then restart the gateway:

```sh
DIGILOCKER_STATE_SECRET="$(openssl rand -hex 32)"
kubectl -n loanconnect patch secret loanconnect-secrets --type=merge \
  -p "{\"stringData\":{\"DIGILOCKER_STATE_SECRET\":\"$DIGILOCKER_STATE_SECRET\"}}"
unset DIGILOCKER_STATE_SECRET
kubectl rollout restart deployment/gateway-green -n loanconnect
kubectl rollout status deployment/gateway-green -n loanconnect
kubectl port-forward -n loanconnect service/gateway 18000:80
```

For Docker Compose, copy `.env.example` to `.env`, set
`DIGILOCKER_MODE=mock`, `DIGILOCKER_REDIRECT_URI` to
`http://localhost:8000/api/verification/digilocker/callback`, and set a random
`DIGILOCKER_STATE_SECRET`. Recreate the gateway with
`docker compose up -d --force-recreate gateway`. Do not use mock mode in
production.

### Real API Setu integration

The real flow uses the API Setu sandbox endpoints by default. It requires a
DigiLocker application with client credentials and a callback URI registered
with the provider. Configure `DIGILOCKER_MODE=api_setu`,
`DIGILOCKER_CLIENT_ID`, `DIGILOCKER_CLIENT_SECRET`,
`DIGILOCKER_REDIRECT_URI`, and a random `DIGILOCKER_STATE_SECRET` of at least
32 characters. The redirect URI must exactly match the registered value. Keep
credentials out of source control. The local `.env.example` has blank
credential placeholders. See the
[API Setu DigiLocker sandbox docs](https://sandbox.api-setu.in/api-collection/digilocker/0#/docs/).

Before production, obtain provider approval and production credentials and
endpoints for the use case; review consent, Aadhaar-data handling, signature
verification, and retention requirements with the provider and qualified
counsel.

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

Create local configuration and start the full stack:

```sh
cp .env.example .env
docker compose up --build
```

Open [http://localhost:8000](http://localhost:8000), then choose `/in`, `/us`,
or `/uk`. Create an account and submit a request to test the full flow. The
example `.env` values are for local development only; replace them before
sharing the environment. The gateway sets the JWT in an HttpOnly cookie, so
browser JavaScript does not read the token.

Useful Compose commands:

```sh
docker compose ps
docker compose logs -f gateway auth-service loan-service
docker compose down
```

`docker compose down` keeps the named database volumes. To permanently remove
the local Compose database data as well:

```sh
docker compose down --volumes
```

## AWS demo with Docker Compose

For a low-cost learning deployment, the AWS Compose overlay runs the gateway,
auth service, loan service, and both PostgreSQL databases on one EC2 instance.
Caddy is the only service exposed to the internet; it obtains and renews an
HTTPS certificate for your hostname. The gateway's direct host port is bound
to loopback, and the databases and internal APIs are not published to the host.
DigiLocker is disabled, and the gateway uses secure cookies.

This is a single-instance demo, not a production architecture. All containers
share one VM and its storage; there is no high availability or automatic
database backup. Use synthetic data only. A 1-GiB instance may be memory
constrained with five application/database containers, so check memory and
rollout health; a larger instance can exceed a $10 monthly budget.

The [CloudFormation template](infra/aws/loanconnect-demo.yaml) provisions one EC2
instance, a public subnet and route, and a security group. It allows web traffic
on ports `80`/`443` from the internet, SSH only from the IPv4 CIDR you provide,
and does not open database or app ports. Instance user data installs Docker
Engine and the Compose plugin. The template creates no NAT Gateway, load
balancer, managed database, Elastic IP, or IAM user.

### 1. Check AWS CLI account and region

Install AWS CLI v2 using the
[official installation instructions](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html).
Authenticate with an approved AWS method; CloudShell is also an option if
available. Before creating resources, check the AWS account used by the CLI and
compare it privately with the account shown in the console. The account ID is
not a secret, but do not post it publicly. Do not put AWS credentials in the
repository or in the application:

```sh
aws sts get-caller-identity \
  --region ap-southeast-2 \
  --query Account \
  --output text
```

If using a named CLI profile, include `--profile PROFILE_NAME` consistently
with AWS commands. Do not deploy while the CLI is authenticated to a different
account than the one you intend to use.

In Billing, confirm your credits and expiry. Your monthly budget sends alerts
but does not stop resources or guarantee a hard spending cap. The
[AWS Free Tier page](https://aws.amazon.com/free/) describes current offers;
check the account's own Free Tier and credit details. EC2 compute, its public
IPv4 address, EBS storage, and internet traffic can consume credits or incur
charges. Review the current [VPC pricing](https://aws.amazon.com/vpc/pricing/)
and use the AWS Pricing Calculator before deployment. The template defaults to
`t3.micro` and a 16-GiB encrypted disk; the micro instance may be memory-limited
for this five-container demo.

### 2. Create and register an SSH key from your Mac

The private key stays on your Mac; AWS receives only its public key. Create a
key pair locally and set restrictive permissions:

```sh
mkdir -p "$HOME/.ssh"
ssh-keygen -t ed25519 -f "$HOME/.ssh/loanconnect-demo-sydney" \
  -C loanconnect-demo-sydney
chmod 400 "$HOME/.ssh/loanconnect-demo-sydney"
```

`ssh-keygen` prompts for an optional passphrase. Import only the `.pub` file
into the Sydney region:

```sh
aws ec2 import-key-pair \
  --region ap-southeast-2 \
  --key-name loanconnect-demo-sydney \
  --public-key-material "fileb://$HOME/.ssh/loanconnect-demo-sydney.pub"
```

If that key name already exists in `ap-southeast-2`, keep using it and skip the
import. Never commit or upload the private key file.

### 3. Validate and provision with CloudFormation

The deploy command below detects your current public IPv4 and restricts SSH to
that address as a `/32` CIDR. Validate the CloudFormation template first; this
does not create resources:

```sh
aws cloudformation validate-template \
  --template-body file://infra/aws/loanconnect-demo.yaml \
  --region ap-southeast-2
```

Review the instance and storage estimate before deploying. **The deploy command
creates billable AWS resources.** Run it from the repository root; the command
calculates the current `SSH_CIDR` before deployment:

```sh
SSH_CIDR="$(curl -4 -fsS https://checkip.amazonaws.com | tr -d '\n')/32"
printf 'SSH restricted to: %s\n' "$SSH_CIDR"

aws cloudformation deploy \
  --template-file infra/aws/loanconnect-demo.yaml \
  --stack-name loanconnect-demo \
  --region ap-southeast-2 \
  --parameter-overrides \
    KeyName=loanconnect-demo-sydney \
    SshCidr="$SSH_CIDR" \
    InstanceType=t3.micro \
    RootVolumeSize=16 \
  --tags Project=LoanConnectDemo
```

Do not open SSH to `0.0.0.0/0`. If the template fails, inspect the stack events
and billing before retrying. When the stack completes, retrieve the instance
outputs, including its public IPv4 and AWS public DNS name:

```sh
aws cloudformation describe-stacks \
  --stack-name loanconnect-demo \
  --region ap-southeast-2 \
  --query 'Stacks[0].Outputs' \
  --output table
```

In your DNS provider's control panel, point the `loanconnect.viewdns.net` A
record at the stack's `PublicIPv4` output. Check DNS resolution:

```sh
dig +short loanconnect.viewdns.net
```

Wait until it returns the EC2 public IPv4 address. DNS caches may briefly return
the previous address after a change. The AWS-assigned public IPv4 can change
after stopping and starting the instance; update the A record if it does. The
free No-IP hostname requires periodic confirmation; check No-IP's current
terms.

### 4. Copy the app from your Mac and start it

Copy the `app` directory and the runtime files from the repository root to a
directory such as `~/loanconnect` on the instance, using the key and
`PublicDnsName` output above. Set `EC2_HOST` on your Mac to that output value:

```sh
EC2_HOST="$(aws cloudformation describe-stacks \
  --stack-name loanconnect-demo \
  --region ap-southeast-2 \
  --query 'Stacks[0].Outputs[?OutputKey==`PublicDnsName`].OutputValue | [0]' \
  --output text)"
printf 'EC2 host: %s\n' "$EC2_HOST"
```

After DNS points to the EC2 address, verify SSH and wait for the instance's
Docker installation to finish:

```sh
ssh -i "$HOME/.ssh/loanconnect-demo-sydney" \
  -o StrictHostKeyChecking=accept-new \
  "ubuntu@$EC2_HOST" \
  'cloud-init status --wait'
```

Then copy the app files from the repository root:

```sh
ssh -i "$HOME/.ssh/loanconnect-demo-sydney" "ubuntu@$EC2_HOST" \
  'mkdir -p ~/loanconnect'
scp -i "$HOME/.ssh/loanconnect-demo-sydney" -r \
  app Dockerfile requirements.txt docker-compose.yml \
  docker-compose.aws.yml Caddyfile \
  "ubuntu@$EC2_HOST:~/loanconnect/"
```

Create a local environment file from the example. If `.env.aws` already exists,
edit that file instead of overwriting it:

```sh
if [ ! -e .env.aws ]; then cp .env.aws.example .env.aws; fi
chmod 600 .env.aws
openssl rand -hex 32
```

Run `openssl rand -hex 32` three times and enter the three distinct results in
`.env.aws` as `JWT_SECRET`, `AUTH_DB_PASSWORD`, and `LOAN_DB_PASSWORD`. Keep
the values private. The example sets `PUBLIC_HOSTNAME=loanconnect.viewdns.net`
and binds the gateway host port to loopback. The `.env.aws` file is excluded
from Git and should have mode `600`. Validate the Compose configuration locally:

```sh
docker compose --env-file .env.aws \
  -f docker-compose.yml -f docker-compose.aws.yml config --quiet
```

Copy the environment file separately; do not put secrets in the source files:

```sh
scp -i "$HOME/.ssh/loanconnect-demo-sydney" .env.aws \
  "ubuntu@$EC2_HOST:~/loanconnect/.env.aws"
```

On the instance, restrict the environment file permissions and validate the
Compose configuration before starting the services:

```sh
ssh -i "$HOME/.ssh/loanconnect-demo-sydney" "ubuntu@$EC2_HOST" \
  'chmod 600 ~/loanconnect/.env.aws &&
   cd ~/loanconnect &&
   docker compose --env-file .env.aws \
     -f docker-compose.yml -f docker-compose.aws.yml config --quiet'
```

Start the application over SSH:

```sh
ssh -i "$HOME/.ssh/loanconnect-demo-sydney" "ubuntu@$EC2_HOST"
```

On the EC2 instance:

```sh
cd ~/loanconnect
docker compose --env-file .env.aws \
  -f docker-compose.yml -f docker-compose.aws.yml up -d --build
docker compose --env-file .env.aws \
  -f docker-compose.yml -f docker-compose.aws.yml ps
```

Wait until the databases and application services report healthy. With public
DNS resolving to the EC2 address and inbound ports `80`/`443` allowed, Caddy
automatically obtains and renews an HTTPS certificate. Check the public
deployment from your Mac:

```sh
curl -fsS https://loanconnect.viewdns.net/health/ready
curl -fsSI https://loanconnect.viewdns.net/us
```

If HTTPS is not ready, inspect Caddy and gateway logs on the instance:

```sh
docker compose --env-file .env.aws \
  -f docker-compose.yml -f docker-compose.aws.yml logs -f caddy gateway
```

### 5. Remove the demo stack when finished

Deleting the CloudFormation stack deletes the EC2 instance and its root disk,
including the demo databases. Back up anything you intentionally need first;
use only fictitious test accounts and loan details.

```sh
aws cloudformation delete-stack \
  --stack-name loanconnect-demo \
  --region ap-southeast-2
aws cloudformation wait stack-delete-complete \
  --stack-name loanconnect-demo \
  --region ap-southeast-2
```

The imported EC2 key pair is separate from the stack and can be removed
separately when no longer needed. Review AWS Billing after cleanup.

This Compose deployment is a useful first step before trying self-managed K3s
or Amazon ECS. K3s avoids a managed control-plane fee, but still needs a VM and
uses some of its resources. ECS orchestration has no additional charge, but
its EC2 or Fargate compute still costs money. Managed Amazon EKS is another
option, but it has a separate per-cluster charge before worker nodes and other
resources; see [EKS pricing](https://aws.amazon.com/eks/pricing/) before
creating a cluster. For a later GitHub Actions deployment, prefer short-lived
AWS access through GitHub OIDC and an IAM role rather than storing long-lived
AWS access keys in GitHub secrets.

## Deploy to local Minikube

The Minikube manifests build no images by themselves. Build the image into
Minikube, create the namespace and secret, then apply the blue stack:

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

Wait until all five pods (gateway, auth service, loan service, and two database
pods) are ready. To access the app, run this in a separate terminal and keep it
running:

```sh
minikube service gateway -n loanconnect --url
```

Open the URL printed by Minikube. On macOS with the Docker driver, the command
creates a local tunnel; the URL works only while that command remains running.
The NodePort is `30080`, but accessing the Minikube node IP directly may not
work with every driver.

Check rollout, health, traffic, and logs:

```sh
kubectl get pods -n loanconnect
kubectl get deployments,services -n loanconnect
kubectl get endpointslices -n loanconnect \
  -l kubernetes.io/service-name=gateway
kubectl logs -n loanconnect deployment/loan-service
```

The database StatefulSets use 1 Gi persistent volume claims for local
development. Deleting the namespace also deletes its app resources and may
delete those claims; back up any data you need before teardown:

```sh
kubectl delete namespace loanconnect
```

## Blue-green deployment on Minikube

The stable `gateway` Service keeps the same address while its selector changes
between blue (`gateway`) and green (`gateway-green`). Green has its own gateway,
auth, and loan deployments and a preview Service. Both colors use the same
databases. The local manifests use one replica per color and are intended for
development, not production high availability.

### 1. Build and start green without changing user traffic

With blue already running, build the candidate image and apply the green
manifest:

```sh
minikube image build -t loanconnect:green .
kubectl apply -f k8s/minikube-green.yaml
kubectl rollout status deployment/auth-service-green -n loanconnect
kubectl rollout status deployment/loan-service-green -n loanconnect
kubectl rollout status deployment/gateway-green -n loanconnect
```

Preview green separately before promotion. In a separate terminal:

```sh
kubectl port-forward -n loanconnect \
  service/gateway-green-preview 8001:80
```

Check `http://localhost:8001/health/ready` and the regional pages, for example
`http://localhost:8001/uk`.

### 2. Promote green

Switch the stable Service selector only after the green rollout and preview
succeed:

```sh
kubectl patch service gateway -n loanconnect --type=json \
  -p='[{"op":"replace","path":"/spec/selector","value":{"app.kubernetes.io/name":"gateway-green"}}]'
kubectl get endpointslices -n loanconnect \
  -l kubernetes.io/service-name=gateway
```

The stable Service should now have a ready green gateway endpoint. Check the
health and web route through the stable Minikube service URL:

```sh
curl -fsS '<URL-printed-by-minikube-service>/health/ready'
curl -fsS -o /dev/null -w '%{http_code}\n' \
  '<URL-printed-by-minikube-service>/uk'
```

### 3. Roll back or retire blue

If blue is still deployed and green has a problem, point the stable Service
back to blue:

```sh
kubectl patch service gateway -n loanconnect --type=json \
  -p='[{"op":"replace","path":"/spec/selector","value":{"app.kubernetes.io/name":"gateway"}}]'
```

Keep the old color deployed until the new color is verified and rollback is no
longer needed. If you intentionally want to remove blue after promotion, delete
only its app workloads and services; do **not** delete the stable `gateway`
Service or either database:

```sh
kubectl delete deployment auth-service gateway loan-service -n loanconnect
kubectl delete service auth-service loan-service gateway-blue-preview -n loanconnect
```

Once a color is deleted, switching the selector back to it is not a rollback:
that color has no pods or services. Recreate and validate the old color before
attempting to switch traffic back. The checked-in manifests use fixed local
image tags (`loanconnect:dev` and `loanconnect:green`); use a unique
image tag for each release and update the inactive color's deployments before
promotion.
Keep the stable Service selector on the currently active color while preparing
the candidate.

In the current Minikube namespace, green is active and the blue app workloads
have been removed. The stable `gateway` Service and both databases remain. Do
not apply `k8s/minikube.yaml` to this live namespace without checking its
Service selector: that manifest selects blue traffic.

## Deploy to a cloud Kubernetes cluster

`k8s/deployment.yaml` is a single-color starting point. It expects two
externally managed PostgreSQL databases, an Ingress controller, a TLS secret,
and Kubernetes Secrets. It is not a production-ready blue-green release
pipeline.

Build and push the same app image used by each service:

```sh
docker build -t <registry>/<namespace>/loanconnect:<version> .
docker push <registry>/<namespace>/loanconnect:<version>
```

Replace the sample image (`ghcr.io/your-org/loanconnect:latest`) in
`k8s/deployment.yaml` with the pushed image. Create the namespace and provide
the secret keys expected by the manifest:

```sh
kubectl create namespace loanconnect
kubectl -n loanconnect create secret generic loanconnect-secrets \
  --from-literal='JWT_SECRET=<random-secret-at-least-32-characters>' \
  --from-literal='AUTH_DATABASE_URL=postgresql+psycopg://<user>:<password>@<host>:5432/<auth-db>?sslmode=require' \
  --from-literal='LOAN_DATABASE_URL=postgresql+psycopg://<user>:<password>@<host>:5432/<loan-db>?sslmode=require'
kubectl apply -n loanconnect -f k8s/deployment.yaml
```

Replace the example Ingress hostname and provision the referenced TLS secret
for your cluster and DNS. Use your cloud provider's secret manager, managed
PostgreSQL, backups, TLS, monitoring, and an ingress/load-balancer setup. For
production blue-green releases, deploy the inactive color separately, validate
it, and switch the stable Service selector only after it is ready. Ensure
database migrations are backward-compatible during the overlap. Add account
verification, abuse/rate limiting, privacy disclosures, and country-specific
legal and financial compliance controls before a public launch.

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
