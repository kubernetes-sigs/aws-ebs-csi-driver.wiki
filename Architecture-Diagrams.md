High level Components Diagram and its interfaces:
![]( https://github.com/kubernetes-sigs/aws-ebs-csi-driver/blob/master/docs/imgs/components.png )

Runtime Deployment of the Driver:
![]( https://github.com/kubernetes-sigs/aws-ebs-csi-driver/blob/master/docs/imgs/runtime-deployment.png )

From above, EBS CSI driver controller service is deployed as stateful set and node service is deployed as daemon set.