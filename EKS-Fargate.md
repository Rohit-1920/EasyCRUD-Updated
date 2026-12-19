<div align="center">

# 🚀 Amazon EKS Cluster with AWS Fargate
### Console (UI) Only Guide, Updated for the New EKS Console

![AWS](https://img.shields.io/badge/AWS-EKS-FF9900?logo=amazonaws&logoColor=white)
![Compute](https://img.shields.io/badge/Compute-Fargate-232F3E?logo=amazonaws&logoColor=white)
![Method](https://img.shields.io/badge/Method-Console%20UI%20Only-blue)
![Level](https://img.shields.io/badge/Level-Beginner-brightgreen)

**No servers to manage. No CLI required. Just click, review, create.**

</div>

---

## 📑 Table of Contents

1. [What You Will Build](#-what-you-will-build)
2. [⚠️ Important: What Changed in the New Console](#️-important-what-changed-in-the-new-console)
3. [Prerequisites](#-prerequisites)
4. [Step 1: Create the Cluster IAM Role](#-step-1-create-the-cluster-iam-role)
5. [Step 2: Create the Fargate Pod Execution Role](#-step-2-create-the-fargate-pod-execution-role)
6. [Step 3: Create a VPC with Private Subnets](#-step-3-create-a-vpc-with-private-subnets)
7. [Step 4: Create the EKS Cluster (Auto Mode OFF)](#-step-4-create-the-eks-cluster-auto-mode-off)
8. [Step 5: Create the Fargate Profiles](#-step-5-create-the-fargate-profiles)
9. [Step 6: Make CoreDNS Run on Fargate](#-step-6-make-coredns-run-on-fargate)
10. [Step 7: Verify Everything Works](#-step-7-verify-everything-works)
11. [Troubleshooting](#-troubleshooting)
12. [Cleanup (Avoid Surprise Bills)](#-cleanup-avoid-surprise-bills)
13. [Cheat Sheet](#-cheat-sheet)

---

## 🎯 What You Will Build

A **serverless Kubernetes cluster**: AWS runs the control plane (EKS) *and* the compute (Fargate). You never create or patch an EC2 worker node.

```mermaid
flowchart TB
    U([👤 You: AWS Console]) --> EKS

    subgraph AWS["☁️ AWS Region"]
        EKS["🎛️ EKS Control Plane<br/>(managed by AWS)"]
        subgraph VPC["🌐 VPC"]
            subgraph PRIV["🔒 Private Subnets (2 AZs)"]
                F1["⚡ Fargate Pod<br/>CoreDNS"]
                F2["⚡ Fargate Pod<br/>Your App"]
            end
            subgraph PUB["🌍 Public Subnets"]
                NAT["🚪 NAT Gateway"]
            end
        end
        IAM1["🔑 Cluster IAM Role"]
        IAM2["🔑 Pod Execution Role"]
    end

    EKS --> F1
    EKS --> F2
    PRIV --> NAT
    IAM1 -.-> EKS
    IAM2 -.-> F1
    IAM2 -.-> F2
```

| Component | Purpose |
|---|---|
| **Cluster IAM Role** | Lets EKS manage AWS resources for your cluster |
| **Pod Execution Role** | Lets Fargate pull images and write logs for your pods |
| **VPC + private subnets** | Fargate pods **only** run in private subnets |
| **NAT Gateway** | Lets private pods pull container images from the internet |
| **Fargate Profiles** | Rules that decide *which pods* run on Fargate |

---

## ⚠️ Important: What Changed in the New Console

> **Read this first. It is the #1 reason people get stuck.**

The EKS console now has two creation paths:

| Option | What it does | Use it for Fargate? |
|---|---|---|
| **Quick configuration (EKS Auto Mode)** | Creates the cluster with AWS-managed EC2 compute (Auto Mode) | ❌ **No** |
| **Custom configuration** | Lets you choose your own compute settings | ✅ **Yes** |

**To use Fargate you must:**

1. Choose **Custom configuration**, **and**
2. **Turn OFF "Use EKS Auto Mode"**.

Fargate profiles are added **after** the cluster exists, from the cluster's **Compute** tab.

> 💡 Console labels are updated by AWS from time to time. If a button name differs slightly, look for the closest match. The flow stays the same.

---

## ✅ Prerequisites

- [ ] An AWS account
- [ ] An IAM user or role with permissions for **EKS, EC2/VPC, and IAM** (`AdministratorAccess` is fine for a learning account)
- [ ] Your **Region** chosen (top-right corner of the console). Use the **same Region for every step**
- [ ] ~30 minutes ⏱️

> 💰 **Cost warning:** The EKS control plane, the NAT Gateway, and Fargate pods are all **billed**. They are not in the Free Tier. Follow the [Cleanup](#-cleanup-avoid-surprise-bills) section when you finish.

---

## 🔑 Step 1: Create the Cluster IAM Role

1. Open the **IAM Console** → **Roles** → **Create role**.
2. **Trusted entity type:** `AWS service`.
3. **Use case:** search and select **EKS**, then choose **EKS - Cluster**. Click **Next**.
4. Confirm the policy **`AmazonEKSClusterPolicy`** is attached. Click **Next**.
5. **Role name:** `myEKSClusterRole`
6. Click **Create role** ✅

---

## 🔑 Step 2: Create the Fargate Pod Execution Role

1. In the **IAM Console** → **Roles** → **Create role**.
2. **Trusted entity type:** `AWS service`.
3. **Use case:** select **EKS**, then choose **EKS - Fargate pod**. Click **Next**.
4. Confirm the policy **`AmazonEKSFargatePodExecutionRolePolicy`** is attached. Click **Next**.
5. **Role name:** `myEKSFargatePodExecutionRole`
6. Click **Create role** ✅

> 📝 This role is what Fargate uses to pull images from ECR and send logs. It is **not** the role your application code uses to call AWS APIs.

---

## 🌐 Step 3: Create a VPC with Private Subnets

Fargate pods run **only in private subnets**, so we need a VPC that has them.

1. Open the **VPC Console** → **Create VPC**.
2. Select **VPC and more** (this builds subnets, route tables, and gateways for you).
3. Fill in:

| Setting | Value |
|---|---|
| Name tag auto-generation | `eks-fargate` |
| IPv4 CIDR block | `10.0.0.0/16` |
| Number of Availability Zones | **2** |
| Number of public subnets | **2** |
| Number of private subnets | **2** |
| NAT gateways | **In 1 AZ** (cheapest, fine for learning) |
| VPC endpoints | None |
| **Enable DNS hostnames** | ✅ Checked |
| **Enable DNS resolution** | ✅ Checked |

4. Click **Create VPC** and wait for all steps to turn green (NAT Gateway takes a few minutes).

> 🏭 **Production tip:** Use **one NAT Gateway per Availability Zone** so an AZ outage does not cut off your pods.

---

## ☸️ Step 4: Create the EKS Cluster (Auto Mode OFF)

1. Open the **Amazon EKS Console** → **Clusters** → **Create cluster**.
2. Under **Configuration options**, select **Custom configuration**.
3. **Turn OFF** the **Use EKS Auto Mode** toggle. ⛔

### 4.1 Configure cluster

| Field | Value |
|---|---|
| **Name** | `my-fargate-cluster` |
| **Cluster IAM role** | `myEKSClusterRole` (use the refresh icon if it is not listed) |
| **Kubernetes version** | Keep the default (latest standard support) |
| **Cluster access** | Keep the default (EKS API, with *Allow cluster administrator access* for you) |

Click **Next**.

### 4.2 Specify networking

| Field | Value |
|---|---|
| **VPC** | `eks-fargate-vpc` (the one from Step 3) |
| **Subnets** | Select **all four** subnets (2 public + 2 private) |
| **Security groups** | Leave empty (EKS creates one) |
| **IP family** | IPv4 |
| **Cluster endpoint access** | **Public and private** (easiest for learning) |

> ⚠️ You **cannot change the VPC** after the cluster is created.

Click **Next**.

### 4.3 Configure observability
Optional. Turn on **Control plane logging** (API server, Audit) if you want logs. Click **Next**.

### 4.4 Select add-ons
Keep the defaults (**CoreDNS**, **kube-proxy**, **Amazon VPC CNI**). Click **Next**.

### 4.5 Configure add-on settings
Keep the defaults. Click **Next**.

### 4.6 Review and create
Click **Create** 🎉

⏳ Wait about **10-15 minutes** until **Status = Active**.

---

## ⚡ Step 5: Create the Fargate Profiles

A **Fargate profile** tells EKS: *"Pods matching this namespace and label go to Fargate."*

You need **two** profiles: one for the system (CoreDNS) and one for your apps.

### 5.1 Profile for system pods (CoreDNS)

1. Open your cluster `my-fargate-cluster` → **Compute** tab.
2. Under **Fargate profiles**, click **Add Fargate profile**.
3. **Configure Fargate profile:**

| Field | Value |
|---|---|
| **Name** | `fp-kube-system` |
| **Pod execution role** | `myEKSFargatePodExecutionRole` |
| **Subnets** | Only the **private** subnets (remove any public subnet) |

4. Click **Next**.
5. **Configure pod selection:**

| Field | Value |
|---|---|
| **Namespace** | `kube-system` |
| **Match labels** (optional) | Key: `k8s-app`, Value: `kube-dns` |

6. Click **Next** → **Create** ✅

### 5.2 Profile for your applications

Repeat the same flow:

| Field | Value |
|---|---|
| **Name** | `fp-default` |
| **Pod execution role** | `myEKSFargatePodExecutionRole` |
| **Subnets** | Private subnets only |
| **Namespace** | `default` (add more namespaces if you want, for example `dev`) |

Wait until both profiles show **Active**.

> 📝 **Good to know:** Fargate profiles **cannot be edited**. To change one, create a new profile and delete the old one. Also, wait for any profile in *Deleting* status to finish before creating another.

---

## 🧭 Step 6: Make CoreDNS Run on Fargate

On a cluster with **no EC2 nodes**, the CoreDNS pods stay `Pending` because they are set to run on EC2 by default. You can fix this from the console, with no CLI.

1. Open your cluster → **Add-ons** tab.
2. Select **CoreDNS** → **Edit**.
3. Expand **Optional configuration settings**.
4. In **Configuration values**, enter:

```json
{
  "computeType": "Fargate"
}
```

5. Click **Save changes**.

EKS will redeploy CoreDNS on Fargate. This takes a few minutes because each pod gets its own Fargate microVM.

> ℹ️ If the add-on edit page does not show **Configuration values** in your console version, you can instead delete the stuck CoreDNS pods from the **Resources** tab (see Troubleshooting) so they are rescheduled onto the `fp-kube-system` profile.

---

## 🔍 Step 7: Verify Everything Works

All checks can be done in the console:

1. **Cluster → Resources tab → Workloads → Pods**
   - Namespace `kube-system`: two **coredns** pods should be **Running** ✅
2. **Cluster → Compute tab → Nodes**
   - You will see nodes named like `fargate-ip-10-0-x-x...`. These are your Fargate "nodes" (one per pod). 🎊
3. **Cluster → Compute tab → Fargate profiles**
   - `fp-kube-system` and `fp-default` both **Active**.

### 🧪 Optional: Run a test app (uses CloudShell)

If you want to see a real pod land on Fargate, open **AWS CloudShell** (the terminal icon in the console's top bar):

```bash
aws eks update-kubeconfig --name my-fargate-cluster --region <your-region>
kubectl create deployment hello --image=nginx
kubectl get pods -o wide
```

The node name will start with `fargate-ip-...`, which proves the pod is running on Fargate.

---

## 🛠️ Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| CoreDNS pods stuck in **Pending** | CoreDNS not set to run on Fargate | Do [Step 6](#-step-6-make-coredns-run-on-fargate); confirm `fp-kube-system` is **Active** |
| Can't find **Create recommended role** buttons | You are on an Auto Mode path | Confirm **Custom configuration** is selected and **Use EKS Auto Mode** is **OFF**, then create roles in IAM manually (Steps 1-2) |
| Fargate profile creation fails on subnets | A public subnet was selected | Choose **private subnets only** |
| Pods stuck in `ContainerCreating` or `ImagePullBackOff` | Private subnets have no route to pull images | Check the private route table has a `0.0.0.0/0` route to the **NAT Gateway** |
| Pod doesn't land on Fargate | Namespace or labels don't match any profile | Add a profile for that namespace (profiles can't be edited, so create a new one) |
| Can't create a new Fargate profile | Another profile is in **Deleting** state | Wait for deletion to finish |
| Role not listed in dropdown | Role was just created | Click the **refresh** icon next to the dropdown |
| Can't see cluster resources in the console | Your IAM identity has no cluster access | Make sure you created the cluster with your own identity, or add an **access entry** under the cluster's **Access** tab |

---

## 🧹 Cleanup (Avoid Surprise Bills)

Delete in **this order** (resources depend on each other):

1. ❌ **Fargate profiles**: Cluster → Compute → select each profile → **Delete** (wait until fully gone)
2. ❌ **EKS cluster**: Clusters → select → **Delete**
3. ❌ **NAT Gateway**: VPC Console → NAT gateways → **Delete**, then **release the Elastic IP** (Elastic IPs → Release)
4. ❌ **VPC**: VPC Console → Your VPCs → `eks-fargate-vpc` → **Delete VPC**
5. ❌ **IAM roles**: `myEKSClusterRole` and `myEKSFargatePodExecutionRole`

> 💡 Any load balancers created by your apps must also be deleted before the VPC will delete.

---

## 📌 Cheat Sheet

```text
1. IAM  → Role "EKS - Cluster"      → AmazonEKSClusterPolicy
2. IAM  → Role "EKS - Fargate pod"  → AmazonEKSFargatePodExecutionRolePolicy
3. VPC  → "VPC and more" → 2 AZ, 2 public + 2 private, 1 NAT
4. EKS  → Create cluster → CUSTOM configuration → Auto Mode OFF
5. EKS  → Compute → Add Fargate profile (private subnets only)
           • kube-system  (label k8s-app=kube-dns)
           • default
6. EKS  → Add-ons → CoreDNS → Edit → {"computeType":"Fargate"}
7. Verify pods Running → Cleanup when done
```

---

<div align="center">

### ⭐ If this guide helped you, give it a star!

Made with ☁️ for cloud learners everywhere.

</div>
