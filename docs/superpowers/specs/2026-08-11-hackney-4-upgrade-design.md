# Upgrading exvcr to hackney 4.x

**Date:** 2026-08-11
**Status:** Approved, ready for implementation planning
**Motivation:** CVEs in hackney < 4.0.1 require exvcr users to be able to run hackney >= 4.0.1.

## Background

`mix.lock` currently resolves hackney 1.23.0, pulled in transitively by
`{:httpoison, "~> 1.0 or ~> 2.0", optional: true}`. exvcr does not declare
hackney directly, even though its test suite calls `:hackney` directly and its
adapter mocks the `:hackney` module.

hackney 4.0.1 fixes ten reported vulnerabilities (five high, four medium, one
low), including atom-table exhaustion via URL schemes (CVE-2026-47067), HTTP
request splitting via CR/LF injection (CVE-2026-47075), and an Alt-Svc parser
infinite loop (CVE-2026-47066). Reaching it means crossing three major
releases.

httpoison 3.0.0 (2026-06-14) is the first httpoison to depend on hackney 4.0.
httpoison 2.x pins `hackney ~> 1.21`, so the two upgrades are inseparable.

## What actually breaks

Verified against the published hackney 1.23.0 and 4.7.2 tarballs, and against
httpoison 2.2.2 and 3.0.0.

### Response shape

`hackney:request/5` returns the body inline as of hackney 3.0.0:

```erlang
%% hackney 1.x
{ok, 200, Headers, ConnRef} = hackney:request(get, URL, [], [], []),
{ok, Body} = hackney:body(ConnRef).

%% hackney 4.x
{ok, 200, Headers, Body} = hackney:request(get, URL, [], [], []).
```

`request/5`'s full return set in 4.x (`hackney.erl:583-597`) is
`{ok, Status, Headers, Body}` | `{ok, Status, Headers}` (HEAD) |
`{ok, ConnPid}` (async or streamed upload) | `{error, Reason}`.

### Connection handles are PIDs

Connection handles became PIDs in hackney 2.0.0-beta.1. `hackney:body/1,2`
guards on `is_pid(ConnPid)` (`hackney.erl:712,717`). exvcr's synthesised
`make_ref()` handle would raise `FunctionClauseError`.

### `with_body` is ignored

`hackney.erl:1315-1318` reads the `with_body` option and discards it. The body
is always returned. exvcr's `:with_body in opts` branch is dead code against
hackney 4.

### `body/1,2` survives but changes meaning

Removed in 3.0.0, re-exported in 4.0.2 for one purpose only: reading the
response after `start_response/1` in streaming-upload mode. It is no longer
part of the ordinary request path.

### `:hackney_request` module deleted

Deleted in 2.0.0-beta.1, along with `hackney_connect`, `hackney_connection`,
`hackney_response` and `hackney_stream`. exvcr calls
`:hackney_request.encode_form/1` in its converter, and
`:hackney_connection.ssl_opts/2` in a test.

### OTP floor

hackney 4 requires OTP 27+.

### Transitive dependency set

`metrics` and `unicode_util_compat` are dropped. `h2`, `quic` and
`webtransport` are added. `certifi` moves to `~> 2.17`, `idna` to `~> 7.1`.

## What does not break

Three things that looked like breakage on first read but are not. Each was
verified directly rather than inferred from changelogs.

**`:hackney_url.qs/1` is exported by both 1.23.0 and 4.7.2** with identical
output. hackney 1.23's `hackney_request:encode_form/1` is literally:

```erlang
encode_form(KVs) ->
  Lines = hackney_url:qs(KVs),
  CType = <<"application/x-www-form-urlencoded; charset=utf-8">>,
  {erlang:byte_size(Lines), CType, Lines}.
```

exvcr takes `elem(2)` of that, which is exactly `hackney_url:qs(KVs)`. So
`:hackney_url.qs/1` is a drop-in replacement on *both* hackney generations, and
needs no version branch in either phase.

