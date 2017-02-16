This module includes a few Auth Procs that can be called from the `config.php` file or **SP or IdP metadata**.

### AttributeMap.php

Copies (rather than replaces) attributes according to an attribute map.

### TagGroup.php

Grabs the values of the `urn:oid:2.5.4.31` (member of) attribute and prepends them with `idp|<the_idp's_name>|`.
The idp's name value is taken from the saml20-idp-remote.php file.  In particular, if the IdP's metadata entry includes a `'IDPNamespace'` value, that is used. Otherwise, if it includes a `'name'` value, that is used. Otherwise, it uses the entity id of the IdP.

### TrackIdps.php

Creates and/or appends to a session value ("sildisco:authentication", "authenticated_idps") the **entity id** of the latest **IdP** to be used for authentication.