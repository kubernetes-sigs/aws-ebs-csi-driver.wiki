High level Components Diagram and its interfaces:
![]( https://github.com/kubernetes-sigs/aws-ebs-csi-driver/blob/master/docs/imgs/components.png )

Runtime Deployment of the Driver:
![]( https://github.com/kubernetes-sigs/aws-ebs-csi-driver/blob/master/docs/imgs/runtime-deployment.png )

From above, EBS CSI driver is along side external provisioner, external attacher and driver-registrar as a Pod. Both external provisioner and external attacher pod is deployed as daemon set that is responsible for volume creation and attachment; and driver-registrar is deployed as stateful set that is responsible for volume staging and mounting.