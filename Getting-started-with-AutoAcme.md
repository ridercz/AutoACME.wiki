1. **Prerequisites**
    1. Windows Server 2012 or newer
    1. Install [URL Rewrite](https://www.iis.net/downloads/microsoft/url-rewrite) module for IIS
    1. Install [Application Request Routing](https://www.iis.net/downloads/microsoft/application-request-routing) module for IIS
    1. Install [Centralized SSL Certificate](https://www.iis.net/learn/get-started/whats-new-in-iis-8/iis-80-centralized-ssl-certificate-support-ssl-scalability-and-manageability) support to IIS
1. **Configuration**
    1. Configure Centralized certificate store
    1. Configure web site for handling of ACME challenges
    1. Configure rewriting rule for handling of ACME challenges
    1. Configure AutoACME using the `autoacme initcfg` command
1. **HTTPS setup**
    1. Request and receive certificate from Let's Encrypt
    1. Configure IIS to use the certificate
1. **Maintenance**
    1. Renewing certificates nearing expiration
    1. Removing stale certificates and keys
    1. Synchronization with IIS

## Prerequisites
The application is designed for Windows Server 2012 and IIS 8.0 and newer. Install the following IIS components:
* [URL Rewrite](https://www.iis.net/downloads/microsoft/url-rewrite)
* [Application Request Routing](https://www.iis.net/downloads/microsoft/application-request-routing)
* [Centralized SSL Certificates](https://www.iis.net/learn/get-started/whats-new-in-iis-8/iis-80-centralized-ssl-certificate-support-ssl-scalability-and-manageability)
You may use [Microsoft Web Platform Installer](https://microsoft.com/web/platform) to install them at once.

## Configuration
The initial configuration is quite complex, but you would need to do it only once.

### Configure Centralized certificate store
* Create folder where you want to store your PFX files (ie. `C:\CertStore\PFX`).
* Create (local or domain) user account who would have rights to manage contents of the above folder (ie. `CentCertUser`).
* Assign NTFS read, write and delete (or full control) rights to the folder for the user.
* Install [Centralized SSL Certificate](https://www.iis.net/learn/get-started/whats-new-in-iis-8/iis-80-centralized-ssl-certificate-support-ssl-scalability-and-manageability)
* Run IIS Manager and on server level select the *Centralized certificates* icon.
* Click *Edit Feature Setting* in right sidebar.
    * Check *Enable Centralized certificates*.
    * Point *Physical path* to `C:\CertStore\PFX`.
    * Setup *User name* and *Password* for the `CentCertUser`.
    * Setup the `Certificate Private Key Password` for encryption of PFX files. You'll need this password later when configuring AutoACME.
* Click *OK*.

![CCS configuration](images/ccs_configuration.png)

### Configure web site for handling of ACME challenges
We need some web site, to which we would route the ACME challenge verification requests later. The web site does not need to be accessible from the Internet, just from the web server itself.

We can use the preinstalled *Default Web Site* for this:
* Create folder `C:\InetPub\wwwroot\AutoACME`
* Assign NTFS read, write and delete (or full control) rights to that folder for the `CentCertUser` user.

ACME requires for the file to be sent without `Content-Type` HTTP header or with `text/json` one (even though the content is not in JSON format). To achieve this, create file `C:\InetPub\wwwroot\AutoACME\web.config` with the following contents:

```xml
<configuration>
    <system.webServer>
        <staticContent>
            <mimeMap fileExtension="." mimeType="text/json" />
        </staticContent>
    </system.webServer>
</configuration>
```

### Configure rewriting rule for handling of ACME challenges
Now we need to configure all requests for `http://*/.well-known/acme-challenge/*` (on all web sites) to `http://localhost/AutoACME/*`. We can do it using the URL Rewrite and Application Request Routing modules of IIS.

* In IIS Manager on server level select the *Application Request Routing Cache* icon.
* Click *Edit Feature Settings* in right sidebar
    * Check *Enable Proxy*.
    * Click *Apply* in right sidebar.
* In IIS Manager on server level select the *URL Rewrite* icon.
* Click *Add Rule(s)* in right sidebar
    * Select *Blank rule*  in the *Inbound rules* section and click *OK*.
    * Enter the following values:
        * Name: `ACME challenge`
        * Pattern: `\.well-known/acme-challenge/(.*)`
        * Action type: `Rewrite`
        * Rewrite URL: `http://localhost/autoACME/{R:1}`
        * Check *Stop processing of subsequent rules*
    * Then click *Apply*.

![ARR configuration](images/arr_configuration.png)