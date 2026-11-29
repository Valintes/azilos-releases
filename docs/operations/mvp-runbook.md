# MVP Runbook — Take One Repository To The Approval Gate, Locally

**Audience:** an operator running Azilos on their own machine to take one Node.js repository
through the MVP path (B-001 to B-010). It is not a production deployment guide.

To bring Postgres, platform-api and the dashboard up from containers instead, with §2–§3 done
for you, see `install-compose.md` (ADR-475).

Every command below was run as written, in this order, on a fresh database (ADR-209, ADR-210),
except where a step says **not run**. The output shown is the output observed. Tokens and
passwords are placeholders.

## What you get

Given one Git repository, Azilos:

1. discovers and understands it, models it and assesses it;
2. plans dependency upgrades from the npm registry (B-001) and a Node runtime upgrade (B-002);
3. commits those edits and a modernization report to a new branch in that repository (B-003,
   B-008);
4. installs, builds and tests both the original commit and the branch in Docker containers, and
   compares them (B-004);
5. when the branch regresses, asks the AI for a fix and stops at the approval gate (B-005); after a
   human approves, commits the fix and validates again (B-006, ADR-232);
6. deploys and documents the branch head — the upgrades plus every approved fix — rather than the
   original source (B-010, ADR-242, ADR-243; step 11). Since ADR-246 (B-011) the runner does this
   itself once the validation is green.

## Prerequisites

- Node 22 and pnpm (the version the root `package.json` pins in `packageManager`).
- Docker, with the daemon running. Compose runs Postgres, and Apply validation runs its checks in
  `node:<major>` containers.
- `git` and `psql` on the `PATH`.
- Network access to `registry.npmjs.org`, from the host (Plan) **and from inside containers**
  (Apply's lockfile regeneration and Apply validation's install, both under
  `APPLY_VALIDATION_NETWORK`; ADR-248). For a pnpm or Yarn repository, Corepack also downloads that
  tool from the registry inside those containers (ADR-249, ADR-250).
- Ports `3000` (platform-api), `3100` (local identity provider) and `5432` (Postgres) free.

## 1. Build

```
pnpm install --frozen-lockfile
pnpm build
```

`pnpm build` comes first: the operator scripts load workspace packages from their `dist/`.

## 2. Database

```
docker compose up -d postgres
```

Wait until `pg_isready -h localhost -p 5432` succeeds. Compose creates the database
`azilos_integration` with the superuser `azilos`/`azilos`.

**The same database is used by `pnpm test:integration`, which drops every Azilos table and the
`azilos_app` role.** Do not run the integration suite against a database you want to keep. To start
over, `docker compose down` and begin again at this step.

Create the least-privilege role, then the schema, as the superuser:

```
export DATABASE_URL=postgres://azilos:azilos@localhost:5432/azilos_integration
psql "$DATABASE_URL" -v app_role_password='<app-password>' -f scripts/provision-app-role.sql
pnpm --filter @azilos/platform-api provision-schema
```

Observed: `psql` printed `CREATE ROLE`, and `provision-schema` one `applied <table>` line per table,
then:

```
Schema provisioned successfully: 25 table(s) created or already present, and every azilos_app grant applied.
```

From here on, every command connects as `azilos_app`. It keeps `DATABASE_URL` for the host and
database, and takes the password from `AZILOS_APP_DB_PASSWORD`.

## 3. Tenant and first admin

```
export AZILOS_APP_DB_PASSWORD='<app-password>'
export AZILOS_OPERATOR_ID=<your-operator-id>
pnpm --filter @azilos/platform-api provision-tenant -- acme alice
```

Observed:

```
Tenant "acme" provisioned successfully.
Granted the admin role over "acme" to "alice".
```

`AZILOS_OPERATOR_ID` names you in the tenant's audit log (ADR-079). The role that matters for the
run is `admin`: Apply pushes a branch, and only `admin` may (ADR-073).

## 4. Local identity provider

In a second terminal, leave this running for the whole session (ADR-208):

```
pnpm --filter @azilos/platform-api exec tsx src/local-identity-provider.ts acme alice
```

Observed:

```
Local identity provider listening at http://127.0.0.1:3100 (local use only; stop with Ctrl-C).
Set these on platform-api and on the modernization runner:
  OIDC_ISSUER=http://127.0.0.1:3100
  OIDC_AUDIENCE=azilos-platform-api
Bearer token for "alice" in tenant "acme" (valid for 8h, and only while this process runs):
<token>
```

The token dies when this process stops. Restarting it prints a new one.

## 5. The repository to modernize

Azilos reads the repository from an allowlisted Git remote and pushes the Apply branch back to the
same remote. For a local run, use a bare repository on disk:

```
git clone --bare <your-repository> /path/to/remotes/demo-billing.git
```

The run recorded here used a small repository with `is-number` pinned at `6.0.0`, `.nvmrc`
containing `18`, `engines.node` `>=18`, a `test` script and no lockfile.

## 6. Configuration

Put these in the environment of platform-api **and** of the runner (for example, one file you
`source` in each terminal):

