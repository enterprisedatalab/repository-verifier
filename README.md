# repository-verifier

The verifier of the Enterprise Data Labs artefact repository at
`https://maven.enterprisedatalabs.org`. It holds one workflow, `verify.yml`, and nothing else, so
that the GitHub App the repository uses to start it can start nothing else.

`verify.yml` downloads every newly published file and checks:
- its SHA-256, SHA-512, SHA-1 and MD5 against the published values;
- its OpenPGP signature, by the fingerprint pinned in the workflow, good and neither expired nor
  revoked;
- its cosign signature, by the public key pinned in the workflow;
- for jars and POMs, GitHub's build attestation.

It judges an upload only when it has every one of its files, and reports verified or refused to
the repository with its own GitHub OIDC token. Only verified files are ever served.

When it runs: started by the repository after each accepted publish, once a day as a safety net,
and by hand.

Its environment `verify` holds no secrets: the repository trusts this workflow, on `main`, by its
OIDC identity. Every action is pinned by commit SHA and every tool by version and SHA-256. No step
prints a token, because the logs of this repository are public.
