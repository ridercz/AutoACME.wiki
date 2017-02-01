## Features and Principles

## Deployment Duide
1. **Prerequisites**
    1. Install [URL Rewrite](https://www.iis.net/downloads/microsoft/url-rewrite) module for IIS
    1. Install [Application Request Routing](https://www.iis.net/downloads/microsoft/application-request-routing) module for IIS
    1. Install [Centralized SSL Certificate](https://www.iis.net/learn/get-started/whats-new-in-iis-8/iis-80-centralized-ssl-certificate-support-ssl-scalability-and-manageability) support to IIS
1. **Configuration**
    1. Configure web site for handling of ACME challenges
    1. Configure rewriting rule for handling of ACME challenges
    1. Configure Centralized certificate store
    1. Configure AutoACME using the `autoacme initcfg` command
1. **HTTPS setup**
    1. Request and receive certificate from Let's Encrypt
    1. Configure IIS to use the certificate
1. **Maintenance**
    1. Renewing certificates nearing expiration
    1. Removing stale certificates and keys
    1. Synchronization with IIS