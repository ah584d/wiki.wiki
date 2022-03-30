####################### k8s ######################

https://kubernetes.io/docs/reference/kubectl/cheatsheet/


==========- yaml validation ===========
* kubectl apply/create/delete --validate=true --dry-run=true --filename=task.yaml

* reload any yaml file after file changed
 - kubectl apply -f file_name

=========== cluster ===========
* create cluster

 - kubectl create namespace name-example

 - kubectl cluster-info

* get context of K8s cluster
  - kubectl config current-context
  - kubectl config view

* list clusters
  - kubectl config get-clusters

=========== namespace ===========
* swith Namespace
  - kubectl config set-context --current --namespace=maverick3

* get all namespace Pods
  - kubectl get po --all-namespaces

=========== deployment ===========

 A deployment is a set of resources to be managed

 - [ A Kubernetes Deployment checks on the health of your Pod and restarts the Pod’s Container if it terminates.
    Deployments are the recommended way to manage the creation and scaling of Pods. ]

* create a deployment
	- kubectl create deployment hello-node --image=gcr.io/hello-minikube-zero-install/hello-node
	- kubectl create -f deployment.yml [ from file ]

* list deployments
  - kubectl get deployment

* expose a pod to external access via service
  - kubectl expose deployment deployement_tag_name --type=LoadBalancer [ --port=8080 if not defined in yaml ]
  - kubectl expose deployment deployement_tag_name --type=NodePort --port=8080
	  [ The --type=LoadBalancer flag indicates that you want to expose your Service outside of the cluster. ]
		[ --type=NodePort ]

* delete deployment
  - kubectl delete deployment hello-node

* delete Replica set
  - kubectl delete rs my_name

* change replica number
 -kubectl scale deploy myname --replicas=0
=========== secret ===========

* edit file /home/ah584d/.kube/config on target cluster, copy its content and create
 a new file named pass-config on app-master where your change the 127.0.0.1 ip, by the ip of the paas
 target cluster.  Save the file and do the following:

* create secret from file
 - kubectl create secret generic paas-remote-connection-west --from-file=./paas-config
  change port 28443-->6443

=========== ingress ===========

* display ingres controlelr logs to inspect incoming RequestStatus
 - kubectl logs -f app-nginx-ingress-controller-2ftbc -n kube-system --tail=100 |grep apione-grm

* display nginx configuration
 - kubectl exec -it -n kube-system nginx-ingress-controller-67956bf89d-fv58j cat /etc/nginx/nginx.conf

* change log level in ingress controller
 - kubectl edit ds -n kube-system  app-nginx-ingress-controller
   add --v=4 in last agr of 'args'
   and restart controller by kubectl delete
=========== service ===========

 [ A Kubernetes Service is an abstraction which defines a logical set of Pods and a policy by which to access them - sometimes called a micro-service.
 The set of Pods targeted by a Service is (usually) determined by a Label Selector ]

* creates service in cmd to expose a deployment:
  - kubectl expose deployment node-env-test-deployment --type=LoadBalancer

* get services
  - kubectl get services

* delete service
  - kubectl delete service hello-node

* get endpoints
  - kubectl get endpoints

=========== pod ===========

* list pods
 - kubectl get pods

* list pod and service STATUS
 - kubectl get pod,svc -n kube-system

* list pod status
 - kubectl describes pods pod_name

* display pod logs
 - kubectl logs pod-id

* get it pod
 - kubectl exec -it pod-name -- /bin/bash

* get ip of pod to access to it directly by wget
 - kubectl get po -o wide

* print logs
 - kubectl logs -f pod-id --tail 30

 * get containers list per pod
 - kubectl -n ah584d get pod my_pod_name -o jsonpath={.items[*].spec.containers[*].name}
=========== config map =========

When we update a value in config map, we need to make apply .
In order to get the change by the deployment we need to change the label in deployment file just above the pod, or to point to a new configmap.
The best practice is to consider configmap as immutable, and when we want to change something in the configmap, just create a new
config map and change the name of the config map in the deployment file.

* creates config map
  - kubectl create configmap avraham-config-map --from-env-file='./demo-env.properties'  [will be available in env in the container ]
  - kubectl create configmap avraham-config-map --from-file=configure-pod-container/configmap/kubectl/
* list existing config map definition
  - kubectl get configmap avraham-config-map -o yaml

* get a copy of an existing config map
 - kubectl get configmap demo-env -o yaml > demo-env-revised.yaml


=========== initcontainer ==========

* get log of init container
 - kubectl logs <pod-name> -c <init-container-name>
 - kubectl logs dddddd -c get-gitlab-and-pod-entrypoint

=========== minikube ===========

* ====> make sure you run === > minikube in IW network !!!!!! <=====
* ====> close VPN cisco vpn and restart computer before starting minikube
* ====> start docker daemon <======
* export NO_PROXY=localhost,127.0.0.1,192.168.99.0/24
* minikube start --docker-env no_proxy="localhost,127.0.0.1,192.168.39.1/24"
* ifconfig down & ifconfig
* minikube status

* install minikube on mac
 - brew cask install minikube

* upgrade minikube version on mac:
  - brew cask upgrade minikube

* create VM Minikube
  - minikube start -p name_of_my_virtual
  - if it does not work restart computer and try again again otherwise minikube delete/start
  - minikube start --docker-env=HTTP_PROXY=$HTTP_PROXY --docker-env HTTPS_PROXY=$HTTPS_PROXY --docker-env NO_PROXY=$NO_PROXY

* delete vm Minikube
  - minikube delete

* The minikube start command can be used to start your cluster.
 - restart vm first
 - minikube start/status
 - minikube dashboard
 - curl $(minikube service hello-node --url)

* Tell to minikube to publish image locally
 - eval $(minikube docker-env)

* expose service ip address in minikube
   - On Minikube, the LoadBalancer type makes the Service accessible through the minikube service command.
 	- minikube service hello-node
 	[ will open browser with access to pod ]

* Launch deployment in Minikube
 - minikube service node-env-test-deployment

 * close Cluster
   - minikube stop

* troubleshooting
   - Error restarting cluster: restarting kube-proxy: waiting for kube-proxy to be up for configmap update: timed out waiting for the condition
   ==> sudo minikube stop; minikube delete; minikube start
   - if minikube does not start : rm -rf .minikube from user path_to_folder
   - run minikube logs