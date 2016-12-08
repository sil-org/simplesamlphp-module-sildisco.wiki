## Overview
This is a module for simplesamlphp.  It's main purpose is to allow a simplesamlphp hub to control which Service Providers (SP's) can see and authenticate through which Identity Providers (IdP's).

It relies on some utilities found in [ssp-utilities](https://github.com/silinternational/ssp-utilities).

## Development environment
Three SP's, a hub (a combined IdP and SP) and two IdP's get spun up by docker-compose.  In order for this to work, you will need to edit your hosts file to include entries for the following domains ...
* ssp-hub-sp.local   # to be used with port 8081
* ssp-hub-sp2.local  # to be used with port 8082
* ssp-hub-sp3.local  # to be used with port 8083
* ssp-hub.local
* ssp-hub-idp.local  # to be used with port 8085
* ssp-hub-idp2.local  # to be used with port 8086

The ./development folder holds various files needed by these six containers.  It's the ssp-hub.local container which is the focus and serves as the simplesamlphp hub.

## The hub
Of course the hub will need its certs, config and metadata files as a normal simplesamlphp installation. Other files it will need are as follows ...
* The files in the lib folder will need to go into /data/vendor/simplesamlphp/simplesamlphp/modules/sildisco/lib
* The files in the www folder will need to go into /data/vendor/simplesamlphp/simplesamlphp/modules/sildisco/www
* The sspoverrides/www_saml2_idp/SSOService.php file will need overwrite the same file in /data/vendor/simplesamlphp/simplesamlphp/www/saml2/idp/


