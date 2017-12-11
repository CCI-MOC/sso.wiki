The Mass Open Cloud SSO system is composed of the following pieces:

1. Keycloak
2. simpleSAMLphp
3. Shibboleth SP
4. Shibboleth Embedded Discovery Service

# Flow
[[images/SSO Diagram.png]]

0. User/application requests authentication.
1. User is redirected and presented with a login page in Keycloak. He selects “University Login”.
2. User is redirected to the simpleSAMLidp, Shibboleth requests authentication.
3. User is redirected to the IdP selection page managed by the Shibboleth DS, which parses the metadata of InCommon to present a list of universities. User selects his institution.
4. User is redirected to his institutions page login and fills in the appropriate info.
5. User is redirected back to Shibboleth which populates the environment variables from the institution’s assertion.
6. User is allowed to access simpleSAMLphp, which prepares a SAML assertion from the environment variables and sends the user back to Keycloak.
7. Upon first login, the user creates a profile by providing username, email and first name and last name.
8. User is sent back to the application.

# Setup
## Assumptions & Requirements
* Server is running CentOS/RHEL 7.x.
* SSO system running at `https://sso.massopen.cloud`
* SSL certificate and key present in `files/ssl` and named `server.key` and `server.crt` respectively. (The entire SSL folder will be copied over to the server under `/etc/httpd/ssl`, so add more files here if needed.)
* If more than one target server (HA), all systems must be on the same subnet and database must be clustered.
* Network for communication between SSO server is called `tapsso`.

## Steps
1. Clone or download the repository.
2. Copy `hosts.ini.sample` to `hosts.ini`.
3. Replace the IP addresses in `hosts.ini` with the address of the servers. (Note: Address must be accessible from the machine running ansible from.)
4. Run `ansible-playbook -i hosts.ini mysql.yml` for preparing the database.
5. Run `ansible-playbook -i hosts.ini keycloak.yml` for deploying Keycloak.
5. Run `ansible-playbook -i hosts.ini shibboleth.yml` for deploying Shibboleth.
6. Run `ansible-playbook -i hosts.ini simplesaml.yml` for deploying simpleSAMLphp.