The Transit DMU process can be configured using the following environment variables. 
Add the necessary environment variables to the `/opt/bpe/docker-compose.yml` file of your BPE.

## DMS Mandatory

### EU_DATAMANAGEMENTUNIT_TRANSIT_FILESTORAGE_PATH
- **Property:** eu.datamanagementunit.transit.filestorage.path
- **Required:** Yes
- **Processes:** datamanagementuniteu_transit
- **Description:** The file path of the DMS file storage server
- **Example:** `/data`


### EU_DATAMANAGEMENTUNIT_TRANSIT_FILESTORAGE_URL
- **Property:** eu.datamanagementunit.transit.filestorage.url
- **Required:** Yes
- **Processes:** datamanagementuniteu_transit
- **Description:** The base address of the DMS file storage server
- **Example:** `http://nginx.bar`


### EU_DATAMANAGEMENTUNIT_TRANSIT_GPAS_PSN_LENGTH
- **Property:** eu.datamanagementunit.transit.gpas.psn.length
- **Required:** Yes
- **Processes:** datamanagementuniteu_transit
- **Description:** The length of the pseudonym
- **Example:** `5`
- **Default:** `5`


### EU_DATAMANAGEMENTUNIT_TRANSIT_GPAS_URL
- **Property:** eu.datamanagementunit.transit.gpas.url
- **Required:** Yes
- **Processes:** datamanagementuniteu_transit
- **Description:** The base address of the Gpas server to read/store Pseudonyms
- **Example:** `http://foo.bar/fhir`


### EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_DATALOGGINGENABLED
- **Property:** eu.datamanagementunit.transit.projectfile.fhir.dataLoggingEnabled
- **Required:** No
- **Processes:** datamanagementuniteu_transit
- **Description:** To enable debug logging of FHIR resources set to `true`
- **Default:** `false`


### EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_SERVER_BASE_URL
- **Property:** eu.datamanagementunit.transit.projectfile.fhir.server.base.url
- **Required:** Yes
- **Processes:** datamanagementuniteu_transit
- **Description:** The base address of the DMS ProjectFile FHIR server to read/store FHIR resources
- **Example:** `http://foo.bar/fhir`


## DMS Mandatory for Kubernetes

### EU_DATAMANAGEMENTUNIT_STORE_KUBERNETES
- **Property:** eu.datamanagementunit.store.kubernetes
- **Required:** if deployed to Kubernetes
- **Processes:** datamanagementuniteu_transit
- **Description:** Descripes if dsf is deployed to kubernetes
- **Example:** `false`


### EU_DATAMANAGEMENTUNIT_STORE_GIT_URL
- **Property:** eu.datamanagementunit.store.git.url
- **Required:** if eu.datamanagementunit.store.kubernetes = true
- **Processes:** datamanagementuniteu_transit
- **Description:** The base address of the Git Repository
- **Example:** `http://foo.bar.git`


### EU_DATAMANAGEMENTUNIT_STORE_GIT_BRANCH
- **Property:** eu.datamanagementunit.store.git.branch
- **Required:** if eu.datamanagementunit.store.kubernetes = true
- **Processes:** datamanagementuniteu_transit
- **Description:** The branch of the git repository
- **Example:** `main`


### EU_DATAMANAGEMENTUNIT_STORE_GIT_CREDENTIALS
- **Property:** eu.datamanagementunit.store.git.credentials
- **Required:** if eu.datamanagementunit.store.kubernetes = true
- **Processes:** datamanagementuniteu_transit
- **Description:** The password of the git repository


### EU_DATAMANAGEMENTUNIT_STORE_GIT_USERNAME
- **Property:** eu.datamanagementunit.store.git.username
- **Required:** if eu.datamanagementunit.store.kubernetes = true
- **Processes:** datamanagementuniteu_transit
- **Description:** The user to connecto to the Git Repository
- **Example:** `max.mustermann`


### EU_DATAMANAGEMENTUNIT_STORE_HOSTNAME
- **Property:** eu.datamanagementunit.store.hostname
- **Required:** if eu.datamanagementunit.store.kubernetes = true
- **Processes:** datamanagementuniteu_transit
- **Description:** The base address of the Fhir Stores
- **Example:** `http://foo.bar`

## DMS Mandatory if a Postgress-Server is used to manage download permissions

