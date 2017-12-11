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