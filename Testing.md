## Main SP authenticates through Main Idp. Third SP is also authenticated. Second SP must re-authenticate.
### Ensure main SP goes to discovery page and can login through the main IdP
* Kill all your cookies for ssp\*
* Browse to http://ssp-hub-sp.local:8081/module.php/core/authenticate.php
* Click on ssp-hub
* This should redirect to http://ssp-hub.local/module.php/sildisco/disco.php?entityID=ssp-hub.local&...
* Select IdP 1
* This should redirect to http://ssp-hub-idp.local:8085/module.php/core/loginuserpass.php?AuthState=...
* Login as admin using "a" as the password (without the quotation marks).
* This should return you to the main SP at http://ssp-hub-sp.local:8081/module.php/core/authenticate.php?as=ssp-hub and show your saml attributes.

### Ensure third SP is also authenticated 
* Browse to http://ssp-hub-sp3.local:8083/module.php/core/authenticate.php
* Click on ssp-hub
* This should get you to http://ssp-hub-sp3.local:8083/module.php/core/authenticate.php?as=ssp-hub and show your saml attributes.

### Ensure second SP is forced to authenticate
* Browse to http://ssp-hub-sp2.local:8082/module.php/core/authenticate.php
* Click on ssp-hub
* This should redirect to http://ssp-hub-idp2.local:8086/module.php/core/loginuserpass.php?AuthState=...
* Login as admin using "b" as the password.
* This should get you to http://ssp-hub-sp2.local:8082/module.php/core/authenticate.php?as=ssp-hub and show your saml attributes.

### Ensure third SP is still authenticated
* Browse to http://ssp-hub-sp3.local:8083/module.php/core/authenticate.php
* Click on ssp-hub
* This should get you to http://ssp-hub-sp3.local:8083/module.php/core/authenticate.php?as=ssp-hub and show your saml attributes.

## Second SP authenticates through Second Idp. Main SP is also authenticated. Third SP must re-authenticate.
### Ensure second SP can login through the second IdP
* Kill all your cookies for ssp\*
* Browse to http://ssp-hub-sp2.local:8082/module.php/core/authenticate.php
* Click on ssp-hub
* This should redirect to http://ssp-hub-idp2.local:8086/module.php/core/loginuserpass.php?AuthState=...
* Login as admin using "b" as the password.
* This should get you to http://ssp-hub-sp2.local:8082/module.php/core/authenticate.php?as=ssp-hub and show your saml attributes.

### Ensure main SP is authenticated
* Browse to http://ssp-hub-sp.local:8081/module.php/core/authenticate.php
* Click on ssp-hub
* This should get you to http://ssp-hub-sp.local:8081/module.php/core/authenticate.php?as=ssp-hub and show your saml attributes.

### Ensure third SP is forced to authenticate
* Browse to http://ssp-hub-sp3.local:8083/module.php/core/authenticate.php
* Click on ssp-hub
* This should redirect to http://ssp-hub-idp.local:8085/module.php/core/loginuserpass.php?AuthState=...
* Login as admin using "a" as the password.
* This should get you to http://ssp-hub-sp3.local:8083/module.php/core/authenticate.php?as=ssp-hub and show your saml attributes.

## Third SP authenticates through Main Idp. Main SP is also authenticated. Second SP must re-authenticate.
### Ensure third SP can login through the main IdP
* Kill all your cookies for ssp\*
* Browse to http://ssp-hub-sp3.local:8083/module.php/core/authenticate.php
* Click on ssp-hub
* This should redirect to http://ssp-hub-idp.local:8085/module.php/core/loginuserpass.php?AuthState=...
* Login as admin using "a" as the password.
* This should get you to http://ssp-hub-sp3.local:8083/module.php/core/authenticate.php?as=ssp-hub and show your saml attributes.

### Ensure main SP is authenticated
* Browse to http://ssp-hub-sp.local:8081/module.php/core/authenticate.php
* Click on ssp-hub
* This should get you to http://ssp-hub-sp.local:8081/module.php/core/authenticate.php?as=ssp-hub and show your saml attributes.

### Ensure second SP is forced to authenticate
* Browse to http://ssp-hub-sp2.local:8082/module.php/core/authenticate.php
* Click on ssp-hub
* This should redirect to http://ssp-hub-idp2.local:8086/module.php/core/loginuserpass.php?AuthState=...
* Login as admin using "b" as the password.
* This should get you to http://ssp-hub-sp2.local:8082/module.php/core/authenticate.php?as=ssp-hub and show your saml attributes.

## Main SP authenticates through Second Idp. Second SP is also authenticated. Third SP must re-authenticate.
### Ensure main SP goes to discovery page and can login through the second IdP
* Kill all your cookies for ssp\*
* Browse to http://ssp-hub-sp.local:8081/module.php/core/authenticate.php
* Click on ssp-hub
* This should redirect to http://ssp-hub.local/module.php/sildisco/disco.php?entityID=ssp-hub.local&...
* Select IdP 2
* This should redirect to http://ssp-hub-idp2.local:8086/module.php/core/loginuserpass.php?AuthState=...
* Login as admin using "b" as the password
* This should return you to the main SP at http://ssp-hub-sp.local:8081/module.php/core/authenticate.php?as=ssp-hub and show your saml attributes.

### Ensure second SP is also authenticated 
* Browse to http://ssp-hub-sp2.local:8082/module.php/core/authenticate.php
* Click on ssp-hub
* This should get you to http://ssp-hub-sp2.local:8082/module.php/core/authenticate.php?as=ssp-hub and show your saml attributes.

### Ensure third SP is forced to authenticate
* Browse to http://ssp-hub-sp3.local:8083/module.php/core/authenticate.php
* Click on ssp-hub
* This should redirect to http://ssp-hub-idp.local:8085/module.php/core/loginuserpass.php?AuthState=...
* Login as admin using "a" as the password.
* This should get you to http://ssp-hub-sp3.local:8083/module.php/core/authenticate.php?as=ssp-hub and show your saml attributes.

### Ensure second SP is still authenticated
* Browse to http://ssp-hub-sp2.local:8082/module.php/core/authenticate.php
* Click on ssp-hub
* This should get you to http://ssp-hub-sp2.local:8082/module.php/core/authenticate.php?as=ssp-hub and show your saml attributes.