### EU_DATAMANAGEMENTUNIT_TRANSIT_FILESTORAGE_SETACCESSLIST
- **Property:** eu.datamanagementunit.transit.filestorage.setaccesslist
- **Required:** if a Postgress-Server is used to manage download permissions
- **Processes:** datamanagementuniteu_transit
- **Description:** Determines if an Access-List is created for downloading files (in postgreSQL)
- **Example:** `false`


### EU_DATAMANAGEMENTUNIT_TRANSIT_FILESTORAGE_POSTGRES_DATABASE
- **Property:** eu.datamanagementunit.transit.filestorage.postgres.database
- **Required:** if eu.datamanagementunit.transit.filestorage.setaccesslist = true
- **Processes:** datamanagementuniteu_transit
- **Description:** The base address of the DMS file storage Postgres server
- **Example:** `http://foo.bar`


### EU_DATAMANAGEMENTUNIT_TRANSIT_FILESTORAGE_POSTGRES_PASSWORD or EU_DATAMANAGEMENTUNIT_TRANSIT_FILESTORAGE_POSTGRES_PASSWORD_FILE
- **Property:** eu.datamanagementunit.transit.filestorage.postgres.password
- **Required:** if eu.datamanagementunit.transit.filestorage.setaccesslist = true
- **Processes:** datamanagementuniteu_transit
- **Description:** The password of the DMS file storage Postgres server
- **Example:** `http://foo.bar/fhir`


### EU_DATAMANAGEMENTUNIT_TRANSIT_FILESTORAGE_POSTGRES_SCHEMA
- **Property:** eu.datamanagementunit.transit.filestorage.postgres.schema
- **Required:** if eu.datamanagementunit.transit.filestorage.setaccesslist = true
- **Processes:** datamanagementuniteu_transit
- **Description:** The schema of the DMS file storage Postgres server
- **Example:** `schema`


### EU_DATAMANAGEMENTUNIT_TRANSIT_FILESTORAGE_POSTGRES_URL
- **Property:** eu.datamanagementunit.transit.filestorage.postgres.url
- **Required:** if eu.datamanagementunit.transit.filestorage.setaccesslist = true
- **Processes:** datamanagementuniteu_transit
- **Description:** The base address of the File Storage
- **Example:** `http://foo.bar/fhir`


### EU_DATAMANAGEMENTUNIT_TRANSIT_FILESTORAGE_POSTGRES_USERNAME
- **Property:** eu.datamanagementunit.transit.filestorage.postgres.username
- **Required:** if eu.datamanagementunit.transit.filestorage.setaccesslist = true
- **Processes:** datamanagementuniteu_transit
- **Description:** The usernmae of the DMS file storage Postgres server
- **Example:** `max.mustermann`


## DMS Optional

### EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_SERVER_BASICAUTH_PASSWORD or EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_SERVER_BASICAUTH_PASSWORD_FILE
- **Property:** eu.datamanagementunit.transit.projectfile.fhir.server.basicauth.password
- **Required:** No
- **Processes:** datamanagementuniteu_transit
- **Description:** Basic authentication password, set if the server containing the FHIR data requests authentication using basic auth
- **Recommendation:** Use docker secret file to configure by using *EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_SERVER_BASICAUTH_PASSWORD_FILE*
- **Example:** `/run/secrets/fhir_server_basicauth.password`


### EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_SERVER_BASICAUTH_USERNAME
- **Property:** eu.datamanagementunit.transit.projectfile.fhir.server.basicauth.username
- **Required:** No
- **Processes:** datamanagementuniteu_transit
- **Description:** Basic authentication username, set if the server containing the FHIR data requests authentication using basic auth


### EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_SERVER_BEARER_TOKEN
- **Property:** eu.datamanagementunit.transit.projectfile.fhir.server.bearer.token
- **Required:** No
- **Processes:** datamanagementuniteu_transit
- **Description:** Bearer token for authentication, set if the server containing the FHIR data requests authentication using a bearer token, cannot be set using docker secrets


### EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_SERVER_CERTIFICATE
- **Property:** eu.datamanagementunit.transit.projectfile.fhir.server.certificate
- **Required:** No
- **Processes:** datamanagementuniteu_transit
- **Description:** PEM encoded file with client-certificate, if DMS FHIR server requires mutual TLS authentication
- **Recommendation:** Use docker secret file to configure
- **Example:** `/run/secrets/fhir_server_client_certificate.pem`


### EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_SERVER_CLIENT_VERBOSE
- **Property:** eu.datamanagementunit.transit.projectfile.fhir.server.client.verbose
- **Required:** No
- **Processes:** datamanagementuniteu_transit
- **Description:** The client will log additional debug output
- **Recommendation:** Change default value only if exceptions occur
- **Default:** `false`


### EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_SERVER_OAUTH2_CLIENT_ID
- **Property:** eu.datamanagementunit.transit.projectfile.fhir.server.oauth2.client.id
- **Required:** No
- **Processes:** datamanagementuniteu_transit
- **Description:** Identifier of the client (username) used for authentication when accessing the oidc provider token endpoint


### EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_SERVER_OAUTH2_CLIENT_PASSWORD or EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_SERVER_OAUTH2_CLIENT_PASSWORD_FILE
- **Property:** eu.datamanagementunit.transit.projectfile.fhir.server.oauth2.client.password
- **Required:** No
- **Processes:** datamanagementuniteu_transit
- **Description:** Secret of the client (password) used for authentication when accessing the oidc provider token endpoint
- **Recommendation:** Use docker secret file to configure by using *EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_SERVER_OAUTH2_CLIENT_PASSWORD_FILE*


### EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_SERVER_OAUTH2_ISSUER_URL
- **Property:** eu.datamanagementunit.transit.projectfile.fhir.server.oauth2.issuer.url
- **Required:** No
- **Processes:** datamanagementuniteu_transit
- **Description:** The url of the oidc provider to request access tokens (token endpoint)
- **Example:** `http://foo.baz/realms/fhir-realm/protocol/openid-connect/token`


### EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_SERVER_OAUTH2_PROXY_PASSWORD or EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_SERVER_OAUTH2_PROXY_PASSWORD_FILE
- **Property:** eu.datamanagementunit.transit.projectfile.fhir.server.oauth2.proxy.password
- **Required:** No
- **Processes:** datamanagementuniteu_transit
- **Description:** Proxy password, set if the oidc provider can only be reached through a proxy which requests authentication, uses value from DEV_DSF_PROXY_PASSWORD if not set
- **Recommendation:** Use docker secret file to configure by using *EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_SERVER_OAUTH2_PROXY_PASSWORD_FILE*


### EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_SERVER_OAUTH2_PROXY_URL
- **Property:** eu.datamanagementunit.transit.projectfile.fhir.server.oauth2.proxy.url
- **Required:** No
- **Processes:** datamanagementuniteu_transit
- **Description:** Proxy location, set if the oidc provider can only be reached through a proxy, uses value from DEV_DSF_PROXY_URL if not set
- **Example:** `http://proxy.foo:8080`


### EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_SERVER_OAUTH2_PROXY_USERNAME
- **Property:** eu.datamanagementunit.transit.projectfile.fhir.server.oauth2.proxy.username
- **Required:** No
- **Processes:** datamanagementuniteu_transit
- **Description:** Proxy username, set if the oidc provider can only be reached through a proxy which requests authentication, uses value from DEV_DSF_PROXY_USERNAME if not set


### EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_SERVER_OAUTH2_TIMEOUT_CONNECT
- **Property:** eu.datamanagementunit.transit.projectfile.fhir.server.oauth2.timeout.connect
- **Required:** No
- **Processes:** datamanagementuniteu_transit
- **Description:** The timeout in milliseconds until a connection is established between the client and the oidc provider
- **Recommendation:** Change default value only if timeout exceptions occur
- **Default:** `20000`


### EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_SERVER_OAUTH2_TIMEOUT_SOCKET
- **Property:** eu.datamanagementunit.transit.projectfile.fhir.server.oauth2.timeout.socket
- **Required:** No
- **Processes:** datamanagementuniteu_transit
- **Description:** Maximum period of inactivity in milliseconds between two consecutive data packets of the client and the oidc provider
- **Recommendation:** Change default value only if timeout exceptions occur
- **Default:** `60000`


### EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_SERVER_OAUTH2_TRUST_CERTIFICATES
- **Property:** eu.datamanagementunit.transit.projectfile.fhir.server.oauth2.trust.certificates
- **Required:** No
- **Processes:** datamanagementuniteu_transit
- **Description:** PEM encoded file with one or more trusted root certificate to validate the oidc provider server certificate when connecting via https
- **Recommendation:** Use docker secret file to configure
- **Example:** `/run/secrets/hospital_ca.pem`


### EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_SERVER_PRIVATE_KEY
- **Property:** eu.datamanagementunit.transit.projectfile.fhir.server.private.key
- **Required:** No
- **Processes:** datamanagementuniteu_transit
- **Description:** Private key corresponding to the DMS FHIR server client-certificate as PEM encoded file. Use *EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_SERVER_PRIVATE_KEY_PASSWORD* or *EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_SERVER_PRIVATE_KEY_PASSWORD_FILE* if private key is encrypted
- **Recommendation:** Use docker secret file to configure
- **Example:** `/run/secrets/fhir_server_private_key.pem`


### EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_SERVER_PRIVATE_KEY_PASSWORD or EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_SERVER_PRIVATE_KEY_PASSWORD_FILE
- **Property:** eu.datamanagementunit.transit.projectfile.fhir.server.private.key.password
- **Required:** No
- **Processes:** datamanagementuniteu_transit
- **Description:** Password to decrypt the DMS FHIR server client-certificate encrypted private key
- **Recommendation:** Use docker secret file to configure by using *EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_SERVER_PRIVATE_KEY_PASSWORD_FILE*
- **Example:** `/run/secrets/fhir_server_private_key.pem.password`


### EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_SERVER_PROXY_PASSWORD or EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_SERVER_PROXY_PASSWORD_FILE
- **Property:** eu.datamanagementunit.transit.projectfile.fhir.server.proxy.password
- **Required:** No
- **Processes:** datamanagementuniteu_transit
- **Description:** Proxy password, set if the server containing the FHIR data can only be reached through a proxy which requests authentication, uses value from DEV_DSF_PROXY_PASSWORD if not set
- **Recommendation:** Use docker secret file to configure by using *EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_SERVER_PROXY_PASSWORD_FILE*


### EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_SERVER_PROXY_URL
- **Property:** eu.datamanagementunit.transit.projectfile.fhir.server.proxy.url
- **Required:** No
- **Processes:** datamanagementuniteu_transit
- **Description:** Proxy location, set if the server containing the FHIR data can only be reached through a proxy, uses value from DEV_DSF_PROXY_URL if not set
- **Example:** `http://proxy.foo:8080`


### EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_SERVER_PROXY_USERNAME
- **Property:** eu.datamanagementunit.transit.projectfile.fhir.server.proxy.username
- **Required:** No
- **Processes:** datamanagementuniteu_transit
- **Description:** Proxy username, set if the server containing the FHIR data can only be reached through a proxy which requests authentication, uses value from DEV_DSF_PROXY_USERNAME if not set


### EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_SERVER_TIMEOUT_CONNECT
- **Property:** eu.datamanagementunit.transit.projectfile.fhir.server.timeout.connect
- **Required:** No
- **Processes:** datamanagementuniteu_transit
- **Description:** The timeout in milliseconds until a connection is established between the client and the DMS FHIR server
- **Recommendation:** Change default value only if timeout exceptions occur
- **Default:** `20000`


### EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_SERVER_TIMEOUT_CONNECTION_REQUEST
- **Property:** eu.datamanagementunit.transit.projectfile.fhir.server.timeout.connection.request
- **Required:** No
- **Processes:** datamanagementuniteu_transit
- **Description:** The timeout in milliseconds used when requesting a connection from the connection manager between the client and the DMS FHIR server
- **Recommendation:** Change default value only if timeout exceptions occur
- **Default:** `20000`


### EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_SERVER_TIMEOUT_SOCKET
- **Property:** eu.datamanagementunit.transit.projectfile.fhir.server.timeout.socket
- **Required:** No
- **Processes:** datamanagementuniteu_transit
- **Description:** Maximum period of inactivity in milliseconds between two consecutive data packets of the client and the DMS FHIR server
- **Recommendation:** Change default value only if timeout exceptions occur
- **Default:** `60000`


### EU_DATAMANAGEMENTUNIT_TRANSIT_PROJECTFILE_FHIR_SERVER_TRUST_CERTIFICATES
- **Property:** eu.datamanagementunit.transit.projectfile.fhir.server.trust.certificates
- **Required:** No
- **Processes:** datamanagementuniteu_transit
- **Description:** PEM encoded file with one or more trusted root certificate to validate the DMS FHIR server certificate when connecting via https
- **Recommendation:** Use docker secret file to configure
- **Example:** `/run/secrets/hospital_ca.pem`