**`insecure_basic_auth` defaults to `true`** in hackney 4
(`hackney.erl:1668-1669`, `hackney_app:get_app_env(insecure_basic_auth, true)`).
The httpoison 3.0.0 changelog line "Basic auth over plain HTTP now requires the
`insecure_basic_auth: true` option" overstates it — httpoison does not set the
option, and hackney's default permits it. exvcr's basic-auth tests over
`http://` are unaffected, and are mocked in any case.

**Cassettes on disk are unaffected.** The synthesised reference is a runtime
artifact only; `handle_body_request/2` rewrites it to the real body before the
recording is persisted. `grep -rl '#Reference<' test/cassettes/` returns
nothing, confirming this empirically. Existing cassette libraries replay
unchanged under both phases.

## Modularity assessment

Phase 1's changes are confined to the hackney adapter. `Store`, `with_body`,
`is_reference` and `make_ref` appear nowhere outside `lib/exvcr/adapter/hackney*`.
`handler.ex`, `recorder.ex`, `mock.ex` and the `ExVCR.Adapter` behaviour are
untouched, and the `use ExVCR.Mock, adapter: ...` contract is unchanged.

The change makes hackney *more* uniform with its sibling adapters, not less.
Today hackney is the only adapter with a third source file, the only one that
mocks two functions rather than one, the only one overriding
`hook_response_from_cache/2`, and the only one placing a non-binary
(`reference()`) into `ExVCR.Response.body`. All four anomalies exist solely to
emulate hackney 1.x's two-step body retrieval.

The real cost of Phase 1 is reach, not architecture: the hackney adapter would
support one hackney generation at a time. Phase 2 buys that back.

The `elixir: "~> 1.15"` floor is project-wide and therefore does leak to
finch/ibrowse/httpc-only users, but 1.15 was already the de facto floor —
`mix.exs:23` uses `def cli/0`, which is 1.15+. The OTP 27 requirement does
*not* leak: it lives in hackney's own `.app` and is enforced only when hackney
is actually resolved, which optional deps prevent for non-hackney users.

### Alternative considered and rejected

Adding a second adapter module, `ExVCR.Adapter.Hackney4`, beside an untouched
`ExVCR.Adapter.Hackney`. By the letter this is more modular — two independent
adapters, no runtime detection, both generations supported indefinitely.
Rejected because it forces every user to edit their `adapter:` line, duplicates
roughly 200 lines that must then be maintained in lockstep, and leaves upstream
with two adapters that will quietly diverge. Worth reconsidering only if Phase
2's runtime dispatch proves unworkable in practice.

## Decisions

| Decision | Choice |
|---|---|
| Phase 1 version floor | `{:hackney, "~> 4.0"}`, `{:httpoison, "~> 3.0"}` |
| Elixir floor | `~> 1.15` (not `~> 1.17`; avoids leaking the OTP 27 floor) |
| Phase 2 compat scope | All four: runtime dual hackney support, httpoison 2.x+3.x, cassette compat, unchanged public API |
| Phase 2 mechanism | Behaviour + two implementation modules, memoized runtime dispatch |
| Phase 2 CI | Two lockfiles selected by a `HACKNEY_LINE` env var |
| Destination | Upstream PRs to `parroty/exvcr` |

Both phases target version `0.18.0`. They are alternative branches offered to
the maintainer, not a sequence — Phase 2 branches from `master`, not from Phase
1, and only one of the two would ultimately be merged.

Each phase gets its own implementation plan. They share no commits and can be
executed in either order or in parallel.

---

# Phase 1 — branch `hackney-4-upgrade`

**Principle:** exvcr's job is to faithfully emulate whatever hackney does.
hackney 4 returns the body inline, so exvcr returns the body inline. No
compatibility shims, no emulation of removed behaviour.

## `mix.exs`

```elixir
elixir: "~> 1.15"

{:hackney, "~> 4.0", optional: true},     # new — the test suite calls :hackney directly
{:httpoison, "~> 3.0", optional: true},   # was "~> 1.0 or ~> 2.0"
```

