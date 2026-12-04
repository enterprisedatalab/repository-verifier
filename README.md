# repository-verifier

The verifier of the Enterprise Data Labs artefact repository at
`https://maven.enterprisedatalabs.org`. It holds one workflow, `verify.yml`, and nothing else, so
that the GitHub App the repository uses to start it can start nothing else.

`verify.yml` reads each new upload's list of files from the repository's private staging store,
downloads every file through one-off links the repository gives it (it holds no storage key), and
checks:
- its size, and that each of its `.md5`, `.sha1`, `.sha256` and `.sha512` files holds its digest;
- its OpenPGP signature, by the fingerprint pinned in the workflow, good and neither expired nor
  revoked;
- its cosign signature, by the public key pinned in the workflow;
- for jars and POMs, GitHub's build attestation.

It judges an upload only when it has every one of its files, and reports verified or refused to
the repository with its own GitHub OIDC token. Only a verified release can be promoted into the
served store.

When it runs: started by the repository after each completed upload, once a day as a safety net,
and by hand. The dev repository starts it with `target: dev`.

Its environment `verify` holds no secrets: the repository trusts this workflow, on `main`, by its
OIDC identity. Every action is pinned by commit SHA and every tool by version and SHA-256. No step
prints a token or a download link, because the logs of this repository are public.
