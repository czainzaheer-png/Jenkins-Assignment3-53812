# Contour Works

A fictional field software studio. Open index.html locally to preview the site.
Deployment requires Docker Linux containers, Jenkins with Git, Git client and
Pipeline plugins, command-line Git, and Nginx. Use the sandboxed Scripted
Pipeline in Assignment3-Website-Deployment on the trusted built-in node.
Disable concurrent builds. Checkout main, check the heading and atomically
publish index.html to /var/jenkins_home/site53812. Mount only site53812
read-only at /usr/share/nginx/html in Nginx. Browse http://localhost:9090/.
Use a manual baseline, then timer H/2 * * * *, then only Poll SCM * * * * *.