```
export DATABASE_URL=postgres://azilos:azilos@localhost:5432/azilos_integration
export AZILOS_APP_DB_PASSWORD='<app-password>'
export OIDC_ISSUER=http://127.0.0.1:3100
export OIDC_AUDIENCE=azilos-platform-api

# Source: a Git remote, cloned into a local cache.
export SOURCE_PROVIDER_KIND=git
export GIT_SOURCE_PROVIDER_CACHE_DIR=/path/to/git-cache
export GIT_SOURCE_PROVIDER_REMOTES=demo-billing=/path/to/remotes/demo-billing.git

# Apply: commit the upgrades to a branch in that remote.
export APPLY_TRANSFORMATION_TARGET_KIND=git
export APPLY_TRANSFORMATION_CONSENTED_TENANT_IDS=acme
export GIT_SOURCE_MUTATION_CLONE_DIR=/path/to/apply-clones

# Plan: dependency upgrades from the npm registry (B-001) and the Node target (B-002). The
# allowlist is only a fallback: a tenant's admin can decide for the tenant with
# PUT /import-verification/consent (ADR-297) or in the dashboard's AI Usage & Consent view
# (ADR-298), and that decision wins.
export IMPORT_VERIFICATION_TARGET_KIND=npm-public-registry
export IMPORT_VERIFICATION_CONSENTED_TENANT_IDS=acme
export NODE_LTS_MAJOR_VERSION=22

# Optional: the vulnerability scan that feeds Plan's security fixes. The allowlist is only a
# fallback: a tenant's admin can decide for the tenant with PUT /vulnerability-scan/consent
# (ADR-295) or in the dashboard's AI Usage & Consent view (ADR-296), and that decision wins.
export VULNERABILITY_SCAN_TARGET_KIND=osv-public-database
export VULNERABILITY_SCAN_CONSENTED_TENANT_IDS=acme

# Apply validation (B-004): Docker containers that can reach the registry.
export DEPLOYMENT_TARGET_KIND=docker
export APPLY_VALIDATION_NETWORK=default
```

What a missing setting costs:

| Missing | Effect | Source |
| --- | --- | --- |
| `GIT_SOURCE_PROVIDER_CACHE_DIR` | `POST /projects` → `500 discovery is not configured` | observed |
| `IMPORT_VERIFICATION_TARGET_KIND` and `NODE_LTS_MAJOR_VERSION` | Plan has no upgrades, and the run stops at Apply: `409 nothing to apply` | observed |
| `APPLY_TRANSFORMATION_TARGET_KIND` | the run stops at Apply: `500 apply is not configured` | runner integration test (ADR-203) |
| `DEPLOYMENT_TARGET_KIND=docker` | Apply validation is not configured | read from the code, not observed |
| `APPLY_VALIDATION_NETWORK=default` | the runner warns first, and nothing with a dependency can install | ADR-205 |

Before ADR-209, a Git deployment also needed `SOURCE_PROVIDER_ROOT_DIR` for Model onward. It no
longer does.

When Apply stores a failed attempt, the run stops at Apply with `500 apply failed: <reason>: <message>`
(ADR-379). For `drift_detected`, the source no longer matches what the Transform proposal expected,
and the runner says to resume with `--from transform`; a retry of Apply would fail the same way. For
`operational_failure` (Git, network or push), resolve the cause and resume with `--from apply`.

### AI code fixes without a model (ADR-238)

When Apply validation finds a regression, the runner asks for an AI fix (ADR-232). The tenant must
consent (`PUT /ai-code-fix/consent`, ADR-220), which an admin can also grant in the dashboard's
**AI Usage & Consent** view (ADR-294). The project must be opted in as well (ADR-738): an admin
sends `PUT /projects/<project-id>/ai-code-fix/opt-in` with `{ "enabled": true }`, or chooses
**Turn on** under **AI code fixes for this project** on the project's page. Without it the runner
prints `ai-code-fix: skipped (ai project opt-in required)` with that route, and nothing of the
project is sent. Without a cloud gateway, the self-hosted stub
answers only what a file tells it to:

```
export AI_GATEWAY_STUB_ANSWERS_FILE=/path/to/stub-answers.json
```

```json
[
  {
    "whenInputContains": ["util.isDate is not a function"],
    "response": {
      "explanation": "Node 23 removed util.isDate; check the prototype chain instead.",
      "edits": [
        {
          "path": "src/dates.js",
          "content": "module.exports = { isDate: (value) => value instanceof Date };\n",
          "reason": "util.isDate no longer exists on Node 23."
        }
      ]
    }
  }
]
```

An answer is given when every `whenInputContains` string occurs in the failure the model is sent,
and its `response` fits the fix schema: since ADR-264 every edit needs a non-empty `reason`, or the
answer is refused. platform-api and the runner refuse to start when the file is missing or
malformed. `tests/integration/end-to-end-runtime-regression.integration.test.ts` (ADR-239) runs this
exact loop: proposal, `--approve`, re-validation, green.

### Try one AI fix with a real model (ADR-265)

Once a run has stopped with a regression (step 9), you can ask the real provider for one fix and
read it in full before deciding anything. The command never runs in CI and the repository holds no
Azilos API key: you run it, with your own key in your own environment.

```
export AI_GATEWAY_KIND=azilos
export AI_GATEWAY_AZILOS_DATA_PROCESSING_ACKNOWLEDGED=true
export AZILOS_CLOUD_API_KEY=...                     # created at https://api.azilos.com/account
unset AI_GATEWAY_STUB_ANSWERS_FILE

pnpm --filter @azilos/platform-api exec tsx src/try-ai-code-fix.ts <project-id>
```