`extra_applications` already lists `:hackney`; hackney 4's `.app` declares
`h2`, `quic` and `webtransport`, so boot ordering is handled by OTP.

The declared Elixir floor (`~> 1.15`) is deliberately lower than what the
hackney adapter needs in practice (OTP 27, hence Elixir 1.17+). This is correct
rather than sloppy: `optional: true` means an Elixir 1.15 consumer using only
the finch, ibrowse or httpc adapter never resolves hackney and is unaffected.
Anyone who *does* resolve hackney 4 has its OTP 27 requirement enforced by
hackney's own `.app`. CI therefore tests 1.17+ only, even though the package
installs on 1.15.

## `lib/exvcr/adapter/hackney.ex`

Net deletion of the client-reference emulation layer:

| Delete | Reason |
|---|---|
| `alias ExVCR.Adapter.Hackney.Store` and the `Store.start()` call in `__using__` | Nothing left to store |
| `{:body, ...}` entries in `target_methods/0` and `target_methods/1` | `request/5` returns the body; nothing calls `body/1` |
| `handle_body_request/1,2` (all four clauses) | Dead, including its cassette-rewrite logic |
| The `make_ref()` / `:with_body` clause of `hook_response_from_cache/2` | `with_body` is read and ignored by hackney 4 |

`__using__/1` must still be defined — `ExVCR.Mock` does `use unquote(adapter)`
at `lib/exvcr/mock.ex:15` and every adapter defines its own. It becomes an
empty `quote do end`.

With the `make_ref()` clause gone, `hook_response_from_cache/2` reduces to
returning `response` unchanged in every case, which is exactly the default in
`ExVCR.Adapter`. The override is removed entirely.

`get_response_value_from_cache/1`'s override is **retained** — it handles the
HEAD three-tuple case (`body: nil`), which the default does not.

## `lib/exvcr/adapter/hackney/store.ex`

Deleted.

## `lib/exvcr/adapter/hackney/converter.ex`

```elixir
# response_to_string/1 — the fourth element is always a binary now
defp response_to_string({:ok, status_code, headers, body}) when is_binary(body) do
  %ExVCR.Response{type: "ok", status_code: status_code,
                  headers: parse_headers(headers), body: body}
end

# parse_request_body/1 — :hackney_request no longer exists
def parse_request_body({:form, body}) do
  :hackney_url.qs(body) |> to_string() |> ExVCR.Filter.filter_sensitive_data()
end
```

The `hackney_request_module/0` indirection is removed. The
`ref when is_reference(ref) -> inspect(ref)` branch is removed.

## Tests

- `test/recorder_hackney_test.exs:160` — `:hackney_connection.ssl_opts/2`
  becomes `:hackney_ssl.ssl_opts/2`.
- `test/adapter_hackney_test.exs` lines 43-49, 62-63, 79-81, 211-213 — drop the
  `:hackney.body(client)` call and bind the body from the four-tuple.
- `test/adapter_hackney_test.exs:95` `"hackney body request with invalid
  reference"` — deleted. The concept no longer exists.
- `test/adapter_hackney_test.exs:228` — the `with_body` loop is **retained**,
  repurposed as a regression test that the option is accepted and ignored while
  the body still arrives inline.

## Cassettes

No changes. Verified empirically: no cassette contains a `#Reference<` body.

## CI

Both OTP 25 / Elixir 1.14 legs are dropped — hackney 4 requires OTP 27+. The
matrix becomes OTP 27 / Elixir 1.17 and OTP 28 / Elixir 1.19, each with
`GLOBAL_MOCK` true and false.

## Docs

CHANGELOG entry marked breaking, including a migration note that
`:hackney.body/1` is no longer needed and that user code still calling it
inside a cassette block will now raise `FunctionClauseError` — that code is
already broken against real hackney 4, but exvcr will stop papering over it.
README dependency snippet updated. Version bumped to `0.18.0`.

---

# Phase 2 — branch `hackney-4-compat`

Branched fresh from `master`, independent of Phase 1.

