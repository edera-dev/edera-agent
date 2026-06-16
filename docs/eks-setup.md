# EKS storage setup

The realistic example uses a `PersistentVolumeClaim`. On a current EKS cluster,
dynamic block provisioning does **not** work out of the box:

- The default `gp2` StorageClass uses the in-tree `kubernetes.io/aws-ebs`
  provisioner, which has been removed from upstream Kubernetes.
- The EBS CSI driver, which replaces it, is not installed by default.

The result: PVCs stay `Pending` indefinitely. This page installs the EBS CSI
driver and sets a `gp3` StorageClass as the default.

These commands assume `aws` and `eksctl` are configured against your cluster.
Set your cluster name and region:

```sh
export CLUSTER=testing
export REGION=us-west-2
```

## 1. Associate an IAM OIDC provider (idempotent)

IRSA (IAM Roles for Service Accounts) needs an IAM OIDC provider for the cluster.

```sh
eksctl utils associate-iam-oidc-provider \
  --cluster "$CLUSTER" --region "$REGION" --approve
```

## 2. Create the EBS CSI driver IAM role

```sh
eksctl create iamserviceaccount \
  --name ebs-csi-controller-sa \
  --namespace kube-system \
  --cluster "$CLUSTER" \
  --region "$REGION" \
  --role-name "AmazonEKS_EBS_CSI_DriverRole_${CLUSTER}" \
  --role-only \
  --attach-policy-arn arn:aws:iam::aws:policy/service-role/AmazonEBSCSIDriverPolicy \
  --approve
```

## 3. Install the EBS CSI driver addon

```sh
ROLE_ARN=$(aws iam get-role \
  --role-name "AmazonEKS_EBS_CSI_DriverRole_${CLUSTER}" \
  --query 'Role.Arn' --output text)

eksctl create addon \
  --name aws-ebs-csi-driver \
  --cluster "$CLUSTER" \
  --region "$REGION" \
  --service-account-role-arn "$ROLE_ARN" \
  --force

# Wait until ACTIVE
aws eks describe-addon --cluster-name "$CLUSTER" --region "$REGION" \
  --addon-name aws-ebs-csi-driver --query 'addon.status' --output text
```

> EKS also supports EKS Pod Identity as a newer alternative to IRSA. If you
> prefer it, run `eksctl utils migrate-to-pod-identity` after the addon is
> created, or create the addon with a pod identity association instead of the
> service-account role ARN.

## 4. Create a default gp3 StorageClass

```sh
kubectl apply -f docs/gp3-storageclass.yaml

# If gp2 is currently marked default, demote it:
kubectl patch storageclass gp2 \
  -p '{"metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"false"}}}'

kubectl get storageclass
# gp3 (default)   ebs.csi.aws.com   ...
```

## Verify

```sh
kubectl get pods -n kube-system -l app.kubernetes.io/name=aws-ebs-csi-driver
kubectl get csidrivers | grep ebs
```

A PVC using `gp3` should now bind once a consuming pod is scheduled
(`volumeBindingMode: WaitForFirstConsumer`).
