For sites that wish to have many users rww-play comes with a subdomain Container.
Any directory created in that container will be accessible by URLs where the name of
the container is a subdomain of the parent domain. So

```scala
> run -Dhttps.port=8443 -Dhttps.trustStore=noCA -Drww.subdomains=true -Dakka.loglevel=DEBUG -Dakka.debug.receive=on -Dsmtp.password=XXXXX
```

== Some prerequists ==

* Your router needs to have subdomains enabled ( reference needed )
* your CA certificate needs to suport multiple subdomains