This is a high-level instruction to enable SSL for Pytomation Web.

# Requirements
* Apache
* mod_ssl
* mod_proxy
* Existing SSL certs

# Edit Apache configuration
Either as part of your SSL host or vhost add configuration similar to your setup

`ProxyPass /pytomationweb/  http://localhost:8080/api/`   
                                               
`ProxyPassReverse /pytomationweb/ http://localhost:8080/api/`