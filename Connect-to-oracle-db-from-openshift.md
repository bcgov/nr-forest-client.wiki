This document lists the steps to config openshift to enable the connection to oracle db, followed by the [example from NRIS team](https://github.com/bcgov/mds/blob/develop/services/nris-api/backend/WALLET.md) and the [example from Zero team](https://apps.nrs.gov.bc.ca/int/confluence/display/ZERO/Manage+oracle+listener+certificates)

1. Generate a csr file and send to dbas
   Run the following command:  
   ```
   keytool -genkeypair -keyalg RSA -keysize 2048 -validity 3650 -dname "CN=NRFC,O=bcgov" -ext "SAN=email:catherine.meng@gov.bc.ca,URI:urn:apps.nrs.gov.bc.ca:nrfc,URI:urn:storage:openshift" -storetype PKCS12 -keystore keystore.p12 -alias orakey

   keytool -certreq  -keyalg RSA -file cert.csr -keystore keystore.p12 -alias orakey
   ```
   CN is common name, could use the abbreviation of the project name. Keystore password is the default one “changeit”. More info about keytool command options is [here](https://docs.oracle.com/javase/7/docs/technotes/tools/windows/keytool.html)