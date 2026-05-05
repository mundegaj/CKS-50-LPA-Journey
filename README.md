# CKS-50-LPA-Journey
**Goal** 45 Days me CKS + Crossplane
**Start Date** 06-may-2026
**fix broken apiserver**
**Time** 1:30 AM to 2:47AM IST
**errors fixed**
edited /etc/kubernetes/manifests/kube-apiserver.yaml
1 changed metadata;  to metadata:
2 changed --authorization-mode-wrong=Node,RBAC to --authorization-mode=Node,RBAC
3.changed --tls-cert-file=/etc/kubernetes/pki/apiserver-wrong.crt to --tls-cert-file=/etc/kubernetes/pki/apiserver.crt

watch crictl ps
kubectl get pod -n kube-system

if kubeapi pods are not seen run below 2 commands and check again
