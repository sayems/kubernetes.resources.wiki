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


[top](#table-of-contents)
&nbsp;

Pods
--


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


[top](#table-of-contents)
&nbsp;


Volumes
--



[top](#table-of-contents)
&nbsp;


Namespaces
--


[top](#table-of-contents)
&nbsp;

Labels and Selectors
--


[top](#table-of-contents)
&nbsp;