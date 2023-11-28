# Terms

The following terms are important when trying to understand some of the concepts we are covering in the documentation:

- Relying party
  - The backend application that will give you a way of auth and register. It will also verify if the user should be allowed to access requested resources.
  - The relying partyId is based on a host domain (a scope). It will work similarly to cookies when it comes to restrict where this credential can be used.
- Challenge
  - A randomly generated string to avoid reply attacks.
- Passkey
  - Synonym of credential in the FIDO2 / Webauthn systems
- Webauthn
  - Web Authentication API, allows the creation of a public-key based credential, used for authenticating users. A server is able to invoke the API trough a client for two main reasons: registrate the credential and authenticate.
- CTAP
  - Client Authenticator Protocol, is a protocol used for communication between a client or platform, and an external authenticator. It is mainly used in scenarios where the user wants to perform Webauthn operations with for example a security key.
- FIDO2
  - Standard built on Webauthn and CTAP. They all work together to provide a strong authentication system.
- Multi-factor authentication
  - Implies a system where multiple secure elements are needed to authenticate into an app.
  - Something you know, are and have.
- SDC vs MDC
  - Single device credential: a credential bound to a single device. Can only be validated there, where it was created. Often it is represented by hardware authenticators like for example security keys.
  - Multi Device Credential: the opposite to SDC. Can be synced and moved across devices.