It uses the same configuration and `AZILOS_OPERATOR_BEARER_TOKEN` as the runner, and makes exactly
one `POST /projects/<project-id>/ai-code-fix`. The tenant's AI code-fix consent, the tenant token
budget (`AI_TENANT_TOKEN_BUDGET`), `AI_CODE_FIX_MAX_PROPOSALS_PER_APPLY_ATTEMPT` and the
one-pending-proposal rule all apply as they do for the runner. Reject a pending proposal first if
there is one. The request is charged to the install's Azilos credits (installation guide §7,
ADR-630). Without `AI_GATEWAY_KIND=azilos` it refuses to start, because a stub answer would say
nothing about a real model; `AI_GATEWAY_KIND=cloud`, a vendor key of your own, is refused when the
configuration is read (ADR-681).

It prints the provider, the explanation, and each edit's path, reason and complete new content, and exits `0`. A refusal prints the route's status and error and exits `1`. The proposal
stays pending: decide it with `run-modernization <project-id> --approve <proposal-id>` or
`--reject <proposal-id>` (step 9). Record what the model proposed, and whether its fix went green,
in the ADR or issue you are working from.

The run created the cache and clone directories before starting anything.

## 7. platform-api

In a third terminal, with the configuration above:

```
pnpm start
```

It listens on port `3000`, on the loopback interface unless `PLATFORM_API_LISTEN_HOST` names another
address (ADR-473; the container image sets `0.0.0.0`). The runner does not need this process,
because it builds the same server in its own process. You need it to create the project over HTTP
and for the dashboard.

## 8. Create the project (Discover)

```
curl -sS -X POST http://127.0.0.1:3000/projects \
  -H "Authorization: Bearer <token>" -H 'Content-Type: application/json' \
  -d '{"sourceLocation":"demo-billing"}'
```

`sourceLocation` is the remote's name in `GIT_SOURCE_PROVIDER_REMOTES`. **Not run as shown:** the
authoring environment refused local HTTP calls, so the same request was sent in-process through
`createServer().inject()`, as the runner sends its phases. It returned:

```
201 {"projectId":"f1d1453e-…","sourceLocation":"demo-billing","discoveryResult":{"fileCount":4,"byteCount":471,"technologies":["javascript"]}}
```

Keep the `projectId`.

A repository with more files, more bytes or a larger file than the configured ingestion limits
(ADR-091; defaults 100,000 files, 2 GiB, 8 MiB per file) is refused with
`422 the source exceeds the configured <SETTING> limit`, naming `SOURCE_MAX_FILE_COUNT`,
`SOURCE_MAX_TOTAL_BYTES` or `SOURCE_MAX_FILE_BYTES`. Nothing is stored. Raise that setting, restart
platform-api and send the request again. Understand, its structure analysis and drift validation
answer the same way, and resume the same way (ADR-355).

With the filesystem source provider (`SOURCE_PROVIDER_ROOT_DIR`, the default when
`SOURCE_PROVIDER_KIND` is not `git`), a `sourceLocation` that names no directory under that root is
refused with `422 source location not found`. Nothing is stored. Understand, its structure
analysis, drift validation, and Deploy and its readiness check answer the same way when the
directory is gone. Create or restore the directory and send the request again (ADR-383).

A repository with a file Azilos reads that is not valid UTF-8, such as a Latin-1 source file or
manifest, is refused by Understand, its structure analysis and drift validation with
`422 source file is not valid UTF-8: <path>`, naming the file by its path in the repository.
Nothing is stored. Re-encode that file as UTF-8 on the source branch and send the request again
(ADR-384).

A repository with a manifest that cannot be parsed, such as a deliberately broken `package.json`
kept as a test fixture, is refused by Understand with `422 manifest could not be parsed: <path>`,
naming the manifest by its path in the repository. Nothing is stored (ADR-012). Fix or remove that
manifest on the source branch and run Understand again. Drift validation answers the same way, and
so do Apply validation and the AI fix's re-validation when the root `package.json` of the original
commit or the Apply branch is not valid JSON or has a `build` or `test` script that is not a string
(ADR-360).

## 9. Run to the approval gate

With the configuration above and the token from step 4:

```
export AZILOS_OPERATOR_BEARER_TOKEN='<token>'
pnpm --filter @azilos/platform-api exec tsx src/run-modernization.ts <project-id>
```

Observed on the repository from step 5 (report abridged; the run took about 3 minutes, almost all
of it Apply validation):

```
understand: succeeded (201)
model: succeeded (201)
assessment: succeeded (201)
vulnerability-scan: skipped (nothing to scan)
plan: succeeded (201)
transform: succeeded (201)
validation: succeeded (201)
import-verification: skipped (nothing to verify)
apply: succeeded (201)
apply-validation: succeeded (200)
report: succeeded (200)
Apply validation: inconclusive: no step passed on the original commit, so the branch could not be checked for regressions.

# Modernization report
...
## Dependency upgrades

| Package | Manifest | From | To | Breaking |
| --- | --- | --- | --- | --- |
| is-number | package.json | 6.0.0 | 7.0.0 | yes |

## Runtime upgrades

| Runtime | File | Declared in | From | To |
| --- | --- | --- | --- | --- |
| node | .nvmrc | .nvmrc | 18 | 22 |
| node | package.json | package.json\#engines.node | \>=18 | \>=22 |
...
Reached the approval gate. AI fix proposals and their approval (B-005, B-006) are not available yet, so the run ends here.
```

