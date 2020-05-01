# Introduction
[pyLODE](https://github.com/RDFLib/pyLODE) is an OWL ontology documentation tool which ORR can use to improve visualization and therefore interpretation of various resources. This document provides a guide to deploy and use pyLODE in your `orr-portal` deployment. 

# Installing pyLODE as a service
* [install it](https://github.com/RDFLib/pyLODE#installation)
* then run it as a [web service](https://github.com/RDFLib/pyLODE#local-server---falcon)

N.B. To run Falcon as a background process you would run

```gunicorn -b 0.0.0.0:8080 --chdir /home/cor-admin1/pyLODE/pylode server:api &```

N.B. if you follow the documentation for the above steps, you should also now be able to test your web service. 

# Configuring Apache HTTPD to service incoming requests