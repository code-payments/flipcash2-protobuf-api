# AGENTS.md

The Flipcash Protobuf API defines the gRPC services and models shared by Flipcash clients and servers. The `.proto` files under `proto/` and their comments are the contract. Commit schema changes together with their regenerated Go and TypeScript under `generated/`. Documentation-only changes need no regeneration or Go checks.

If a task assignment explicitly specifies its own procedure (which checks to run, how to pin a dependency), follow it where it differs from the procedures here. It never loosens a safety rule in this file.

## Layout

Services and their request and response messages live in `proto/<domain>/v1/<name>_service.proto`. Put shared domain types in `model.proto` and common identifiers in `proto/common/v1/common.proto`. KYC has a separate directory and package per provider under `proto/kyc/<provider>/v1/`. Keep each provider's models separate.

## Generating and verifying

Generation needs Docker. Verifying the generated Go needs Go at the version in `go.mod`. For a schema change, run the full `make`, then both Go checks.

```bash
make               # clean, build both images, generate everything
make go            # Go only
make protobuf-es   # TypeScript only
go build ./...     # generated Go compiles
go mod tidy -diff  # module files match what the generated code imports
```

All three `make` targets delete generated output. Full `make` removes `generated/` before building the images. Each language target clears its own output directory. The Makefile runs Docker without `--user`.

**Ordinary regeneration.** Before running any of them or starting a merge or rebase, both commands below must succeed and print nothing. The first checks staged and unstaged changes. The second catches untracked files, including ignored ones.

```bash
git status --porcelain -- generated/
git ls-files --others -- generated/
```

If either check fails, prints anything or leaves you unsure about existing work, stop and report it. Never stash, commit or discard existing work without the user's authorization.

**Merge or rebase conflicts in `generated/`.** Resolve source conflicts first and recheck field and enum numbers for collisions. Regenerate only if every change under `generated/` came from Git's merge or rebase, nothing else has edited or staged files there since it began, and `git ls-files --others -- generated/` still succeeds with no output. If you can't confirm all three, stop and report. Otherwise run `make`, inspect the output as below and stage it, including `index.ts` files. If regeneration fails during conflict resolution, stop and report. Don't attempt recovery or another fix.

**Recovery.** Only after a failed ordinary regeneration, with no unresolved merge or rebase conflicts, restore any tracked generated files it left missing. This leaves modified and untracked files alone.

```bash
git ls-files -z --deleted -- generated/ | xargs -0 git restore --
```

## Generated code

Never hand-edit or hand-merge anything under `generated/`, including indexes. Because `.gitattributes` disables text diffs there, inspect tracked changes with `git diff --text HEAD` or commits with `git show --text`. Read new untracked files directly. Check the expected output for each edited proto in both `generated/go/` and `generated/protobuf-es/`, following the full path below `proto/` (including `kyc/coinbase/v1/`).

- Go generates messages, validators (`Validate()` and `ValidateAll()`) and gRPC stubs for services. The committed TypeScript uses the class-based Protobuf-ES v1 API. Adding the first service to an existing proto adds `*_grpc.pb.go`, `*_connect.ts` and a local `index.ts` export for Connect. The root index gains no line.
- The root TypeScript `index.ts` gets one export per proto. A new file in an existing domain adds an expected duplicate. The namespace joins every directory above the version in path order, capitalizing each first letter (`kyc/coinbase/v1` becomes `KycCoinbase`).
- Barrels follow filesystem-dependent `find` order. For each changed existing index, set `file` to its repo-relative path and run `diff <(git show HEAD:"$file" | sort) <(sort "$file")`. Keep duplicates when sorting. Expect only new exports or no difference. Check new indexes against the generated files. Commit expected exports and reorderings.

The images are only partly pinned. They install `protoc` from apt on floating base images, clone the latest `googleapis` and install unversioned npm generators. A fresh build may fail or change unrelated output.

Expect only the edited protos' generated output and the index changes above. Stop and report any other generated change, even a single unrelated `protoc` version header. Don't commit it, hand-fix it or change the tooling to work around it.

## Adding a proto file or service

- Both generators discover `.proto` files with `find`. For a new service, add a link to the actual proto in the README's **Services** list. Two existing links are stale. Account lives in `proto/account/v1/flipcash_account_service.proto` and Blocklist in `proto/blocklist/v1/blocklist_service.proto`.
- Follow a neighbouring header. For a new domain use `package flipcash.<domain>.v1`, `go_package` of `github.com/code-payments/flipcash2-protobuf-api/generated/go/<domain>/v1;<domain>pb`, `java_package` of `com.codeinc.flipcash.gen.<domain>.v1` and `objc_class_prefix` of `FPB<Domain>V1`. For KYC include both directories in order as in `proto/kyc/coinbase/v1/kyc_service.proto`.
- Preserve the shipped exceptions in their files. Account uses Go package `acountpb`, event uses Java package `com.codeinc.flipcash.gen.events.v1` and `proto/activity/v1/model.proto` uses `FCPBActivityV1`.
- Keep imports acyclic. Check the graph with `grep -r '^import' proto`. Keep `common/v1` a leaf. It must never import another Flipcash domain.

## Compatibility

- Make additive changes with fresh field numbers. Never renumber or retype existing fields. Append enum values and never renumber existing ones.
- Preserve wire and JSON compatibility and all public names, including generated APIs, fields, messages, enums, enum values, services and RPCs.
- Prefer `[deprecated = true]`. Any public removal requires the user's explicit approval. For an approved field removal, reserve both its number and name and document its replacement.
- For breaking changes, add a new version directory such as `proto/<domain>/v2/` and preserve v1.

## Conventions

- **Style.** Match local indentation and alignment. Use `snake_case` fields, `PascalCase` messages and enums, and `SCREAMING_SNAKE_CASE` enum values. Nest types used only within one request or response.
- **Validation.** Give constrained fields `protoc-gen-validate` rules following similar fields. Mark required messages and required `oneof` groups explicitly.
- **Authentication.** For `common.v1.Auth`, sign the serialized enclosing message with `auth` unset. Follow local numbering and use field 10 for new domains. Require auth where the contract calls for it. Some RPCs allow optional auth. For streams, follow the RPC's contract. `StreamEvents` authenticates in the first message's `Params`.
- **Results.** A typical response has a nested `Result` enum with `OK = 0` and `Result result = 1`. Document when each payload is set. Stream responses can use a `oneof` instead.
- **Pagination.** Follow the RPC's comments for ordering, limits and cursors. Where `QueryOptions` uses an opaque paging token, omit it initially and echo the returned token unchanged. Some responses omit `paging_token` and `has_more`.
- **Comments are the contract.** Document every new RPC and non-obvious field with `//` comments. Update them with every behaviour change.

## Commits, PRs and releases

- Every commit subject and PR title uses conventional commits (`type(scope): summary`). Start the imperative summary lowercase. Use `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `chore`, `ci` or `build`. The optional scope names the domain. Mark breaking changes with `!` after the type or scope.
- PRs are squash-merged to `main`. A single commit supplies the subject. For multiple commits the PR title summarizes the whole change. GitHub appends `(#N)`.
- Releases are separate semver tags (`vMAJOR.MINOR.PATCH`) cut when consumers need a change. Additive API changes bump MINOR. Never tag or release unprompted.
