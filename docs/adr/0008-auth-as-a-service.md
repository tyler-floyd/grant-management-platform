# Authentication delegated to an auth-as-a-service provider

The platform needs MFA, session management, audit logs on login events, and eventual SSO support for government identity providers (Azure AD, Okta, etc.). Building this from scratch is a significant infrastructure investment that doesn't differentiate the grant management product.

We delegate the entire auth layer to **Auth0** (by Okta). The User record in the platform database stays thin: an external identity ID, role, Vertical assignments, and agency/government-entity association. All credential management, password resets, MFA enforcement, and SSO configuration live in the provider.

A future reader will notice there is no password or credential storage in the schema — that is intentional.
