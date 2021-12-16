# Welcome to the theia-cloud wiki!

# What's the Theia Cloud? 

It's about fast workspaces for IDEs based on Theia. Theia is fast per se, fast here means fast workspace launch times with massive scalability.

Take a single instance Theia environment that works on an individuals server. How can that be served to a mass market with super quick start up?

Eclipse solves a superset of the problem but suffers from start up that is too slow. Gitpod is a close source service that serves workspaces and it does this in a performant way. Both Che and Gitpod leverage Kubernetes for scale.

Theia Cloud is a light weight workspace management capability the marries: Theia, an OAUTH2 based authentication and authorisation capability, and Kubernetes.

The result is highly scalable Theia based IDEs each IDE type underpinned by a Kubernetes service wth readied pods.

# Quick-win strawman

To provide the facility for a dev to login to a provisioned C++ dev env within 5 seconds.

## Specific technology for strawman
* Theia IDE supporting Clangd-9 on Debian 10
* IDE embodied as a Kubernetes service (and deployment)
* KeyCloak as OAUTH2 provider
* KeyCloak-proxy
* Kubernetes labels as means to 'reserve and provision' an active pod for user session
