Table of contents
--
- [Pods](#pods)
- [Services](#services)
  - [ClusterIP](#clusterip)
  - [NodePort](#nodeport)
  - [LoadBalancer](#loadbalancer)
  - [Ingress](#ingress)
    - [NGINX Ingress Controller](https://github.com/kubernetes/ingress-nginx)
- [Volumes](#volumes)
- [Namespaces](#namespaces)
- [Labels and Selectors](#labels-and-selectors)

&nbsp;

[top](#table-of-contents)

&nbsp;

Pods
--


&nbsp;

[top](#table-of-contents)

&nbsp;


Services 
--


In Kubernetes, there are three general approaches to exposing your application.

- Using a Kubernetes service of type [NodePort](https://kubernetes.io/docs/concepts/services-networking/service/#nodeport), which exposes the application on a port across each of your nodes
- Use a Kubernetes service of type [LoadBalancer](https://kubernetes.io/docs/concepts/services-networking/service/#loadbalancer), which creates an external load balancer that points to a Kubernetes service in your cluster
- Use a Kubernetes [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/) Resource

Read more on [Medium](https://blog.getambassador.io/kubernetes-ingress-nodeport-load-balancers-and-ingress-controllers-6e29f1c44f2d)

&nbsp;

### ClusterIP




[top](#table-of-contents)
&nbsp;

### NodePort



[top](#table-of-contents)
&nbsp;


### LoadBalancer


[top](#table-of-contents)
&nbsp;


### Ingress



&nbsp;

[top](#table-of-contents)

&nbsp;


Volumes
--


### [hostPath](https://kubernetes.io/docs/concepts/storage/volumes/#hostpath)
```yml
apiVersion: v1
kind: Pod
metadata:
  name: test-pd
spec:
  containers:
  - image: k8s.gcr.io/test-webserver
    name: test-container
    volumeMounts:
    - mountPath: /test-pd
      name: test-volume
  volumes:
  - name: test-volume
    hostPath:
      # directory location on host
      path: /data
      # this field is optional
      type: Directory
```



&nbsp;

[top](#table-of-contents)

&nbsp;


Namespaces
--


&nbsp;

[top](#table-of-contents)

&nbsp;


Labels and Selectors
--



&nbsp;

[top](#table-of-contents)

&nbsp;