Exit code `0` means the run reached the gate. On a stop it prints the phase and how to resume:
`--from <phase>`.

The report's **Validation** section, abridged out above, states the stored validation of the Apply
attempt it describes (ADR-233). Since ADR-480 it does the following:

- it names that validation and its attempt;
- it says what each side ran, the image and each command;
- it says what passed and failed on the original commit and on the branch, and whether the result
  is a regression, no regression or inconclusive.

A validation of another attempt is named, and none of its results are shown. The output above
predates this and was **not run** again for it.

Since ADR-232 the run does not end with that last line. What follows the report depends on Apply
validation. The gate below was **not run** for this runbook: the run above was inconclusive, so it
had no regression to fix.

- **No regression:** the `ai-code-fix` phase is skipped, and the run goes on to `deploy` and
  `document` (step 11, ADR-246).
- **An inconclusive validation:** the `ai-code-fix` phase is skipped, and so are `deploy` and
  `document` (`the validation is inconclusive`): Azilos never deploys a branch it could not check.
  The run ends with `The run is complete: nothing awaits approval.`
- **A regression, with AI code fixes configured and consented to (ADR-220, ADR-223):** the runner
  prints the proposal's id, explanation and edited paths, and stops at the approval gate. Read the
  full edits with `GET /projects/<project-id>/ai-code-fix`. Then an admin approves with

  ```
  pnpm --filter @azilos/platform-api exec tsx src/run-modernization.ts <project-id> --approve <proposal-id>
  ```

  which commits the edits to the Apply branch and re-validates it in containers. If nothing
  regresses any more, the same command goes on to the report, `deploy` and `document` (step 11). If
  a regression remains, the run asks for the next proposal and stops at the gate again, up to
  `AI_CODE_FIX_MAX_PROPOSALS_PER_APPLY_ATTEMPT` proposals (ADR-231). `--reject <proposal-id>`
  records a rejection instead. If the re-validation itself fails, resume with
  `--from ai-code-fix-revalidation`. A new proposal asked for before that re-validation has run is
  refused with `409 the approved fix has not been re-validated`. Nothing is cloned and no model is
  called; resume the same way (ADR-347). Once a fix is approved, the branch is validated only by
  `--from ai-code-fix-revalidation` (`POST /projects/<project-id>/ai-code-fix/revalidation`).
  `--from apply-validation` (`POST /projects/<project-id>/apply/validation`) is refused with
  `409 the branch carries an approved AI fix; re-validate the fix instead`, before anything is
  cloned (ADR-348). For both refusals the runner's stop says to resume with
  `--from ai-code-fix-revalidation`. When the latest proposal is not an approved one, that route
  answers `409 no approved fix to re-validate`; the runner says to decide a pending proposal, or
  otherwise to ask for a fix with `--from ai-code-fix` (ADR-368). A branch pushed to outside
  Azilos is refused with `409 the apply branch has moved`, and nothing is validated; resume with `--from apply` to build a
  new branch (ADR-349). A branch deleted from the remote is refused with
  `409 the apply branch no longer exists` by Apply validation, the AI fix routes, Deploy and its
  readiness check; resume the same way (ADR-350). For both, the runner's stop says to resume with
  `--from apply`; an approval refused for a deleted branch leaves its proposal pending, so the
  runner says to reject it with `--reject <proposal-id>` first (ADR-366). A branch pushed to
  outside Azilos after its fix was approved is refused by `--from ai-code-fix-revalidation` with
  `409 the branch has moved since the fix was approved`; the runner says to build a new branch with
  `--from apply` (ADR-367). A fix request on a branch that no longer points at the validated
  commit is refused with `409 the branch has moved since it was validated`; the runner says to
  build a new branch with `--from apply`. A re-validation after a newer Apply attempt was validated
  is refused with `409 the latest validation is not the one the fix was made from`; the runner
  says to continue with the newer attempt with `--from ai-code-fix` (ADR-369). When the remote
  answers neither the branch's
  clone nor the follow-up `git ls-remote`, the same routes answer
  `502 the source repository could not be reached`: the host is down or unreachable, or it refused
  the credential. Nothing is stored; once the remote answers, resume from the phase that stopped
  (ADR-351). When `GIT_SOURCE_PROVIDER_REMOTES` no longer names the project's source location, the
  same routes answer `403 source location not permitted`, as project creation does, before anything
  is cloned. Nothing is stored; add the entry back, restart platform-api and resume from the phase
  that stopped (ADR-352). Understand, its structure analysis, drift validation, and Deploy and its
  readiness check when there is no Apply attempt read the original source and answer the same `403`
  in that case; resume the same way (ADR-353). When the remote answers neither their clone of the
  original source nor the follow-up `git ls-remote`, the same routes, and project creation, answer
  `502 the source repository could not be reached`. Nothing is stored; once the remote answers,
  create the project or resume from the phase that stopped (ADR-354). When their clone of the
  original source runs longer than `GIT_SUBPROCESS_TIMEOUT_MS`, the same routes, and project creation,
  answer `504 the source repository did not answer within GIT_SUBPROCESS_TIMEOUT_MS`. Nothing is
  stored; raise the setting (or fix the slow remote), restart platform-api and resume (ADR-356).
  When a `git` subprocess on the Apply branch (its clone, or an approval's commit and push) runs
  longer than `GIT_SUBPROCESS_TIMEOUT_MS`, Apply validation, the AI fix routes, Deploy and its
  readiness check answer the same `504`; resume the same way (ADR-357). When the remote answers the
  branch's clone but refuses an approval's push, the approval answers
  `502 the source repository refused the push`. The branch is unchanged and the proposal is still
  pending. Check that the tenant's Git credential can push to the branch and that no server-side
  rule refuses it, then approve again with `--approve <proposal-id>`; if something else pushed to
  the branch meanwhile, the second approval is refused with
  `409 the branch has moved since the proposal was made` (ADR-359). That proposal can only be
  rejected: the runner says to reject it with `--reject <proposal-id>`, then build a new branch with
  `--from apply` (ADR-366). An approval of a proposal that edits a path that
  cannot be written on the branch, such as one behind a symbolic link, is refused with
  `409 the fix edits a path that is not a writable file in the repository`. Nothing is committed;
  reject it with `--reject <proposal-id>` (ADR-309). An approval of a proposal whose files already
  hold what it writes is refused with `409 the fix changes no file on the branch`. Nothing is
  committed; reject it the same way (ADR-346). A fix request whose every edit writes, unchanged, a
  file the model was sent is refused when it is made with `502 ai response unusable`. Nothing is
  stored and it uses none of the attempt's proposals, but its tokens are recorded; ask for a fix
  again (ADR-358). So is a fix request whose answer writes a root `package.json` that validation
  cannot read (not valid JSON, or a `build` or `test` script that is not a string): approving it
  would leave a branch that re-validation refuses with `422` (ADR-360). Ask for a fix again
  (ADR-361). A proposal stored before that refusal existed is refused at approval instead, with
  `409 the fix writes a package.json that cannot be parsed`. Nothing is committed; reject it with
  `--reject <proposal-id>` and ask for a fix again (ADR-362). For these three refusals of `--approve` (ADR-309,
  ADR-346, ADR-362) the runner's stop says so: reject the proposal, then `--from ai-code-fix`
  (ADR-363). An approval of a proposal whose Apply attempt a newer one replaced is refused with
  `409 the proposal is for a replaced apply attempt` (ADR-299). Nothing is committed; the runner
  says to reject it with `--reject <proposal-id>`, then validate the newer attempt with
  `--from apply-validation` (ADR-364). A decision on a proposal that was already approved or
  rejected, by an earlier run or by someone else meanwhile, is refused with
  `409 the proposal has already been decided`, and sending it again never succeeds. The runner
  says to read the proposal's status (`GET /projects/<project-id>/ai-code-fix`): if approved,
  re-validate the fix with `--from ai-code-fix-revalidation`; if rejected, ask for another with
  `--from ai-code-fix` (ADR-365).

  Instead of a fix, an operator can exclude the breaking upgrade in the Plan section. From then on,
  a fix request for that branch is refused with
  `409 the plan has changed since the branch was applied`: no model is called. Resume with
  `--from transform` to build a branch without the upgrade (ADR-331). A proposal still pending from
  before the exclusion cannot be approved either: `--approve` is refused with the same `409` and
  nothing is committed. Reject it with `--reject <proposal-id>`, then resume with
  `--from transform` (ADR-332). A fix approved before the exclusion is not re-validated either:
  `--from ai-code-fix-revalidation` is refused with the same `409`, and with
  `409 the proposal is for a replaced apply attempt` once a newer Apply attempt exists. Nothing runs
  (ADR-333).

Apply refuses with `409 the plan has changed since the transform` when the latest plan moves Node,
or excludes dependency upgrades, differently from the Transform proposal, for example after an
exclusion made in the Plan section. Nothing is pushed; resume with `--from transform` (ADR-330).

Since ADR-212, import verification also checks dependency upgrades. If an upgrade no longer exports
a name the code imports, Apply stops the run and the runner lists each package and the names not
found (ADR-214). Fix the imports, or accept the warnings and resume with
`--from apply --acknowledge-verification-warnings`. Apply counts only a verification of the
Transform proposal it applies (ADR-336): after transforming again, resume with
`--from import-verification` so the new proposal is checked.

## 10. The result

The remote now has a branch `azilos-apply/<tenant>-<project>-<attempt>` with one commit. Observed:

```
$ git -C /path/to/remotes/demo-billing.git diff --stat main azilos-apply/acme-…
 .nvmrc                         |  2 +-
 AZILOS-MODERNIZATION-REPORT.md | 36 ++++++++++++++++++++++++++++++++++++
 package.json                   |  4 ++--
```

`.nvmrc` went `18` → `22`, `engines.node` `>=18` → `>=22`, and `is-number` `6.0.0` → `7.0.0`. Every
run from Apply onward makes a new attempt and a new branch (ADR-203).

## 11. Deploy and document the branch

Once a project has an Apply attempt, `POST /deploy` builds and runs that attempt's branch head, and
`POST /document` describes it. The head is Apply's commit, or the last approved AI fix (ADR-242).
Both responses name it in `sourceBranchName` and `sourceCommitSha`. Before the first Apply attempt,
both act on the original source, as before.

Since ADR-246 (B-011) the runner calls both itself, after the report, whenever the validation it
just read is green: something passed on the original commit and nothing regressed on the branch.
That is the end of step 9's first command when nothing regresses, or of `--approve <proposal-id>`
when the approved fix turns the validation green. With regressions left, or an inconclusive
validation, both phases are skipped and nothing is deployed.

They need, in addition to step 6:

```
# Deploy (ADR-043): the repository's own root Dockerfile. A build that installs dependencies
# needs the network; the default is `none` (ADR-090).
export DEPLOYMENT_BUILD_NETWORK=default

# Document (ADR-038): an AI narrative, opt-in per tenant.
export DOCUMENT_GENERATION_CONSENTED_TENANT_IDS=acme
```

Without a cloud gateway, the stub answers file from step 6 needs a Document answer too, for
example one given whenever the facts describe the Apply branch:

```json
{
  "whenInputContains": ["\"applyBranch\""],
  "response": { "overview": "demo-billing upgraded its dependencies on an Apply branch.", "openItems": [] }
}
```

The run then ends with lines like these (shape from the runner's own tests; **not run** against
`demo-billing`):

```
report: succeeded (200)
deploy: succeeded (201)
document: succeeded (201)
pull-request: skipped (pull request is not configured)
...
Deployed azilos-apply/<tenant>-<project>-<attempt> at <commit> as container <container>.
Documented azilos-apply/<tenant>-<project>-<attempt> at <commit>: <overview>
The run is complete: nothing awaits approval.
```

- Deploy runs real infrastructure, so only an `admin` may run it (`deployment:execute`, ADR-073).
  Run as an `operator`, the run stops at `deploy` with `failed (403) forbidden`; resume as an admin
  with `--from deploy`, or go straight to Document with `--from document`.
- `deploy` is skipped, and `document` still runs, when Deploy is not configured
  (`DEPLOYMENT_TARGET_KIND` unset) or the branch has no root Dockerfile (`no Dockerfile`).
  `document` is skipped when Document is not configured or the tenant has not consented
  (`PUT /document/consent`, ADR-039, or the dashboard's **AI Usage & Consent** view, ADR-294).
- Any other refusal stops the run, like every other phase: another readiness blocker
  (`not ready: drift_detected`, ...), a failed build or container (`deployment failed: ...`), or a
  moved or deleted branch (`409 the apply branch has moved`, `409 the apply branch no longer exists`,
  ADR-350). Resume with `--from deploy` or
  `--from document`; for a moved or deleted branch, build a new one with `--from apply` instead
  (ADR-366). A resumed run reads the latest stored validation
  (`GET /projects/<project-id>/apply/validation`) and deploys only if it is green and belongs to
  the latest Apply attempt (`GET /projects/<project-id>/apply`, ADR-326). After a new Apply, it
  skips every finishing phase (`the validation is of an older apply attempt`): run the Apply
  validation again, for example with `--from apply-validation`. It must also have checked that
  attempt's branch head, which `GET /apply` names as `branchHead` (ADR-327). After an approved AI
  fix whose re-validation did not complete, it skips every finishing phase
  (`the validation is not of the apply branch's head`): resume with
  `--from ai-code-fix-revalidation`. The runner prints the remedy after each of these skips, and
  after `no apply validation` (ADR-371).
- A plan changed after the validation stops the run at `deploy` with
  `409 the plan has changed since the branch was applied` (ADR-334): the latest plan moves Node,
  or excludes dependency upgrades, differently from the Apply branch. Nothing is built or stored.
  Build a branch from the plan with `--from transform`. Document refuses the same way, before the
  AI call (ADR-335), so a run resumed with `--from document` stops at `document`.

The same routes can still be called by hand, with platform-api running:

```
curl -sS -X POST http://127.0.0.1:3000/projects/<project-id>/deploy -H "Authorization: Bearer <token>"
curl -sS -X POST http://127.0.0.1:3000/projects/<project-id>/document -H "Authorization: Bearer <token>"
curl -sS -X POST http://127.0.0.1:3000/projects/<project-id>/deploy/stop -H "Authorization: Bearer <token>"
```

The runner never stops a deployment; `POST /deploy/stop` is how to stop the container it started.

`tests/integration/end-to-end-dependency-regression.integration.test.ts` runs the whole path with
the runner (ADR-244, ADR-246): the first run stops at the approval gate, and the second,
`--approve`, re-validates the fix green, deploys and documents it. Deploy answered `201` with
`status: running` at the fix commit. Inside the container, `src/welcome.js` was the fixed file and
the upgraded dependency was installed. Document answered `201` with `applyBranch` among its
sources, at the same commit.

Deploy refuses with `409` when the latest Apply attempt failed and has no branch. It also refuses
with `409` when the branch tip is no longer the commit Azilos recorded, for example after a manual
push. Document refuses the first case the same way. Deploy and Document also refuse with `409`
when the latest plan no longer agrees with the Transform proposal the branch was built from
(ADR-334, ADR-335).

## 12. Open a pull request for the branch (ADR-287)

Once the branch's validation is green, Azilos can open a pull request from the Apply branch into
the branch the run started from, on GitHub, with the modernization report as its description. It
is off unless an `admin` turns it on for the project, and it needs a GitHub repository, not the
bare repository on disk from step 5.

Configuration, in addition to step 6:

```
# The allowlisted remote is the GitHub repository itself.
export GIT_SOURCE_PROVIDER_REMOTES=demo-billing=https://github.com/<owner>/<repository>.git

# The write credential Apply pushes with is also the token the pull request is opened with, so it
# needs permission to push branches and to open pull requests in that repository.
export AZILOS_APPLY_TRANSFORMATION_GIT_CREDENTIAL='<github-token>'

# Only for GitHub Enterprise Server; GitHub.com needs neither.
export GITHUB_API_BASE_URL=https://<host>/api/v3
export GITHUB_REPOSITORY_HOST=<host>
```

Without `APPLY_TRANSFORMATION_TARGET_KIND=git` or without the write credential, the route answers
`500 pull request is not configured`. A `GITHUB_API_BASE_URL` that is not an http(s) URL stops
platform-api at startup.

Turn it on for the project, as an `admin` (ADR-268):

```
curl -sS -X PUT http://127.0.0.1:3000/projects/<project-id>/pull-requests/opt-in \
  -H "Authorization: Bearer <token>" -H 'content-type: application/json' -d '{"enabled":true}'
```

Since ADR-288 the runner opens the pull request itself, as its last phase, after Deploy and Document
and only when the validation is green. It ends with a line like this (shape from the runner's
tests; **not run** against GitHub):

```
pull-request: succeeded (201)
...
Opened pull request #7 from azilos-apply/<tenant>-<project>-<attempt> into main: https://github.com/<owner>/<repository>/pull/7
Recorded as opened by <principal> at <time>.
The run is complete: nothing awaits approval.
```

Since ADR-533 the runner reads the pull request back from its record (`GET`, below) after opening
it, and prints what was recorded. If the record cannot be read, the run stops at `pull-request`
with `pull request #<n> was opened, but its record was not read: <why>`. The pull request is open
on GitHub then; resuming with `--from pull-request` finds it open and records it.

- The phase is skipped when the route is not configured (`pull request is not configured`), and
  when the project has not opted in (`no pull request was opened: not_opted_in`). Opt in, then
  resume with `--from pull-request`.
- Opening a pull request needs an `admin` (`source:mutate`, like Apply's push). Run as an
  `operator`, the run stops at `pull-request` with `failed (403) forbidden`; resume as an admin with
  `--from pull-request`.
- Any other refusal stops the run with the route's reason, for example
  `no pull request was opened: validation_stale` or
  `the Git host did not open the pull request: rejected`.
- A resumed run (`--from pull-request`) reads the latest stored validation first, like
  `--from deploy`, and asks for the pull request only if it is green.

The route can still be called by hand, also as an `admin`:

```
curl -sS -X POST http://127.0.0.1:3000/projects/<project-id>/apply/pull-request \
  -H "Authorization: Bearer <token>"
```

- `201` returns the pull request's `url` and `number`, with the branch, base and commit it opened
  from. Asked again, it answers `200` with `alreadyOpen: true` and the same pull request.
- `409` with a `reason` means Azilos decided not to open one and did not contact GitHub:
  `not_opted_in`, `apply_not_succeeded`, `base_branch_unknown` (an attempt from before ADR-267),
  `not_validated`, `validation_stale` (an AI fix was approved after the validation; re-validate),
  `validation_inconclusive`, `validation_regressed` or `plan_changed` (the plan moves Node, or
  excludes dependency upgrades, differently from the branch, for example after an exclusion made
  since the validation; Transform and Apply again).
- When the latest Apply attempt pushed no branch, this route (`apply_not_succeeded`), Deploy
  (`409 the latest apply attempt has no branch to deploy`) and Document
  (`409 the latest apply attempt has no branch to document`) refuse until an Apply attempt pushes
  one. The runner's stop says to read why it failed (`GET /projects/<project-id>/apply`) and build
  a branch with `--from apply` (ADR-370).
- `502` with a `reason` means GitHub refused or could not be reached: `remote_not_allowed`,
  `remote_unsupported` (the remote is not `https://<host>/<owner>/<repository>`), `rejected` (for
  example a token without permission) or `unreachable`. platform-api logs GitHub's answer.
- A pull request GitHub confirmed is audited as `platform-api.projects.apply.pull-request`, and
  platform-api logs its URL.
- Since ADR-533 it is also recorded in `apply_pull_requests`: one row per pull request, with the
  Apply attempt, number, URL, branches, the principal who opened it and when. A pull request found
  already open is recorded once, the first time. `azilos_app` may only insert and read these rows.
  `provision-schema` creates the table.

The latest recorded pull request can be read by anyone with `lifecycle:read`:

```
curl -sS http://127.0.0.1:3000/projects/<project-id>/apply/pull-request \
  -H "Authorization: Bearer <token>"
```

- `200` returns `applyAttemptId`, `number`, `url`, `headBranch`, `baseBranch`, `openedBy` and
  `openedAt`.
- `404 no pull request recorded` means none was opened for this project, or it was opened before
  ADR-533; `404 not found` means the project does not exist for your tenant.
- It needs only the database and OIDC, not the Git write credential.

The dashboard's project view has a **Pull request** section, after the modernization report
(ADR-289). It shows whether pull requests are on, with **Turn on**/**Turn off** (the same `PUT`, so
only an `admin` succeeds), and while they are on, **Open pull request** (the same `POST`). It shows
the pull request as a link, or the route's refusal with its reason explained. When the page loads,
it reads the record above and shows the latest pull request with its state, who opened it and
when (ADR-561); one opened from the section replaces it until the next load.

`tests/integration/platform-api-apply-pull-request.integration.test.ts` runs this route, and the
runner's `--from pull-request`, against real PostgreSQL and a local fake of GitHub's API. Neither
was **run** against GitHub itself.

## 13. Trial several real repositories (ADR-481)

`trial-repositories` takes a list of Git URLs and, for each in turn, creates a project (step 8) and
runs the runner's sequence (step 9 and on) as far as it gets. It prints one Markdown table: per
repository, the project, the package manager, the phase reached, the outcome (`finished`,
`awaiting approval` or `stopped`), what Apply validation found, and why the run stopped or what it
skipped. The package manager is the one Apply validation installs with (ADR-249), as Understand
names it (ADR-482): `npm`, `pnpm`, `yarn-classic`, `yarn-berry`, or `none` without a root
`package.json`.

```
pnpm --filter @azilos/platform-api exec tsx src/trial-repositories.ts \
  [--output <file>] [--opt-in-ai-code-fix] <git-url> [<git-url> ...]
```

It uses the same configuration and `AZILOS_OPERATOR_BEARER_TOKEN` as the runner, with
`SOURCE_PROVIDER_KIND=git`. You do not add the URLs to `GIT_SOURCE_PROVIDER_REMOTES`: for this
process only, each is allowed as the remote `trial-<n>-<name>`. A URL with a credential in it
(`https://user:token@…`, or a token as the username, `https://token@…`) is refused; private
repositories are reached with `GIT_SOURCE_PROVIDER_CREDENTIAL`. Whatever AI
adapter is configured answers the fix requests. The trial never approves or rejects a proposal and
never opens a pull request: it answers both routes itself, without calling them. Apply still
commits its branch to each repository, as in step 9, when `APPLY_TRANSFORMATION_TARGET_KIND=git`
and the credential may push there; without that, the row stops at `apply`. A repository that
stops, or fails, does not stop the next one. `--output` also writes the table to a new file; it
refuses to overwrite one, and refuses before any repository runs.

Each repository gets a new project, and a new project is not opted in to AI code fixes (ADR-738),
so without more, every row's `ai-code-fix` phase is skipped with `ai project opt-in required`.
`--opt-in-ai-code-fix` turns AI code fixes on for each project the trial creates, right after
creating it (`PUT /projects/<project-id>/ai-code-fix/opt-in`, as on the project's page), and is
recorded in the audit log like any other opt-in (ADR-771). The bearer token's principal must then be
an `admin`; otherwise the opt-in is refused and that row stops at `ai-code-fix-opt-in` with the
answer (`403 forbidden`), before its run. The tenant's own consent (`PUT /ai-code-fix/consent`) is
still needed, and the flag does not grant it.

The command exits `0` once every repository has a row, and `1` when it could not start. If the
table cannot be written to the `--output` file, it is still printed, and the command exits `1`. It
never runs in CI. **Not run** against real repositories yet; its unit tests drive a fake server and
the real one without a database.

## Known limits of this run

- **Apply validation was inconclusive here.** `npm install` failed on both sides with
  `SELF_SIGNED_CERT_IN_CHAIN`. The authoring machine reached the registry through a TLS-intercepting
  proxy, and the `node:18`/`node:22` containers do not trust its certificate. On a machine whose
  containers reach `registry.npmjs.org` directly, the install should get further. That was **not
  observed** here. When nothing passes on the original commit, Azilos reports "inconclusive"
  rather than "no regressions" (ADR-204). Since ADR-537, `CONTAINER_EXTRA_CA_CERTS_FILE` (the
  proxy's certificate, an absolute path on the Docker host), `CONTAINER_HTTPS_PROXY`,
  `CONTAINER_NO_PROXY` and `CONTAINER_NPM_REGISTRY_URL` give the validation containers what such a
  machine needs (`installation-guide.md` §7); this run has **not** been repeated with them.
  ADR-539's integration test shows the same failure, and the install succeeding with the authority,
  against a registry served under a test authority.
- The vulnerability scan and import verification were skipped as "nothing to scan" and "nothing to
  verify" for this repository, which had one dependency and no lockfile. The scan reads only
  versions a lockfile resolves (`package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`). Import
  verification then checked only dependencies declared at different versions across manifests;
  since ADR-212 it also checks dependency upgrades, so this run's `is-number` upgrade would now be
  verified. Since ADR-211 the runner explains each such skip; the output above predates both.
- The dashboard (`apps/dashboard`) was not part of this run.

## Stopping

Ctrl-C platform-api and the identity provider, then `docker compose down`.
