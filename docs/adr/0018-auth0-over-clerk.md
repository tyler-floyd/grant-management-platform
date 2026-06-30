# Auth0 chosen over Clerk for compliance credibility

Clerk was the stronger choice on developer experience and has a built-in Organizations model that maps naturally to the Government Entity → Agency → User hierarchy. Auth0 was chosen instead because government clients will scrutinize the vendor list — Auth0 (Okta) has a stronger enterprise and compliance story (SOC 2, HIPAA BAA, broader SAML/SSO support, FedRAMP-adjacent track record) that Clerk cannot yet match.

The DX gap is real but acceptable. Auth0's Next.js SDK is mature and the configuration overhead is a one-time cost.
