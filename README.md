<p align="center">
  <img src="images/banner.png" alt="SpareCar: full-stack car parts store on self-managed Kubernetes" width="100%">
</p>

# SpareCar: Car Parts Marketplace

A full-stack online store for car spare parts, with the **infrastructure to run it on AWS**. The storefront is a React and TypeScript app, the API is Node.js with Express and MongoDB, and **Terraform** builds a two-AZ VPC with a self-managed **kubeadm Kubernetes cluster** on EC2 behind a Network Load Balancer.

![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat&logo=terraform&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat&logo=amazonaws&logoColor=white)

> The Kubernetes cluster is **self-managed with kubeadm on EC2**, not Amazon EKS.

## Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Repository Structure](#repository-structure)
- [Run the App Locally](#run-the-app-locally)
- [Deploy the Infrastructure](#deploy-the-infrastructure)
- [My Contribution](#my-contribution)
- [Security](#security)
- [Roadmap](#roadmap)

## Features

**Storefront (React)**
- Product catalog with filters, product cards and a filter sidebar
- Cart and checkout
- Sign in with email, or with Google, Facebook or Microsoft
- Admin area: dashboard, analytics, products, categories, orders, customers, reviews and shipping pages
- Customer support, FAQ, contact and about pages
- Map components for location input and live map
- Arabic and English product names (`arabicName` on products)

**API (Node.js and Express)**
- JWT authentication with httpOnly session cookies, bcrypt password hashing
- OAuth login through Passport (Google, Facebook, Microsoft)
- Customer and admin roles
- Product CRUD, featured products, category list
- User profile endpoints
- Health endpoint at `/api/health`

**Infrastructure (Terraform and kubeadm)**
- Two Availability Zones, public and private subnets, NAT gateway per AZ
- Public NLB for the app and the Kubernetes API, internal ALB in front of the workers
- Two control-plane nodes and one worker Auto Scaling Group per AZ
- Bastion hosts, SSM access, IAM roles and security groups
- Calico networking, ingress-nginx on NodePort `32080`, metrics-server
- Namespaces `app-ns`, `data-ns` and `monitoring`
- Container logs shipped to CloudWatch with Fluent Bit

## Architecture

<p align="center">
  <img src="images/architecture.png" alt="AWS infrastructure diagram" width="100%">
</p>

Application traffic:
`Internet -> public NLB (80/443) -> internal ALB -> worker NodePort 32080 -> ingress-nginx -> Kubernetes services`

Administration:
`Admin IP -> public NLB 6443 -> Kubernetes API on the private control-plane nodes`

The public NLB DNS name is also the `controlPlaneEndpoint` used by `kubeadm init` and the join steps, so all nodes reach the Kubernetes API through it.

HTTPS listeners on the NLB and the internal ALB are created only when an ACM certificate ARN is set (`acm_certificate_arn`, default `null`). The code is infrastructure as code and this README does not state that it was deployed.

Private subnets reach the internet through the NAT gateway in the same AZ.

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Front end | React, TypeScript, Vite, Tailwind CSS, shadcn/ui, React Router, TanStack Query, Zustand, Recharts |
| Back end | Node.js, Express, Mongoose, Passport, JSON Web Tokens, bcryptjs |
| Database | MongoDB |
| Auth providers | Google, Facebook, Microsoft, Firebase Auth on the client |
| Infrastructure as code | Terraform (VPC, subnets, NAT, NLB, ALB, EC2, Auto Scaling, IAM) |
| Kubernetes | kubeadm, containerd, Calico, ingress-nginx, metrics-server |
| Logging | Fluent Bit to CloudWatch Logs |
| Configuration | Ansible playbook and roles for node setup |

## Repository Structure

```text
Spare-car/
├── Front-End/                 # React + TypeScript storefront and admin area
├── Back-End/                  # Express API
│   ├── routes/                # auth, products, user
│   ├── models/                # User, Product
│   ├── middleware/            # auth, NoSQL injection protection
│   └── utils/                 # seed scripts
├── terraform/                 # AWS infrastructure
├── kubeadm-declarative/       # kubeadm configs and base manifests
├── spare-car-k8s-cluster/     # cluster design, kubeadm files, add-on manifests
├── Ansible/k8s-cluster/       # node preparation roles
└── images/
```

## Run the App Locally

Requirements: Node.js 18 or newer and a MongoDB instance.

**Back end**

```bash
cd Back-End
npm install
# create Back-End/.env with MONGODB_URI, SESSION_SECRET, a JWT secret, FRONTEND_URL and your OAuth keys
npm run seed             # load sample products
npm run dev              # API on http://localhost:5000
```

**Front end**

```bash
cd Front-End
npm install
npm run dev              # http://localhost:5173
```

API base URL is `http://localhost:5000/api`. Check it with `GET /api/health`.

### API overview

| Area | Endpoints |
| --- | --- |
| Auth | `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/auth/verify`, OAuth: `/api/auth/google`, `/facebook`, `/microsoft` |
| Products | `GET /api/products`, `GET /api/products/:id`, `GET /api/products/featured/list`, `GET /api/products/categories/list`, `POST` / `PUT` / `DELETE` for admin changes |
| Users | `GET` and `PUT /api/user/profile`, `DELETE /api/user/account`, `GET /api/user/all` |
| Health | `GET /api/health` |

## Deploy the Infrastructure

Prerequisites: AWS credentials, Terraform, and your public IP for the admin allow-list.

```bash
cd terraform
cp terraform.tfvars.example terraform.tfvars
# edit terraform.tfvars: set admin_cidrs to YOUR_PUBLIC_IP/32, optionally key_name
terraform init
terraform plan
terraform apply
```

Terraform prints `application_url`, `kubernetes_api_endpoint`, the NLB DNS name, bastion IPs and the control-plane and worker names. The first control plane runs `kubeadm init`, installs Calico, creates the namespaces and installs ingress-nginx.

Check the cluster from a control-plane node:

```bash
sudo kubectl --kubeconfig=/etc/kubernetes/admin.conf get nodes -o wide
sudo kubectl --kubeconfig=/etc/kubernetes/admin.conf get pods -A
```

If you build the cluster by hand instead, the files in `kubeadm-declarative/` and `spare-car-k8s-cluster/` hold the kubeadm configs, namespaces, metrics-server, the ingress NodePort service and the CloudWatch Fluent Bit manifest. Replace the `REPLACE_WITH_...` placeholders first.

> NAT gateways, load balancers, EC2 and EBS cost money. Run `terraform destroy` when you finish.

## My Contribution

I owned the infrastructure and platform side of this project:

- **Terraform:** the two-AZ VPC, subnets, NAT gateways, bastion hosts, Network Load Balancer, internal ALB, control plane instances and worker Auto Scaling Groups
- **Ansible:** node preparation for the Kubernetes machines
- **kubeadm cluster:** control planes with Calico networking, namespaces, ingress-nginx exposed on a NodePort, metrics-server
- **Logging:** Fluent Bit shipping container logs to CloudWatch

The React front end and the Node/Express back end were written by another developer. I worked with them on troubleshooting the application while it ran on the cluster.

## Security

Implemented:
- Passwords hashed with bcrypt, JWT authentication, httpOnly session cookies
- `express-mongo-sanitize` plus a filter that rejects objects in request fields, against NoSQL operator injection
- CORS limited to the configured front-end origin
- Kubernetes API reachable only from the admin CIDR, nodes in private subnets, SSM Session Manager access

Known gaps and next steps are in the roadmap below.

## Roadmap

- Protect the product create, update and delete routes with the admin auth middleware
- Add Dockerfiles for the front end and back end, and fill in `docker-compose.yml` for local development
- Add a CI pipeline (lint, build, test, image scan) and a CD step to the cluster
- Add Prometheus and Grafana in the `monitoring` namespace
- Move the Firebase config and the API base URL into environment variables
- Add automated tests for the API
- Move MongoDB to a managed service or a StatefulSet with backups
- Add TLS with an ACM certificate on the load balancer
