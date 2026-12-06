# Development

`make build` compiles, tests and packages; `make` lists the targets. A JDK 21 or newer is enough, and
`mise.toml` pins the one used here.

It also fails when a module under `modules/` declares a dependency it does not use, or uses one it only gets
transitively. What to change is in `build/reports/dependency-analysis/build-health-report.txt`.

What ships is in [modules/](../modules): the client, `moneta-api`, its
[Spring Boot starter](../modules/moneta-api-spring-boot-starter/README.md), its
[Play module](../modules/moneta-api-play/README.md), its
[Micronaut module](../modules/moneta-api-micronaut/README.md) and its
[Quarkus extension](../modules/moneta-api-quarkus/README.md), each with its own tests. Projects that use them
the way a caller's build would, on several Spring Boot, Play, Micronaut and Quarkus versions and from Kotlin, are in
[testing/](../testing/README.md).
`make dev` runs [an example café app](../examples/cafe/README.md) against a real account: it issues bills as QR
payments and finds them paid. Try it by hand at http://localhost:8080/scalar, an API reference to call each
endpoint from the browser.

## Trying the live API

`make peek` prints the account's movements as MONETA sends them, every field included, with whatever names a
person masked: the parties, the message, the reference. It is how a new field or a new kind of movement is found
before the client maps it. `tools/peek` is internal and never published.

    make peek                                 # the last week
    make peek FROM=2026-11-01 TO=2026-11-07   # a range; SHAPE=1 shows masked text as x and 9 instead of a length
    make peek-accounts
    make peek-balance
    make peek-token                           # when the token expires
    make record-fixture N=3 NAME=booked-card FROM=2026-11-01 TO=2026-11-07  # movement 3 of that make peek

The token is read from 1Password for each run: `op run` resolves `MONETA_OP`, a secret reference that defaults to
the maintainer's item, hands the value to that one process and masks it in the output. No file holds it, and
Gradle only builds the tool, so it does not stay in a daemon. Point `MONETA_OP=op://<vault>/<item>/<field>` at
your own.

`record-fixture` replaces people by the rules in
[the fixtures' README](../modules/moneta-api/src/test/resources/moneta/README.md) and refuses a value under the
parties it has no rule for, or any value `make peek` would mask that is not a fixed one. It needs the dates `make
peek` numbered with, since a range ending today renumbers when a payment arrives. It never overwrites a fixture. Read the file whole before committing it: the
repository is public.

## MONETA's specification

The developer portal gives each service's OpenAPI file on its Spec tab: `VipAISPPayments_v4` for accounts,
balances, transactions and statements, `VipPISPPaymentsBatch_v4` for payments, `VipPISPStandingOrders_v4`, and
`VipTokenIntrospect_v1` for a token's expiry. Put downloads in [spec/](../spec), which git ignores: the portal's terms
do not say yet that they may be republished, and this repository is public.

## Releasing

A release is made by hand, and only a tag makes one: merging to `main` publishes nothing. A tag `vX.Y.Z` on
`main` releases `X.Y.Z`. `make release` does all of what follows: it asks for the tag, suggesting the next
patch, refuses one that exists or a checkout that is not a clean `origin/main`, asks once more, then tags,
waits for the publish and writes the release page, a pre-release while it is 0.x. By hand:

    git switch main && git pull --ff-only              # the commit to release, with CI green on it
    git tag -a v0.1.0 -m "v0.1.0"                      # annotated, so it records who tagged it and when
    git push origin v0.1.0                             # this push starts the release

[release.yml](../.github/workflows/release.yml) then builds, tests, signs and publishes every jar to Maven Central
(`gh run watch` follows it; the job waits until the Portal has validated them, and Central publishes them some minutes
later). Once it is green, write the release page for the tag, with what changed for a user:

    gh release create v0.1.0 --verify-tag --generate-notes     # --prerelease while it is 0.x

`--verify-tag` refuses to create a tag that was not pushed, so the page never starts a release of its own.
**Central is immutable**: a version, once published, can never be replaced or deleted, and the next fix is the next
tag. A `-rc` tag (`v0.6.0-rc1`) tries the pipeline without taking a real version number. `make publish` is what
the workflow runs, and is not the intended way to release.

Up to 0.5.0 releases went to GitHub Packages, and stay there; from 0.6.0 on only Central has them.

### Maven Central, set up once

None of this is in code, so it is written down here. The namespace and the signing key are shared by every
`cz.insuit` library, so with another one already on Central only the four repository secrets are new.

1. **Namespace.** On the [Central Portal](https://central.sonatype.com/), signed in, *Namespaces → Add namespace*
   `cz.insuit`, then add the TXT record it shows to `insuit.cz` and press *Verify*.
2. **User token.** *Account → Generate User Token*. Its two halves go into the repository secrets
   `MAVEN_CENTRAL_TOKEN_USERNAME` and `MAVEN_CENTRAL_TOKEN_PASSWORD`; keep a copy in 1Password, the Portal shows it
   once.
3. **Signing key**, kept in 1Password, never in a repo:

   ```sh
   gpg --quick-gen-key "Michal Landsman (release signing)" rsa4096 sign 3y
   gpg --keyserver keyserver.ubuntu.com --send-keys <key id>
   gpg --armor --export-secret-keys <key id> | gh secret set SIGNING_KEY -R landsman/moneta-api-java
   gh secret set SIGNING_KEY_PASSWORD -R landsman/moneta-api-java   # its passphrase, typed
   ```

   RSA and a primary key that signs, no subkey: Central's
   [GPG page](https://central.sonatype.org/publish/requirements/gpg/) shows RSA and verifies against the primary
   key only. The token secrets go in the same way:
   `gh secret set MAVEN_CENTRAL_TOKEN_USERNAME -R landsman/moneta-api-java`.

Without the signing key the build still publishes to `~/.m2` (`make publish-local`), unsigned; Central refuses
an unsigned upload, so a release without the secrets fails at the Portal's validation, before anything is public.
