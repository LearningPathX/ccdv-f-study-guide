# Separate client identity from service credentials

[CCDV-F](../../../README.md) / [Security and Safety](../README.md) · Practice lesson · 11 min

**Where should an application keep the key used for inference?** Keep the service credential on a trusted backend. Authenticate the caller separately and apply the caller’s access rules before forwarding a request.

[Lab 7.3](#lab-73-verify-a-planned-rotation)

## Core concepts

A distributed client cannot keep a shared service secret confidential. Have it call a backend that verifies identity, applies limits and selects a permitted workspace. Keep administrative credentials away from routine inference. Separate development and production identities so usage and revocation remain independent.

Use managed secret storage, narrow access and a rotation procedure. Monitor key identifiers, usage patterns and failures without recording key values. Review client artifacts and logs for accidental inclusion.

## Worked example

A prototype uses a development key on a server. Before production, create a separate scoped runtime identity, configure the production secret reference and test that development access cannot read the production configuration.

## Practice

A mobile build proposes embedding a shared inference key. A second proposal sends signed-in requests to a backend that uses an admin key for every job. What should survive from each design?

**Answer key**

Retain the mobile interface and authenticated backend. Keep the shared key out of the client and give the backend only the workspace access needed for inference. Isolate administrative tasks and credentials.

### Lab 7.3 Verify a planned rotation

**Your turn.** During a scheduled replacement, worker A uses the new key identifier while worker B still reports the old one. What evidence is missing before normal retirement?

**Lab answer 7.3**

Update B and check all consumers, including scheduled jobs. Verify successful authorized requests with the new identity, retire the old credential and monitor failures. A suspected disclosure requires the incident process and prompt containment.

## References

- [Identity, Secrets, and Key Management](https://learningpathx.com/material/CCDV-F/identity-secrets-and-key-management.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=lesson_reference__separate-client-identity-from-service-credentials) *Material*