## Supported hackney versions

**1.x and >= 4.0 only. 2.x and 3.x are explicitly refused.**

The three generations have three different shapes:

| hackney | Handle | Body retrieval | `hackney_request` |
|---|---|---|---|
| 1.x | `reference()` | `body/1` after `request/5` | present |
| 2.x | `pid()` | `body/1` after `request/5` | absent |
| 3.x, 4.x | `pid()` | inline in `request/5` | absent |

Supporting 2.x/3.x would need a third implementation for no benefit: nothing in
the ecosystem depends on them (httpoison 2.x pins `~> 1.21`, httpoison 3.0 pins
`~> 4.0`) and both were superseded within weeks of release. The dependency
constraint excludes them at resolution time; the runtime check is
belt-and-braces that raises a clear error rather than silently choosing a wrong
path.

## `mix.exs`

```elixir
lockfile: lockfile(),
elixir: "~> 1.15",

{:hackney, hackney_req(), optional: true},
{:httpoison, httpoison_req(), optional: true},

defp hackney_line, do: System.get_env("HACKNEY_LINE")

defp lockfile, do: if(hackney_line() == "1", do: "mix.lock.hackney1", else: "mix.lock")

defp hackney_req do
  case hackney_line() do
    "1" -> "~> 1.21"
    "4" -> "~> 4.0"
    _   -> "~> 1.21 or ~> 4.0"
  end
end

defp httpoison_req do
  case hackney_line() do
    "1" -> "~> 2.0"
    "4" -> "~> 3.0"
    _   -> "~> 2.0 or ~> 3.0"
  end
end
```

When `HACKNEY_LINE` is unset — which is the case at publish time — the wide
union is advertised on Hex. The env var only narrows CI so each leg gets a
single reproducible resolution, backed by its own checked-in lockfile.

Mix's `:lockfile` project key supplies the second lockfile. `mix.lock.hackney1`
is checked in beside `mix.lock`.

## Module layout

```
lib/exvcr/adapter/hackney.ex                # thin; delegates to Compat.impl()
lib/exvcr/adapter/hackney/compat.ex         # behaviour, detection, memoization
lib/exvcr/adapter/hackney/compat/legacy.ex  # hackney 1.x
lib/exvcr/adapter/hackney/compat/modern.ex  # hackney 4.x
lib/exvcr/adapter/hackney/converter.ex      # delegates one function
lib/exvcr/adapter/hackney/store.ex          # retained; Legacy only
```

## The behaviour

Four callbacks, one per divergence:

```elixir
@callback setup() :: :ok
@callback extra_target_methods(recorder :: pid | nil) :: list
@callback hook_response_from_cache(request :: list, ExVCR.Response.t()) :: ExVCR.Response.t()
@callback response_body(term) :: binary
```

| Callback | `Legacy` | `Modern` |
|---|---|---|
| `setup/0` | `Store.start()` | `:ok` |
| `extra_target_methods/1` | the `{:body, ...}` mock pair | `[]` |
| `hook_response_from_cache/2` | `make_ref()` + `Store.set/2`, unless `with_body` | returns `response` unchanged |
| `response_body/1` | `inspect(ref)` when `is_reference` | the binary as-is |

`extra_target_methods/1` is a genuine third divergence. `Modern` must **not**
mock `:hackney.body/1`: `handle_body_request/2`'s `:meck.passthrough` would
hand a binary body to a function that guards `is_pid`.

`ExVCR.Adapter.Hackney.__using__/1` calls `Compat.setup()` rather than
`Store.start()` directly, which keeps the macro free of dispatch logic.

## Detection

Memoized once in `:persistent_term`, with a configuration escape hatch:

```elixir
defp detect do
  case Application.get_env(:exvcr, :hackney_api) do
    :legacy -> Legacy
    :modern -> Modern
    nil ->
      _ = Application.load(:hackney)
      case Application.spec(:hackney, :vsn) do
        nil -> Modern
        vsn ->
          case vsn |> List.to_string() |> Version.parse!() do
            %{major: 1} -> Legacy
            %{major: m} when m >= 4 -> Modern
            %{major: m} -> raise ExVCR.UnsupportedHackneyError, major: m
          end
      end
  end
end
```

