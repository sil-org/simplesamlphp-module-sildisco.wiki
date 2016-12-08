## Overview
This is a module for simplesamlphp.  It's main purpose is to allow a simplesamlphp hub to control which Service Providers (SP's) can see and authenticate through which Identity Providers (IdP's).

It relies on ...
* [ssp-base](https://github.com/silinternational/ssp-base)
* some utilities found in [ssp-utilities](https://github.com/silinternational/ssp-utilities).

## The hub
Of course the hub will need its certs, config and metadata files as a normal simplesamlphp installation. Other files it will need are as follows ...
* The files in the lib folder will need to go into /data/vendor/simplesamlphp/simplesamlphp/modules/sildisco/lib
* The files in the www folder will need to go into /data/vendor/simplesamlphp/simplesamlphp/modules/sildisco/www
* The sspoverrides/www_saml2_idp/SSOService.php file will need overwrite the same file in /data/vendor/simplesamlphp/simplesamlphp/www/saml2/idp/


