The output of `service --status-all` lists the state of services controlled by System V.

The + indicates the service is running, - indicates a stopped service. You can see this by running `service SERVICENAME status` for a + and - service.

Some services are managed by Upstart. You can check the status of all Upstart services with `sudo initctl list`. Any service managed by Upstart will also show in the list provided by `service --status-all` but will be marked with a ?.

Reference: man service

