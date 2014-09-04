This is a high-level instruction to enable SSL for Pytomation Web.

# Requirements
* Apache
* mod_ssl
* mod_proxy
* Existing SSL certs

# Edit Apache configuration
Either as part of your SSL host or vhost add configuration similar to your setup

`ProxyPass /pytomationweb/  http://localhost:8080/`   
                                               
`ProxyPassReverse /pytomationweb/ http://localhost:8080/`

If you are using an older version you may need to also expose the following:

`ProxyPass /api/  http://localhost:8080/api/`   
                                               
`ProxyPassReverse /api/ http://localhost:8080/api/`