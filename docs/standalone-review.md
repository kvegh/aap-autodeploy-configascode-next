# Standalone bootstrap development review

**Review incomplete.** Development evidence updated 2026-12-18 CET.
The shared job image and token handling now have explicit requirements.
Live compatibility and functional acceptance remain open.

## Scope and baseline

This assessment covers the standalone entry, input checks, reused stages 60/70,
their directly called checkout/label/check tasks, and the available input
fixture. The temporary first AAP uses the supplied RHEL configuration.
The user withdrew the requirement for full parity with managed AAPs.
The original review covered configuration of an installed Gateway. See the
[installer checks](#installer-execution) for the later host and installation work. The temporary
VM stays outside CaC, managed inventory and the CMDB. Verify that it
can deploy a managed AAP without enrolling itself.

The [review policy](https://github.com/kvegh/Agent_generated_code_review/blob/ee8db41797988d4e9b9fbfdf7c7b66f4dc410a36/README.md)
and [CoP guide](https://github.com/redhat-cop/automation-good-practices/tree/fb5fcd6f03c544909dbad352a352b421c41d7203)
match the upstream revisions checked during this review.

Evidence keys used below:

| Key | Repository source and inspected behavior |
| --- | --- |
| Entry | `playbooks/configure-aap-from-scratch.yml`: localhost/local/no-become, hidden unsafe password prompt, input guard, temporary download, two shared task imports, unconditional cleanup after normal task failures. |
| Inputs | `playbooks/tasks/bootstrap-inputs.yml`: explicit DNS/admin, managed-variable refusal, TLS, protected local Git and Vault inputs. `bootstrap-checkout.yml` requires seven private paths after download. |
| Platform | `playbooks/60-aap-platform-config.yml` and `playbooks/tasks/aap-platform-config.yml`: login, tokens, subscription, filetree reader and dispatch. |
| Base | `playbooks/70-aap-base-content-config.yml` and `playbooks/tasks/aap-base-content-config.yml`: credential reset, bounded reader and dispatch, content sync, shared image guard, labels and deployed checks. `tests/check-bootstrap-base.yml` supplies synthetic platform facts. |
| Checkout | `playbooks/tasks/private-repository-download.yml`: supplied local checkout is preserved; only the other branch downloads. |
| Labels | `playbooks/tasks/project-label-add.yml`, `project-label-inventories.yml`: append-once preprocessing and organization-bound association. |
| AutoDeploy content | `playbooks/tasks/bootstrap-autodeploy.yml`: restricts selection to aap_autodeploy/aap-content, resets prior reader resources, reuses usecase-stages/usecase-apply. `usecase-apply.yml` excludes launch dispatcher roles and guards explicit prerequisite launches by usecase-infra; application is skipped in check mode. Stage 70 calls it only for standalone after Base checks. |
| Tests | `tests/check-bootstrap-inputs.yml`: valid input plus expected target/version/credential-file refusals. `tests/tasks/check-deployed-base.yml`: supported read-only Controller queries and object assertions. |
| Content fixture | `tests/check-bootstrap-content.yml`: check-mode production reader/reset path, nine Base templates/two inventories followed by AutoDeploy-only lists, own labels, no remaining inventory/source definitions and selected EE bindings. Source inspection is not an execution result. |
| Dependencies | `collections/requirements.yml`: exact controller 4.8.11, CoP 4.11.1/extended 4.13.1; platform/hub are transitive dependencies. |
| Decisions | `design_decisions_history.md`: “Purpose of the standalone AAP configuration” and 2026-12-15 local-path retention support first-installation entry and shared-stage reuse. |

The standalone integration starts at b03306e and private b1699f1.
It includes the shared job definitions and checks from public 9dce82a
and private 2365a2e. The earlier counts below describe the previous
seven-job fixture. See the decision history for the integration revisions.

## Current evidence and limits

Version 1.25.0 passed the local guard checks for both modes (22 tasks,
five expected refusals), clean-host checks (four tasks, three expected
refusals), installation inventory checks (four tasks), bundle checks
(34 tasks, two expected refusals) and RHEL checks (seven tasks).
Production lint and syntax passed. Automatic approval review rejected the
combined CLI check because the installation path can delegate over SSH.
The full CLI check remains unverified for this version. No remote test ran.

Standalone 1.24.1 on 2026-12-18 CET passed the combined offline Base and
content check (288 OK) and managed Base check (34 OK). The stage test
passed with 461 OK and two expected refusals. The Base definitions include
both publication jobs. No launch occurred. Strict lint passed 15 files.
The paired configuration passed 50 platform and 45 VM checks for each
of managed, standalone first and repeat inputs. The temporary host
installation and real HTTPS trust remain unverified. These checks cover
the shared definitions only. The older evidence follows.

1. Platform creates tokens only for an empty standalone set. It inspects
   scoped Gateway metadata and four local credentials before a repeat. Base
   uses the in-memory result and skips the per-VM file in standalone mode.
   The managed path retains its file. The synthetic token test passed with
   12 OK and two expected rescues for partial and foreign data. A separate
   read-only check on a managed controller confirmed the owner, application,
   scopes, expiry, masking and credential type fields. Standalone token use
   remains unverified.
2. Entry check mode validates local inputs only. It skips both applying stages.
   Native Vault startup precedes metadata guards. Validate the existing file
   before launching Ansible. Separate synthetic Git and Vault files passed
   the CLI check with 7 OK. The input fixture reported 11 OK and three
   expected refusals. The managed play syntax and nine label checks passed.
   No real credential source was used for these tests.
3. The user required the same pinned job image and local registry credential
   for both paths. Only the image source differs. The earlier stock image
   proposal is superseded. Test Drive retrieval, local Hub digest, project
   sync, collection installation and a representative job on the actual image.
4. The content test passed with 245 OK, no changes and no API dispatch. It
   exercised the production reader and reset between Base and AutoDeploy.
   The earlier isolated tests reported 461 and 120 OK for use case stages.
   The stage 60 to 70 regression test used synthetic retained facts and the
   actual Base reader. It passed with 35 OK standalone and 34 OK managed.
   Both checks verified the restricted dispatcher list without contacting AAP.
   Focused strict production lint passed across 26 files after renaming a
   reserved variable in the test. These checks cannot establish live behavior.
5. The local controller 4.8.8, hub 1.1.0 and platform 2.7.20260812 differ
   from the target pins. The dependencies warn about DSA and to_native.
   Full lint, APME, secret and dependency scans, fresh and repeat runs,
   recovery and managed installation remain open. No tools were installed.

## Guide coverage

Each numbered directive is addressed. Embedded rules are listed within their
row or split in Coding style. `Pass (source)` applies only to the stated source
property. `Unresolved` requires evidence or completed implementation. `Justified
N/A` identifies requirements outside this bootstrap. Low-impact conventions
retained below are accepted under the policy's proportionality rule; this does
not approve operational or architectural changes.

### Automation structures

Source: [structures/README.adoc](https://github.com/redhat-cop/automation-good-practices/blob/fb5fcd6f03c544909dbad352a352b421c41d7203/structures/README.adoc).

| Directive | Outcome | Evidence / reason |
| --- | --- | --- |
| 2.1: simple, clear, declarative, focused automation | Pass (source) | Entry reuses stages; Inputs uses native assertions/stat/setup. No new framework/provisioner/plugin. |
| 2.2: landscape/type/function/component boundaries, reuse, reasoned exceptions | Pass (source) | Entry orders existing platform/Base functions. Keep numbered stages for workflow compatibility; a role layer would duplicate interfaces. |

### Naming

Source: [naming_conventions/README.adoc](https://github.com/redhat-cop/automation-good-practices/blob/fb5fcd6f03c544909dbad352a352b421c41d7203/naming_conventions/README.adoc).

| Directive | Outcome | Evidence / reason |
| --- | --- | --- |
| 3.1: descriptive consistent names, separators, extensions, understood abbreviations | Pass (source) | Hyphenated `.yml` files, component-prefixed snake_case variables. |
| 3.2: lowercase purpose/type repository names, length | Accepted deviation | Owner-selected names retained; renaming breaks consumers without helping this entry. Revisit only with an authorized repository migration. |
| 3.3: action/purpose playbooks, category variable files | Pass (source) | Entry names its action; private data paths retain current interfaces. |
| 3.4: typed short branches and conventional commit prefixes | Unresolved | Main agent owns publication. Existing owner instruction prefers focused imperative subjects; no Git mutation by this reviewer. |
| 3.5: lowercase/prefixed organization, team, credential, project, inventory, JT, workflow, EE, schedule names | Accepted deviation | Preserve existing readable AAP names and exact labels. A broad rename is a breaking migration with no standalone benefit; runtime uniqueness remains unverified. |

### Roles

Source: [roles/README.adoc](https://github.com/redhat-cop/automation-good-practices/blob/fb5fcd6f03c544909dbad352a352b421c41d7203/roles/README.adoc).

| Directive | Outcome | Evidence / reason |
| --- | --- | --- |
| 4.1.1: bounded functional outcome/interface, shared content and loose hierarchy | Pass (source) | Shared stages retain CoP filetree/dispatch/license roles; Inputs has one purpose. |
| 4.1.2: standard skeleton | Justified N/A | No new role. |
| 4.1.3: role release SemVer and pre-stable versioning | Justified N/A | No distributed role; repository version covered under 11.3. |
| 4.1.4: role argument/module prefixes, internal double underscore, unique tags, no dashed role names | Justified N/A | No role/module/tag introduced. Play variables use bootstrap/platform/Base prefixes. Third-party internals are not newly authored here. |
| 4.1.5: explicit/detected provider, existing provider respected, OS-default provider fact | Justified N/A | No OS service provider selection. |
| 4.1.6: distribution/version/provider data instead of branching tasks | Justified N/A | No guest distribution or package tasks. |
| 4.1.7: role distribution through collections | Pass (source) | Named collection roles reused; no vendored role. |
| 4.1.8: first-run check mode, truthful changes, reliable registered data, documented exceptions | Unresolved | Entry currently skips applying stages in check mode. First-run behavior needs final tests. |
| 4.1.9: actual second-run convergence and change reporting | Unresolved | Token creation is changing; existing-token reuse/repeated CaC need tests. |
| 4.1.10: declared support, required facts despite gather_facts:false, caching only when useful | Pass (source) | Explicit runner-user facts only; no speculative cache/platform matrix. |
| 4.1.11: platform-vars specificity/optional files, duplicate-load avoidance, minimum facts, reusable reader | Justified N/A | No platform variable hierarchy added; runner identity is explicit. |
| 4.1.12: most-specific/default tasks, first_found/skip, absolute role paths, bracket facts | Justified N/A | No platform task selection. Dot access assessed under 9.3. |
| 4.1.13: provider task/variable files and supported paths | Justified N/A | No provider abstraction. |
| 4.1.14: managed header, no timestamps, backups, replacement disclosure, role template paths | Unresolved | Standalone skips external token writes. Partial-run recovery needs live validation. No OS template introduced. |
| 4.1.15: small constants, documented defaults, no unsafe invented defaults, precedence | Pass (source) | Required target/password/checkout have no invented defaults. Eight paths encode the existing private interface. |
| 4.1.16: FQCN examples and reserved example addresses | Pass (source) | FQCN calls; fixture uses `.invalid`. Final README examples still need checking. |
| 4.1.17: README including interface, capabilities, unit/outcome, rollback, idempotency, atomicity | Justified N/A | No role published; equivalent project entry instructions/recovery remain necessary. |
| 4.1.18: no fixed host groups inside reusable roles | Pass (source) | Explicit API target, not managed inventory discovery; standalone selects localhost. |
| 4.1.19: subtask prefixes for role logging | Justified N/A | New file is not a role; descriptive action names identify the checks. |
| 4.1.20: early argument_specs validation | Pass (source) | Native assertions before configuration; no new role requiring argument_specs. |

### Collections

Source: [collections/README.adoc](https://github.com/redhat-cop/automation-good-practices/blob/fb5fcd6f03c544909dbad352a352b421c41d7203/collections/README.adoc).

| Directive | Outcome | Evidence / reason |
| --- | --- | --- |
| 5.1: collection at type/landscape level | Justified N/A | No collection created. |
| 5.2: documented collection inputs referenced through role defaults | Justified N/A | Existing upstream interfaces retained; no collection interface added. |
| 5.3: README, license link, runtime/dependencies and plugin docs | Justified N/A | No collection authored. Installed dependency/runtime evidence remains unresolved. |
| 5.4: root license and differing per-file license headers | Justified N/A | No collection/imported implementation added. |

### Playbooks

Source: [playbooks/README.adoc](https://github.com/redhat-cop/automation-good-practices/blob/fb5fcd6f03c544909dbad352a352b421c41d7203/playbooks/README.adoc).

| Directive | Outcome | Evidence / reason |
| --- | --- | --- |
| 6.1: simple orchestration and role reuse | Pass (source) | Entry imports shared stages; stages invoke CoP roles. |
| 6.2: avoid mixing top-level tasks and roles sections | Pass (source) | Tasks/include_role and ordered import_playbook; no competing roles section. |
| 6.3: independently meaningful tags, no unsafe partial purpose, documented tags | Pass (source) | No partial tags added. Arbitrary skip/start/tag execution is not proven safe. |
| 6.4: verbosity for debug | Justified N/A | No debug output added. |

### Inventories and variables

Source: [inventories/README.adoc](https://github.com/redhat-cop/automation-good-practices/blob/fb5fcd6f03c544909dbad352a352b421c41d7203/inventories/README.adoc).

| Directive | Outcome | Evidence / reason |
| --- | --- | --- |
| 7.1: authoritative sources without overlapping identity | Pass (source) | Versioned private configuration plus explicit unmanaged API identity; managed VM/version inputs refused. |
| 7.2: discovered facts versus desired settings | Pass (source) | Stat/setup registered separately from CMDB/catalog desired data. |
| 7.3: structured hosts/groups/host_vars/group_vars and Ansible settings | Justified N/A | Existing private structured data is read without importing managed hosts. |
| 7.4: native host iteration, limits and parallelism instead of host lists | Justified N/A | One API target. Loops cover paths/resource types, not guest provisioning. |
| 7.5: few scopes, precedence awareness, no input/fact collisions | Unresolved | Cross-play runtime values are required, but final token integration and conflict handling need tests. No arbitrary override contract is established. |
| 7.6: persistent inventory desired state instead of extra vars | Accepted deviation | Owner-selected first-installation entry supplies API identity/checkout locally. Desired objects remain versioned private data. Registering that host would contradict scope. Revisit if used for normal managed deployment. |

### Plugins

Source: [plugins/README.adoc](https://github.com/redhat-cop/automation-good-practices/blob/fb5fcd6f03c544909dbad352a352b421c41d7203/plugins/README.adoc).

| Directive | Outcome | Evidence / reason |
| --- | --- | --- |
| 8.1: Ansible/Python development guidance, PEP8, intent comments | Justified N/A | No project-authored runtime Python/plugin in inspected path. |
| 8.2: plugin parameters, outputs, examples | Justified N/A | No plugin. |
| 8.3: reST class/function/error/return docstrings | Justified N/A | No runtime Python. |
| 8.4: type hints | Justified N/A | No runtime Python. |
| 8.5: pytest for plugin tests | Justified N/A | Native YAML guard fixture, not a custom plugin. |
| 8.6: consistent manual argspec style | Justified N/A | No argspec. |
| 8.7: small plugin entry and reusable module/plugin utilities | Justified N/A | No plugin/helper module. |
| 8.8: plugin-builder scaffolding | Justified N/A | No plugin created; no installation needed. |
| 8.9: useful sanitized errors and appropriate native result handling | Pass (source) | Guards state required correction; shared save failure reports status only. Runtime diagnostic adequacy remains untested. |

### Coding style: numbered and embedded directives

Source: [coding_style/README.adoc](https://github.com/redhat-cop/automation-good-practices/blob/fb5fcd6f03c544909dbad352a352b421c41d7203/coding_style/README.adoc).

| Directive | Outcome | Evidence / reason |
| --- | --- | --- |
| 9.1: valid identifiers, descriptive names, imperative task/play/block names, understood acronyms | Pass (source) | Component-prefixed snake_case, named action tasks. |
| 9.1: avoid numbered plays/roles | Accepted deviation | Keep 60/70 names used by existing workflows; rename adds compatibility risk without functional benefit. |
| 9.2: two-space indentation and indented lists | Pass (source) | New source follows repository style; lint outcome unresolved. |
| 9.2: wrap expressions, folded >-, list AND conditions | Unresolved | Assertions use lists; final strict lint must assess long expressions. |
| 9.2: basic syntax checks | Unresolved | Managed wrapper syntax passed after extraction. Dynamic tasks still need runtime checks. |
| 9.2: YAML arguments, true/false, positive boolean names | Pass (source) | Mapping arguments and aap_validate_certs/aap_from_scratch. |
| 9.2: names instead of routine comments | Pass (source) | Comments explain startup/ownership rationale. Full policy requires non-obvious intent comments. |
| 9.2: Jinja spacing, .yml, appropriate quoting, avoid gratuitous JSON | Pass (source) | Standard delimiters/extensions; REST body_format JSON is API transport. |
| 9.2: split long templates; avoid complex structured Jinja | Accepted deviation | Existing short label transformation is bounded. A new custom plugin adds packaging/testing cost; revisit if its schema grows. |
| 9.2: literal template-like input must remain literal | Pass (source) | Password prompt unsafe:true; actual brace-password regression still required. |
| 9.3: FQCNs | Pass (source) | Native/configuration/controller/hub calls use FQCNs. |
| 9.3: idempotency and lazy evaluation | Unresolved | Read-only guards; final token/repeat behavior untested. |
| 9.3: module before command before shell; justify commands | Pass (source) | No runtime command/shell added; URI gaps assessed below. |
| 9.3: bool conditions and numeric casts | Pass (source) | Flags filtered; owner UID from native integer facts; no user arithmetic. |
| 9.3: discrete task files | Pass (source) | Input checks separated from stage orchestration. |
| 9.3: bracket rather than dot access | Accepted deviation | Existing unambiguous schema keys use dot access. Broad conversion has low benefit/regression cost here; no colliding method key observed. |
| 9.3: no end_play; static play names; optional task templates only at end, no loop-item names | Pass (source) | No end_play/interpolated play names introduced. |
| 9.3: do not replace role inputs using set_fact; smallest scope | Unresolved | One localhost play retains the private prompt. Verify its precedence through a real standalone run. |
| 9.3: no ignored assertions/failures | Pass (source) | No blanket ignore_errors; fixture rescues require exact failed task; failed_when:false save followed by status assertion. |
| 9.3: old-Jinja comparison restrictions | Justified N/A | EL7/Jinja<2.10 is outside AAP 2.7 scope. Existing comparisons are not deprecated merely by this old-platform note. |
| 9.3: anchored exact regex | Pass (source) | Identity and repository patterns anchored. |
| 9.3: handlers instead of changed-result condition where suitable | Accepted deviation | Token result selects immediately needed data; deferred handler changes availability. Final repeat evidence still needed. |
| 9.3: reuse includes/imports | Pass (source) | Production guard and shared stages imported. |
| 9.3: batch packages; generic modules when suitable, provider modules when needed | Justified N/A | No OS packages/services in this path. |
| 9.3: avoid or justify lineinfile | Justified N/A | No new lineinfile/shared-registry text editing in entry/guard. |
| 9.3: limit copy, use appropriate templates/.j2/destination-like names | Unresolved | Final ciphertext write/mirror still needs recovery tests; ciphertext copy is a legitimate bounded blob write. No OS template. |
| 9.4: readable wrapping, multiline Jinja, folded strings and URL escapes | Unresolved | Final lint/readability after draft freezes. |

### AAP configuration as code

Source: [aap_configuration/README.adoc](https://github.com/redhat-cop/automation-good-practices/blob/fb5fcd6f03c544909dbad352a352b421c41d7203/aap_configuration/README.adoc).

| Directive | Outcome | Evidence / reason |
| --- | --- | --- |
| 10.1: Git-defined organizations/teams/credentials/projects/inventories/JTs/workflows/EE/schedules/settings | Pass (source) | Shared private CaC trees, not manual object substitutes. Reconstruction unverified. |
| 10.2: dependency-ordered dispatch | Pass (source) | Existing CoP dispatch; Base restricts second dispatch after sync. |
| 10.3: shared/environment group_vars | Accepted deviation | Existing private filetree read as data for unmanaged target; restructuring is unrelated migration. |
| 10.4: shared object files versus coupled JT bundles | Accepted deviation | Existing interface preserved without parallel definitions. Combined private dependency correctness still needs verification. |
| 10.5: encrypted/external secrets | Pass (source) | Protected source and hidden prompt; actual Vault data not inspected. |
| 10.6: exact CoP pin | Pass (source) | 4.11.1/4.13.1 pinned; resolved transitive versions still needed. |
| 10.7: repeat convergence and check/diff before application | Unresolved | Check currently validates inputs only; full repeat and safe diff evidence missing. |
| 10.8: CI/CD rather than manual apply | Accepted deviation | First-AAP bootstrap explicitly runs before deploying AAP exists. Another pipeline expands architecture; normal jobs remain managed. |

### Git workflow and versioning

Source: [git_workflow/README.adoc](https://github.com/redhat-cop/automation-good-practices/blob/fb5fcd6f03c544909dbad352a352b421c41d7203/git_workflow/README.adoc).

| Directive | Outcome | Evidence / reason |
| --- | --- | --- |
| 11.1: main trunk, reviewed short changes, no environment branches | Unresolved | Isolated worktree; final delivery/hosting controls owned by main agent. |
| 11.2: short-lived incremental work | Pass (source) | Focused entry-point change reuses stages; duration/merge outcome not inferred. |
| 11.3: consistent SemVer/CalVer | Unresolved | Repository uses numeric SemVer; final version/metadata pending. |
| 11.4: immutable annotated tags, no move/force/delete | Unresolved | No tag/remote mutation or release inspection. |
| 11.5: unchanged artifact promotion | Unresolved | No promotion; final exact revisions required. |
| 11.6: immutable production refs, no latest/main | Unresolved | Selected catalog ref consumed; project/image immutability or demo exception requires combined evidence. |
| 11.7: synchronized components | Unresolved | Final public/private/runtime pairing pending. |
| 11.8: PR review, required CI, protected main/no force/delete | Unresolved | Hosting not inspected/changed; no approval exception created. |
| 11.9: breaking-change documentation | Unresolved | Final README/history must state standalone inputs and managed compatibility. |

### Testing

Source: [testing/README.adoc](https://github.com/redhat-cop/automation-good-practices/blob/fb5fcd6f03c544909dbad352a352b421c41d7203/testing/README.adoc).

| Directive | Outcome | Evidence / reason |
| --- | --- | --- |
| 12.1: early syntax/lint, unit/integration and end-to-end | Unresolved | Native guard fixture exists; no execution by this reviewer. |
| 12.2: production-profile lint locally/CI | Unresolved | Focused lint passed. Full lint and CI evidence remain open. |
| 12.3: Molecule role create/converge/idempotence/verify/destroy | Justified N/A | No new role. Existing native fixtures suit API/guard orchestration; do not install framework without concrete gap/approval. |
| 12.4: supported platform matrix | Unresolved | Bounded to selected native runner/AAP 2.7; exact runtime/live behavior missing. No universal claim. |
| 12.5: independent custom extension pytest tests | Justified N/A | No module/plugin/filter added. |
| 12.6: actual second-run state and no unintended change | Unresolved | Required for final tokens/CaC and managed-path regression. |
| 12.7: behavior-oriented names | Pass (source) | Tests name valid/target/version/checkout outcomes; rescues assert actual failing task. |

### CI/CD and promotion

Source: [cicd_and_promotion/README.adoc](https://github.com/redhat-cop/automation-good-practices/blob/fb5fcd6f03c544909dbad352a352b421c41d7203/cicd_and_promotion/README.adoc).

| Directive | Outcome | Evidence / reason |
| --- | --- | --- |
| 13.1: pre-commit syntax/lint/secrets/format/newline/whitespace | Unresolved | No hook execution/configuration evidence inspected; no installation. |
| 13.2: equivalent required CI checks | Unresolved | No pipeline result established. |
| 13.3: fast targeted feedback, appropriate caching/parallelism | Pass (source) | Small offline guard fixture; no install/poll loop. Actual timing unknown. |
| 13.4: test versus publication/deploy credential separation | Pass (source) | Fixture needs synthetic files, not deployment secrets; CI credential isolation unverified. |
| 13.5: environment quality gates | Unresolved | No production promotion performed/authorized here. |
| 13.6: PR size/title/config/docs/conflict checks | Unresolved | No PR automation evidence. |
| 13.7: exact source/collection/EE deployment manifest | Unresolved | Draft hashes are source evidence only; final runtime/deployed record missing. |
| 13.8: prior revision, rollback trigger and validation | Unresolved | API/token work can partially complete; final recovery instructions needed. No automatic rollback/retry assumed. |

### Security

Source: [security/README.adoc](https://github.com/redhat-cop/automation-good-practices/blob/fb5fcd6f03c544909dbad352a352b421c41d7203/security/README.adoc).

| Directive | Outcome | Evidence / reason |
| --- | --- | --- |
| 14.1: no plaintext Git secrets; Vault/env/secret-store/AAP credential alternatives | Pass (source) | Hidden prompt/existing native Vault; Inputs metadata only. Final write still needs tests; no history scan. |
| 14.2: current/history secret scans, hooks/CI failure on findings | Unresolved | No scanner result supplied; none installed. |
| 14.3: server/organization push protection | Unresolved | Hosting not inspected; no permission change. |
| 14.4: minimum test/deploy permissions and target scope | Unresolved | Fixture offline; initial admin needed. Actual grants/RBAC require authorized runtime review. |
| 14.5: AAP credential objects instead of embedded values | Accepted deviation | First-AAP native entry cannot depend on source-AAP injection. Selected external Vault/hidden prompt implement approved boundary; deployed jobs retain existing credentials. |
| 14.6: documented/automated credential rotation | Unresolved | No rotation selected/performed. Persistent keys/sources must not change silently. |
| 14.7: image/dependency scans, SBOM, severity gates | Unresolved | No image built; selected existing job EE still needs provenance/scanning evidence. |
| 14.8: Git audit trail for configuration | Pass (source) | Owning CaC repositories; final publication/generated-token behavior unverified. |
| 14.9: environment segmentation and explicit cross-boundary traffic | Unresolved | No live network review; HTTPS alone does not establish segmentation. |
| 14.10: account/stale-credential/pipeline/RBAC audits and cadence | Unresolved | No operational access/hosting audit; focused source scope does not certify governance. |

## Supporting code and native alternatives

| Implementation / caller | Inputs, output and effects | Disposition / alternative |
| --- | --- | --- |
| Entry and Inputs | Identity, Git file, native Vault metadata and protected temporary download | Retain native assert/stat/setup/config lookup. No helper or service collection needed for filesystem/input validation. |
| Local image tools | Runner checks `skopeo --version` and `rclone version` before downloading the configuration. | Native command with fixed argv checks actual executables. Package metadata alone cannot verify launch. See [image transfer](bootstrap-image.md) for registry and archive steps. |
| Platform/Base CoP roles | Private CaC/login; configuration and sync | Retain current interfaces and pins. Use actual project certification records, not namespace as proof. Exact installed metadata/runtime is still missing here. |
| Platform token handling | Gateway login; tokens/encrypted Git/local file writes | Native platform.token/vault/copy suitable. GitHub Contents URI fills the file-commit gap in selected AAP collections; the standalone path uses native gateway_api and controller_api metadata checks and omits the Git write. |
| Checkout | Existing path or repository/ref/Git credential; path exposure or owned scratch download | Retain native tasks; no clone/reset helper. Separate download branch excludes Authorization on redirects and disables netrc. |
| Label Jinja block | Three bounded object lists; append missing label once, preserve existing labels; facts only | Retain with proportionality rationale. No selected role input performs this cross-object preprocessing; custom plugin packaging adds more maintenance than this bounded transformation. |
| Inventory label URI | Organization-bound inventory/label queries and existing token; association POST when absent | Retain documented pinned inventory-module labels gap. Native controller_api binds IDs; direct association fills only missing capability. No hidden retry/export. |
| Deployed Base check | Existing token/API and expected objects; read-only queries/assertions | Retain native lookup/assert. Configuration check is not a guest/customer-job functional test. |
| Guard fixture | Synthetic external mode-0600 files; actual guard/expected rescues | Retain existing native test approach. No new framework/real secrets; no result claimed by this reviewer. |
| AutoDeploy helper/content fixture | Local aap-content-only data; native reader reset, object labels and dispatch through existing usecase tasks | Retain existing reusable tasks rather than copy orchestration. No prerequisite stage may be selected. Source dispatch filtering excludes generic job/workflow launches; final integration must prove no CMDB assignment or runtime launch. The synthetic check-mode fixture does not establish a successful live apply. |

The CLI uses fixed argv for local tools. No project-authored runtime Python, PowerShell, shell, JavaScript, custom module,
lookup or filter is introduced by this inspected standalone path. The existing
bounded Jinja label transformation is included above rather than omitted because
it resides in YAML. Third-party collection implementations, all legacy helpers
and unrelated VM automation were not recursively audited.

## Remaining full-policy requirements

Actual supported-runtime identification, certification/compatibility evidence,
strict lint, completed APME validators, secret/dependency checks, proportionate
functional/recovery/idempotency tests, CaC reconstruction, README/history
consistency and final complete AAP end-to-end acceptance remain open wherever
evidence is absent above. No CIS benchmark/profile or host-compliance assessment
was performed; generic source checks cannot substitute for one.

The user-selected manual first-installation purpose takes precedence over
general unattended-AAP/CI-only recommendations. It does not exempt subsequent
normal deployed jobs from credential/runtime/functional-test requirements.
The first controller requires the same job image as a managed installation.
The bootstrap does not authorize tool installation or a second controller.

Next: inspect completed source, replace draft hashes/open items from actual
evidence, run the authorized focused checks and declared end-to-end scenario.
An input guard, syntax pass, health probe or object check alone must not be
reported as standalone bootstrap, managed deployment or formal acceptance.

## Installer bundle

In 1.25.0 the first installation reads the managed installer entry from
the shared image list. It requires a unique destination and SHA-256.
Builtin transfer modules cannot use the configured Drive remote. The native
`rclone copyto` command uses only the existing private configuration and
a temporary path. Cleanup removes the temporary transfer configuration
even on a handled failure. A synthetic executable in the bundle test
emulates one local transfer to exercise the selection, hash and cleanup
guards without a real Drive account. It is never deployed.

## Installer execution

The [AAP 2.7 containerized installer](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.7/install-proc_installing_containerized_aap)
runs as the dedicated non-root user. The shared tasks use native file,
user, package, template, copy and archive modules. No module in the
selected collections activates the RHEL trust store, enables logind
lingering or runs the vendor installer playbook. Those steps use
`update-ca-trust`, `loginctl enable-linger` and `ansible-playbook` with
argument lists. The standalone run retains the existing host name and
network settings. It checks port availability before installation and
uses a direct verified HTTPS request to check Gateway readiness before
authentication. The managed path retains its existing installer retry.

The user approved using the shared CA and required component and database
passwords for this demo. The temporary host receives the signing key.
Cleanup removes the staged key and inventory after the installer on
normal completion or handled failure. A stopped process can leave files
behind. Cleanup does not eliminate exposure on a compromised host.
Inspect partial runs and protect the installer log.

Offline verification covered both inventory variants, input checks,
existing files and account rejection, the installer selection and checksum,
syntax and strict production lint. Live registration, installation, CA trust,
first Hub import, deployment of a managed AAP and repeat behavior are open.

## RHEL package access

The host task file `playbooks/tasks/bootstrap-rhel.yml` requires one supplied
RHEL 9 VM with facts, privilege escalation, the standalone flag and the
runner's private checkout. Explicit first installation runs these tasks. No managed VM setup, disk expansion, system upgrade, proxy,
DNS or inventory write belongs to this task.

Check the enabled BaseOS and AppStream IDs first. For a mirror with other
IDs, pass the two IDs in `aap_bootstrap_repositories`. The
[DNF module](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/dnf_module.html)
does not expose a forced per-source metadata refresh with skipped sources
disabled. Use [DNF](https://dnf.readthedocs.io/en/latest/command_ref.html)
directly with an argument list. Checking the list first prevents the
refresh from treating disabled sources as enabled. A refresh error stops
the run and does not trigger a registration attempt.

If either ID is missing, use [subscription-manager identity](https://access.redhat.com/kb/7080864)
to distinguish an unregistered VM from a connection error. Preserve existing
registrations. Only the explicit unregistered result permits the existing
Vault-protected organization and activation key to be used. The certified
[rhc role](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/automating_system_administration_by_using_rhel_system_roles/using-the-rhc-system-role-to-register-the-system_automating-system-administration-by-using-rhel-system-roles)
also controls Insights enrollment. Its internal subscription module is private.
Use the already pinned [community.general.redhat_subscription](https://docs.ansible.com/projects/ansible/latest/collections/community/general/redhat_subscription_module.html)
for registration alone, without forced replacement. Check both sources again.

The RHEL fixture covers exact repository matching only. It skips host actions.
The assignment test checks the recorded hostname without any DNS zone input.
The Base content test renders without a launcher zone. Live acceptance must
verify both an unregistered and a prepared host, repeat behavior, unchanged
network settings, no managed entry and a successful deployment to a managed AAP.
