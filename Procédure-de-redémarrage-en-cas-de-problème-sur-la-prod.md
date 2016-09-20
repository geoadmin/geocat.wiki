In case of problem with the prod, we restart tomcat. Before restarting the tomcat instance, please do that:
```
sudo -u tomcat jstack `pidof java` > stack.txt
```