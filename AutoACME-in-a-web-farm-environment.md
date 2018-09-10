In a web farm scenario, the centralized certificate store is usually configured on a UNC path so that all servers have access to the same PFX files.

Since the web farm has several (usually redundant) web servers which shall not have special roles, running a scheduled AutoACME instance on one server is not a desirable configuration. Configuring AutoACME on all servers (which then may concurrently try to renew certificates) would cause issues and it is therefore not a suitable configuration either. Also, for security reasons, you may want to restrict write access to the certificate store UNC path used by the web farm servers.

To deal with this kind of setup, AutoACME can be installed and configured on a back-end server which is independent of the web farm servers. That server does not need to be exposed to the internet directly, and it does not even require IIS to be installed.

### Differences in configuration compared to [getting started with AutoACME](Getting-started-with-AutoAcme)

#### Prerequisites

Identical for the web farm servers (they require the IIS modules). The server running AutoACME however only needs Windows Server 2012 or newer; IIS is not required.

#### Configuration

* **Configure Centralized certificate store**

  *To be performed on each web farm server.* Use a UNC share as physical path and specify a user with (ideally, but at least) read access to that path.

* **Configure web site for handling of ACME challenges**

  *Skip.* Do not configure a web site for ACME challenges.

* **Configure rewriting rule for handling of ACME challenges**

  *To be performed on each web farm server.* Rewrite to `http://acme-server/Temporary_Listen_Addresses/AutoACME/{R:1}` (where acme-server is the back-end server running AutoACME).

* **Configure AutoACME using the `autoacme initcfg` command**

  *To be performed on the AutoACME back-end server.* Since IIS is not used, skip the part about configuring the `Content-Type` header. Instead, edit the configuration file as follows:

  `"SelfHostChallenge": true`
  `"PfxFolder":` Path accessed by the web farm hosts via UNC, but with write access by the user running AutoACME (remember to use a suitable user for the scheduled task, too)

  *Note:* Make sure that the firewall on the AutoACME back-end server does allow incoming requests on port 80 from the web farm servers. If you have additional network-level firewalls between the web farm servers and the back-end server, also configure a rule to allow this access.

#### Maintenance

These steps only need to be done on the single AutoACME back-end server. The challenges should come through from the web farm server to the AutoACME application like so (extract of the AutoACME console output):

```
    Getting challenge...OK, the following is challenge URI:
    https://acme-v01.api.letsencrypt.org/acme/challenge/eMY4_oPKvWFttZ_-xyQ7-H-ZuQ-x_Wr7zzMESxPN1WQ/9232310302
    Listening on http://+:80/Temporary_Listen_Addresses/AutoACME/
    Completing challenge...OK
    Waiting for authorization...Handling request from 10.10.10.123
    .OK
  Processing certificate:
```

Configuring a scheduled task is highly suggested. The web farm servers do not require maintenance in regards of AutoACME.