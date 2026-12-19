# 36. Lab Services
#### Command
```bash
kubectl get node -o wide
```
#### Command output
```bash
NAME                   STATUS   ROLES           AGE     VERSION   INTERNAL-IP    EXTERNAL-IP   OS-IMAGE                         KERNEL-VERSION                   CONTAINER-RUNTIME
cka-kodekloud-00       Ready    control-plane   4h51m   v1.37.0   192.168.49.2   <none>        Debian GNU/Linux 12 (bookworm)   7.2.11-300.fc45.x86_64 (amd64)   containerd://2.3.4
cka-kodekloud-00-m02   Ready    <none>          4h51m   v1.37.0   192.168.49.3   <none>        Debian GNU/Linux 12 (bookworm)   7.2.11-300.fc45.x86_64 (amd64)   containerd://2.3.4
cka-kodekloud-00-m03   Ready    <none>          4h50m   v1.37.0   192.168.49.4   <none>        Debian GNU/Linux 12 (bookworm)   7.2.11-300.fc45.x86_64 (amd64)   containerd://2.3.4
```
#### Command
```bash
curl --silent --show-error --location --url 'http://192.168.49.4:32767'
```
#### Command output
```html
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, nginx is successfully installed and working.
Further configuration is required for the web server, reverse proxy, 
API gateway, load balancer, content cache, or other features.</p>

<p>For online documentation and support please refer to
<a href="https://nginx.org/">nginx.org</a>.<br/>
To engage with the community please visit
<a href="https://community.nginx.org/">community.nginx.org</a>.<br/>
For enterprise grade support, professional services, additional 
security features and capabilities please refer to
<a href="https://f5.com/nginx">f5.com/nginx</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
```