`Application.load/1` is required: `Application.spec/2` returns `nil` for an
unloaded application, and detection can fire before hackney has started.

`ExVCR.UnsupportedHackneyError` is a new exception in
`lib/exvcr/exceptions.ex`, with a message naming the supported ranges.

## `converter.ex`

`parse_request_body({:form, body})` uses `:hackney_url.qs/1` **unconditionally**
— it behaves identically on 1.23.0 and 4.7.2, so no branch is needed.

`response_to_string/1`'s fourth element delegates to
`Compat.impl().response_body/1`.

## Tests

**`test/adapter_hackney_compat_test.exs` (new).** Calls `Legacy` and `Modern`
directly with stub `%ExVCR.Response{}` structs. Asserts that `Legacy` returns a
`reference()` and populates `Store`, and that `Modern` returns the binary
untouched. Both implementations are therefore exercised on every CI leg,
regardless of which hackney is installed. This is the reason for choosing the
behaviour approach over inline branching.

**Integration tests.** `test/adapter_hackney_test.exs` gains one
`defp body_of/1` helper accepting either response shape, used at all six call
sites. The file stays intact and the difference is documented in one place.

**`test/recorder_hackney_test.exs:157-162`.** The `:hackney_connection.ssl_opts/2`
call is removed rather than branched. That test's subject is whether SSL options
survive the converter's `sanitize_options/1`; reaching into a hackney internal
to construct them is incidental. Building the options literally removes the
divergence outright.

**`test/adapter_hackney_test.exs:95`.** Tagged `@tag :legacy_only` and excluded
on the modern leg.

**Cassette regression (new).** A cassette recorded under hackney 1.x is checked
in, with a test asserting it replays identically on both legs. This makes the
"existing cassettes keep working" guarantee executable rather than asserted.

## CI

```yaml
matrix:
  include:
    - {otp: "25", elixir: "1.15", hackney: "1", global-mock: true}
    - {otp: "25", elixir: "1.15", hackney: "1", global-mock: false}
    - {otp: "27", elixir: "1.17", hackney: "4", global-mock: true}
    - {otp: "27", elixir: "1.17", hackney: "4", global-mock: false}
    - {otp: "28", elixir: "1.19", hackney: "4", global-mock: false, lint: true}
env:
  HACKNEY_LINE: ${{ matrix.hackney }}
```

The `actions/cache` key must include `${{ matrix.hackney }}`, or the two legs
will poison each other's `deps/` and `_build/`.

## Docs

CHANGELOG entry marked non-breaking: exvcr supports hackney 1.x and 4.x. README
gains a supported-combinations table. Version bumped to `0.18.0`.

## Risks

1. **Detection timing.** Mitigated by `Application.load/1` and the
   `:exvcr, :hackney_api` configuration override.
2. **2.x/3.x raise rather than degrade.** Deliberate, and stated explicitly in
   the PR rather than left to be discovered.
3. **CI cost.** The matrix grows from six legs to roughly five to eight, and
   dependency caching becomes more fiddly.
4. **Maintainer preference.** parroty may prefer Phase 1's smaller surface.
   Having both branches offers the choice rather than arguing for one.

## Success criteria

Both branches:

- `mix test` passes with `GLOBAL_MOCK` set to both `true` and `false`
- `mix format --check-formatted` and the existing lint step pass
- Every cassette under `test/cassettes/` replays without being re-recorded
- No `Code.ensure_loaded?`/`function_exported?` probes remain in the production
  request path beyond the single memoized detection call (Phase 2 only)

Phase 2 additionally:

- Both CI legs green
- `ExVCR.Adapter.Hackney.Compat.Legacy` and `.Modern` are each covered by unit
  tests that run on both legs
- No change is required to any consumer's `use ExVCR.Mock, adapter: ...` line
