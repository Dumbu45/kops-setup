# kops-setup
kopscluster setup
aws s3 ls
aws s3 mb s3://dumbu
export KOPS_STATE_STORE=s3://dumbu
kops create cluster --name minnu.k8.local --zones=us-east-2a,us-east-2b --master-count 1 --master-size c7i-flex.large --master-volume-size 20 --node-count 2 --node-size t3.micro --node-volume-size 15 --image= ami of linux or ubunutu o onother os 
kops delete cluster name --yes 
kubectl get nodes 
