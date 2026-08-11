# Phase 2 — hackney 1.x/4.x Dual Support Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ship one exvcr release that works against both hackney 1.x (with httpoison 2.x) and hackney 4.x (with httpoison 3.x), with no change required to any consumer's code and no change to the on-disk cassette format.

**Architecture:** The three points where the two hackney generations diverge are lifted into a four-callback behaviour, `ExVCR.Adapter.Hackney.Compat`, with two implementations — `Legacy` (hackney 1.x) and `Modern` (hackney ≥ 4.0). The concrete module is chosen once by inspecting the installed hackney's major version and memoised in `:persistent_term`. Both implementations are directly unit-testable in a single run regardless of which hackney is installed; CI additionally runs the full integration suite against each generation using two checked-in lockfiles selected by a `HACKNEY_LINE` environment variable.

**Tech Stack:** Elixir, ExUnit, `meck` (via `ExVCR.Mock`), hackney 1.23.x and 4.7.x, httpoison 2.2.x and 3.0.x.

**Spec:** `docs/superpowers/specs/2026-08-11-hackney-4-upgrade-design.md`

**Independent of Phase 1.** This branch is cut from `master`, shares no commits
with `hackney-4-upgrade`, and is an alternative to it — only one of the two will
be merged.

---

## Background an engineer needs before starting

Read the "Background" section of the Phase 1 plan first
(`docs/superpowers/plans/2026-08-11-hackney-4-upgrade-phase1.md`). It explains
what the client-reference emulation layer is and why hackney 4 makes it
obsolete. Phase 2 keeps that layer alive for hackney 1.x while bypassing it for
hackney 4.

### Which hackney versions are supported, and why

**1.x and ≥ 4.0 only. 2.x and 3.x are refused with a raised exception.**

| hackney | Handle | Body retrieval | `hackney_request` module |
|---|---|---|---|
| 1.x | `reference()` | `body/1` after `request/5` | present |
| 2.x | `pid()` | `body/1` after `request/5` | absent |
| 3.x, 4.x | `pid()` | inline in `request/5` | absent |

2.x is a third shape matching neither implementation. Supporting it would need
a third module for no benefit: httpoison 2.x pins `hackney ~> 1.21` and
httpoison 3.0 pins `~> 4.0`, so nothing in the ecosystem resolves 2.x or 3.x,
and both were superseded within weeks of release. The dependency constraint
excludes them at resolution time; the runtime check exists so that a manual
override fails loudly rather than silently taking a wrong path.

### The three divergences

1. **`hook_response_from_cache/2`** — Legacy synthesises a `make_ref()` and
   stashes the body in ETS; Modern returns the response untouched.
2. **`target_methods/0,1`** — Legacy must mock `:hackney.body/1,2`; Modern must
   **not**, because `handle_body_request/2`'s `:meck.passthrough` would hand a
   binary to a function hackney 4 guards on `is_pid/1`.
3. **`response_to_string/1`'s fourth element** — Legacy may receive a
   `reference()`; Modern always receives a binary.

Note what is **not** divergent: `:hackney_url.qs/1` is exported by both 1.23.0
and 4.7.2 with identical output, so form-body encoding needs no branch at all.

## File structure

| File | Change | Responsibility after the change |
|---|---|---|
| `mix.exs` | Modify | Version-dependent dep constraints and lockfile selection driven by `HACKNEY_LINE` |
| `mix.lock` | Modify | hackney 4 resolution |
| `mix.lock.hackney1` | **Create** | hackney 1 resolution |
| `lib/exvcr/adapter/hackney.ex` | Modify | Mock target declaration and key generation; delegates the three divergences |
| `lib/exvcr/adapter/hackney/compat.ex` | **Create** | Behaviour definition, version detection, memoised dispatch |
| `lib/exvcr/adapter/hackney/compat/legacy.ex` | **Create** | hackney 1.x: ref synthesis, `body/1,2` mocks, store lifecycle |
| `lib/exvcr/adapter/hackney/compat/modern.ex` | **Create** | hackney ≥ 4.0: pass-through, no extra mocks |
| `lib/exvcr/adapter/hackney/converter.ex` | Modify | Delegates the fourth-element translation |
| `lib/exvcr/adapter/hackney/store.ex` | Unchanged | ETS store; used only by `Legacy` |
| `lib/exvcr/exceptions.ex` | Modify | Adds `ExVCR.UnsupportedHackneyError` |
| `test/adapter_hackney_compat_test.exs` | **Create** | Unit tests for both implementations; runs on every CI leg |
| `test/adapter_hackney_test.exs` | Modify | Integration tests, shape-agnostic via a helper |
| `test/recorder_hackney_test.exs` | Modify | Stops calling a hackney internal that exists in only one generation |
| `.github/workflows/tests.yml` | Modify | Two-generation matrix |
| `CHANGELOG.md`, `README.md` | Modify | Supported-combination notes |

---

### Task 1: Create the branch and make dependency constraints version-aware

**Files:**
- Modify: `mix.exs`
- Create: `mix.lock.hackney1`

- [ ] **Step 1: Branch from master**

```bash
git checkout master
git pull --ff-only
git checkout -b hackney-4-compat
```

- [ ] **Step 2: Record the baseline**

```bash
mix deps.get
mix test 2>&1 | tail -20
```

Expected: green. Note the test count. If master is already red, stop and report.

- [ ] **Step 3: Raise the Elixir requirement and add lockfile selection**

In `mix.exs`, inside `project/0`, change line 20 from:

```elixir
      elixir: "~> 1.3",
```

to:

```elixir
      elixir: "~> 1.15",
      lockfile: lockfile(),
```

- [ ] **Step 4: Make the dep constraints version-aware**

Replace `deps/0` in `mix.exs` with:

```elixir
  def deps do
    [
      {:meck, "~> 1.0"},
      {:exjsx, "~> 4.0"},
      {:ibrowse, "~> 4.4", optional: true},
      {:hackney, hackney_requirement(), optional: true},
      {:httpoison, httpoison_requirement(), optional: true},
      {:finch, "~> 0.16", optional: true},
      {:excoveralls, "~> 0.18", only: :test},
      {:http_server, github: "parroty/http_server", only: [:dev, :test]},
      {:ex_doc, ">= 0.0.0", only: :dev}
    ]
  end

  # CI pins each leg to a single hackney generation so the resolution is
  # reproducible and each has its own lockfile. Unset — which is the case at
  # publish time — the package advertises the full supported range.
  defp hackney_line, do: System.get_env("HACKNEY_LINE")

  defp lockfile do
    case hackney_line() do
      "1" -> "mix.lock.hackney1"
      _ -> "mix.lock"
    end
  end

  defp hackney_requirement do
    case hackney_line() do
      "1" -> "~> 1.21"
      "4" -> "~> 4.0"
      _ -> "~> 1.21 or ~> 4.0"
    end
  end

  defp httpoison_requirement do
    case hackney_line() do
      "1" -> "~> 2.0"
      "4" -> "~> 3.0"
      _ -> "~> 2.0 or ~> 3.0"
    end
  end
```

- [ ] **Step 5: Generate the hackney 4 lockfile**

```bash
HACKNEY_LINE=4 mix deps.unlock httpoison hackney
HACKNEY_LINE=4 mix deps.get
```

Verify:

```bash
grep -E '"(hackney|httpoison)":' mix.lock
```

Expected: hackney 4.7.x, httpoison 3.0.x.

- [ ] **Step 6: Generate the hackney 1 lockfile**

```bash
cp mix.lock mix.lock.hackney1
HACKNEY_LINE=1 mix deps.unlock httpoison hackney
HACKNEY_LINE=1 mix deps.get
```

Verify:

```bash
grep -E '"(hackney|httpoison)":' mix.lock.hackney1
```

Expected: hackney 1.23.x, httpoison 2.2.x. Confirm `mix.lock` was **not**
touched by the hackney-1 run:

```bash
grep -E '"(hackney|httpoison)":' mix.lock
```

Expected: still hackney 4.7.x, httpoison 3.0.x.

- [ ] **Step 7: Commit**

```bash
git add mix.exs mix.lock mix.lock.hackney1
git commit -m "deps: support hackney 1.x and 4.x behind HACKNEY_LINE"
```

---

### Task 2: Add the unsupported-version exception

**Files:**
- Modify: `lib/exvcr/exceptions.ex`

- [ ] **Step 1: Add the exception**

Append to `lib/exvcr/exceptions.ex`:

```elixir
defmodule ExVCR.UnsupportedHackneyError, do: defexception([:message])
```

The file currently contains one `defexception([:message])` per line; follow
that pattern exactly.

- [ ] **Step 2: Verify it compiles**

```bash
mix compile
```

Expected: no errors.

- [ ] **Step 3: Commit**

```bash
git add lib/exvcr/exceptions.ex
git commit -m "feat: add ExVCR.UnsupportedHackneyError"
```

---

### Task 3: Write the failing unit tests for both implementations (RED)

These tests are the reason for choosing a behaviour over inline branching: they
exercise **both** code paths on every CI leg, regardless of which hackney is
installed.

**Files:**
- Create: `test/adapter_hackney_compat_test.exs`

- [ ] **Step 1: Write the test file**

```elixir
defmodule ExVCR.Adapter.Hackney.CompatTest do
  use ExUnit.Case, async: true

  alias ExVCR.Adapter.Hackney.Compat
  alias ExVCR.Adapter.Hackney.Compat.Legacy
  alias ExVCR.Adapter.Hackney.Compat.Modern
  alias ExVCR.Adapter.Hackney.Store

  @response %ExVCR.Response{type: "ok", status_code: 200, headers: [], body: "hello"}
  @request [:get, "http://example.com", [], [], []]

  describe "Modern" do
    test "setup/0 is a no-op" do
      assert Modern.setup() == :ok
    end

    test "extra_target_methods/1 adds no mocks" do
      assert Modern.extra_target_methods(nil) == []
      assert Modern.extra_target_methods(self()) == []
    end

    test "hook_response_from_cache/2 leaves the body inline" do
      assert %ExVCR.Response{body: "hello"} = Modern.hook_response_from_cache(@request, @response)
    end

    test "response_body/1 passes a binary through" do
      assert Modern.response_body("hello") == "hello"
    end
  end

  describe "Legacy" do
    setup do
      Legacy.setup()
      :ok
    end

    test "setup/0 starts the store" do
      assert Legacy.setup() == :ok
    end

    test "hook_response_from_cache/2 swaps the body for a reference and stores it" do
      assert %ExVCR.Response{body: ref} = Legacy.hook_response_from_cache(@request, @response)
      assert is_reference(ref)
      assert Store.get(ref |> inspect() |> String.to_atom()) == "hello"
    end

    test "hook_response_from_cache/2 keeps the body inline when with_body is set" do
      request = [:get, "http://example.com", [], [], [:with_body]]
      assert %ExVCR.Response{body: "hello"} = Legacy.hook_response_from_cache(request, @response)
    end

    test "hook_response_from_cache/2 keeps the body inline for {:with_body, true}" do
      request = [:get, "http://example.com", [], [], [{:with_body, true}]]
      assert %ExVCR.Response{body: "hello"} = Legacy.hook_response_from_cache(request, @response)
    end

    test "hook_response_from_cache/2 passes through a request list shorter than five" do
      assert %ExVCR.Response{body: "hello"} = Legacy.hook_response_from_cache([:get, "http://example.com"], @response)
    end

    test "extra_target_methods/1 mocks body/1 and body/2" do
      assert [{:body, global_1}, {:body, global_2}] = Legacy.extra_target_methods(nil)
      assert is_function(global_1, 1)
      assert is_function(global_2, 2)

      assert [{:body, scoped_1}, {:body, scoped_2}] = Legacy.extra_target_methods(self())
      assert is_function(scoped_1, 1)
      assert is_function(scoped_2, 2)
    end

    test "response_body/1 inspects a reference" do
      ref = make_ref()
      assert Legacy.response_body(ref) == inspect(ref)
    end

    test "response_body/1 passes a binary through" do
      assert Legacy.response_body("hello") == "hello"
    end
  end

  describe "detection" do
    test "impl/0 selects the implementation matching the installed hackney" do
      version = :hackney |> Application.spec(:vsn) |> List.to_string() |> Version.parse!()
      expected = if version.major == 1, do: Legacy, else: Modern

      assert Compat.impl() == expected
    end

    test "impl/0 is memoised" do
      assert Compat.impl() == Compat.impl()
    end
  end
end
```

Note the `"passes through a request list shorter than five"` test. The current
`hook_response_from_cache/2` in `ExVCR.Adapter.Hackney` has no clause for
request lists shorter than five elements, so `:hackney.request(:get, url)`
would raise `FunctionClauseError`. The catch-all clause added in Task 4 fixes
that latent crash. This is a deliberate, small behaviour improvement carried
along with the refactor rather than an accident — call it out in the PR.

- [ ] **Step 2: Run the tests to verify they fail**

```bash
mix test test/adapter_hackney_compat_test.exs
```

Expected: FAIL — `ExVCR.Adapter.Hackney.Compat is undefined` (and the same for
`Legacy` and `Modern`). Every test in the file should error, not just some.

- [ ] **Step 3: Commit the red tests**

```bash
git add test/adapter_hackney_compat_test.exs
git commit -m "test: specify the hackney compat behaviour"
```

---

### Task 4: Implement the compat behaviour and both implementations (GREEN)

**Files:**
- Create: `lib/exvcr/adapter/hackney/compat.ex`
- Create: `lib/exvcr/adapter/hackney/compat/legacy.ex`
- Create: `lib/exvcr/adapter/hackney/compat/modern.ex`

- [ ] **Step 1: Create `lib/exvcr/adapter/hackney/compat.ex`**

```elixir
defmodule ExVCR.Adapter.Hackney.Compat do
  @moduledoc """
  Dispatches the parts of the hackney adapter that differ between hackney
  generations.

  hackney 1.x returns a client reference from `request/5` and requires a
  separate `body/1` call. hackney 4.x returns the body inline and guards
  `body/1` on `is_pid/1`. Everything that differs between the two lives behind
  this behaviour, implemented by `Legacy` and `Modern`.

  hackney 2.x and 3.x are a third shape matching neither implementation and are
  refused. Nothing in the ecosystem resolves them: httpoison 2.x pins
  `hackney ~> 1.21` and httpoison 3.0 pins `~> 4.0`.

  Detection can be overridden for testing:

      config :exvcr, hackney_api: :legacy
  """

  alias ExVCR.Adapter.Hackney.Compat.Legacy
  alias ExVCR.Adapter.Hackney.Compat.Modern

  @doc "Called from `ExVCR.Adapter.Hackney.__using__/1`."
  @callback setup() :: :ok

  @doc """
  Mock targets needed in addition to `:hackney.request/1..5`. `nil` means the
  global-mock variant, which resolves the recorder per call.
  """
  @callback extra_target_methods(recorder :: pid | nil) :: list

  @doc "Adjusts a cached response before it is handed back to the caller."
  @callback hook_response_from_cache(request :: list, ExVCR.Response.t()) :: ExVCR.Response.t()

  @doc "Normalises the fourth element of a hackney response tuple to a string."
  @callback response_body(term) :: binary

  @key {__MODULE__, :impl}

  @doc """
  Returns the implementation module for the installed hackney, memoising it on
  first use.
  """
  def impl do
    case :persistent_term.get(@key, nil) do
      nil ->
        module = detect()
        :persistent_term.put(@key, module)
        module

      module ->
        module
    end
  end

  def setup, do: impl().setup()

  def extra_target_methods(recorder), do: impl().extra_target_methods(recorder)

  def hook_response_from_cache(request, response), do: impl().hook_response_from_cache(request, response)

  def response_body(value), do: impl().response_body(value)

  defp detect do
    case Application.get_env(:exvcr, :hackney_api) do
      :legacy -> Legacy
      :modern -> Modern
      nil -> detect_from_version()
    end
  end

  defp detect_from_version do
    # Application.spec/2 returns nil for an application that has not been
    # loaded, and detection can run before hackney has started.
    _ = Application.load(:hackney)

    case Application.spec(:hackney, :vsn) do
      nil ->
        Modern

      vsn ->
        vsn |> List.to_string() |> select_by_version()
    end
  end

  defp select_by_version(vsn) do
    case Version.parse!(vsn) do
      %Version{major: 1} ->
        Legacy

      %Version{major: major} when major >= 4 ->
        Modern

      %Version{} ->
        raise ExVCR.UnsupportedHackneyError,
          message:
            "exvcr supports hackney 1.x and >= 4.0, but hackney #{vsn} is installed. " <>
              "hackney 2.x and 3.x are not supported. Set `config :exvcr, hackney_api: :legacy` " <>
              "or `:modern` to force an implementation."
    end
  end
end
```

- [ ] **Step 2: Create `lib/exvcr/adapter/hackney/compat/modern.ex`**

```elixir
defmodule ExVCR.Adapter.Hackney.Compat.Modern do
  @moduledoc """
  Compat implementation for hackney >= 4.0, where `request/5` returns the
  response body inline as a binary.
  """

  @behaviour ExVCR.Adapter.Hackney.Compat

  @impl true
  def setup, do: :ok

  @impl true
  def extra_target_methods(_recorder), do: []

  @impl true
  def hook_response_from_cache(_request, response), do: response

  @impl true
  def response_body(body) when is_binary(body), do: body
end
```

- [ ] **Step 3: Create `lib/exvcr/adapter/hackney/compat/legacy.ex`**

This moves `handle_body_request/1,2` out of `ExVCR.Adapter.Hackney` unchanged.

```elixir
defmodule ExVCR.Adapter.Hackney.Compat.Legacy do
  @moduledoc """
  Compat implementation for hackney 1.x, where `request/5` returns a client
  reference and the body is fetched with a separate `body/1` call.

  On replay there is no real connection, so a reference is synthesised and the
  cached body is held in `ExVCR.Adapter.Hackney.Store` until the mocked
  `body/1` resolves it.
  """

  @behaviour ExVCR.Adapter.Hackney.Compat

  alias ExVCR.Adapter.Hackney.Store

  @impl true
  def setup, do: Store.start()

  @impl true
  def extra_target_methods(nil) do
    [
      {:body, &handle_body_request([&1])},
      {:body, &handle_body_request([&1, &2])}
    ]
  end

  def extra_target_methods(recorder) do
    [
      {:body, &handle_body_request(recorder, [&1])},
      {:body, &handle_body_request(recorder, [&1, &2])}
    ]
  end

  @impl true
  def hook_response_from_cache([_, _, _, _, opts], %ExVCR.Response{body: body} = response) do
    if :with_body in opts || {:with_body, true} in opts do
      response
    else
      client = make_ref()
      client_key_atom = client |> inspect() |> String.to_atom()
      Store.set(client_key_atom, body)
      %{response | body: client}
    end
  end

  def hook_response_from_cache(_request, response), do: response

  @impl true
  def response_body(body) when is_binary(body), do: body

  # The client reference has already been replaced by the body through the
  # adapter, so all that is left is a printable form.
  def response_body(ref) when is_reference(ref), do: inspect(ref)

  defp handle_body_request(args) do
    ExVCR.Actor.CurrentRecorder.get()
    |> handle_body_request(args)
  end

  defp handle_body_request(nil, args) do
    :meck.passthrough(args)
  end

  defp handle_body_request(recorder, [client]) do
    handle_body_request(recorder, [client, :infinity])
  end

  defp handle_body_request(recorder, [client, max_length]) do
    client_key_atom = client |> inspect() |> String.to_atom()

    if body = Store.get(client_key_atom) do
      Store.delete(client_key_atom)
      {:ok, body}
    else
      case :meck.passthrough([client, max_length]) do
        {:ok, body} ->
          body = ExVCR.Filter.filter_sensitive_data(body)

          client_key_string = inspect(client)

          ExVCR.Recorder.update(
            recorder,
            fn %{request: _request, response: response} ->
              response.body == client_key_string
            end,
            fn %{request: request, response: response} ->
              %{request: request, response: %{response | body: body}}
            end
          )

          {:ok, body}

        {ret, body} ->
          {ret, body}
      end
    end
  end
end
```

- [ ] **Step 4: Run the unit tests**

```bash
mix test test/adapter_hackney_compat_test.exs
```

Expected: PASS, all of them. Because `mix.lock` currently resolves hackney 4,
the `detection` tests assert `Modern`; the `Legacy` tests still run and pass
because they call the module directly rather than through `impl/0`.

- [ ] **Step 5: Commit**

```bash
git add lib/exvcr/adapter/hackney/compat.ex lib/exvcr/adapter/hackney/compat/
git commit -m "feat: add hackney compat behaviour with legacy and modern impls"
```

---

### Task 5: Delegate the divergences from the adapter and converter

At this point `ExVCR.Adapter.Hackney` still holds its own copies of
`handle_body_request` and `hook_response_from_cache`. This task removes them in
favour of the compat modules.

**Files:**
- Modify: `lib/exvcr/adapter/hackney.ex`
- Modify: `lib/exvcr/adapter/hackney/converter.ex:65-80`

- [ ] **Step 1: Replace `lib/exvcr/adapter/hackney.ex` in full**

```elixir
defmodule ExVCR.Adapter.Hackney do
  @moduledoc """
  Provides adapter methods to mock :hackney methods.
  """

  use ExVCR.Adapter
  alias ExVCR.Adapter.Hackney.Compat
  alias ExVCR.Util

  defmacro __using__(_opts) do
    quote do
      ExVCR.Adapter.Hackney.Compat.setup()
    end
  end

  defdelegate convert_from_string(string), to: ExVCR.Adapter.Hackney.Converter
  defdelegate convert_to_string(request, response), to: ExVCR.Adapter.Hackney.Converter
  defdelegate parse_request_body(request_body), to: ExVCR.Adapter.Hackney.Converter

  @doc """
  Returns the name of the mock target module.
  """
  def module_name do
    :hackney
  end

  @doc """
  Returns list of the mock target methods with function name and callback.
  Implementation for global mock.
  """
  def target_methods() do
    [
      {:request, &ExVCR.Recorder.request([&1, &2, &3, &4, &5])},
      {:request, &ExVCR.Recorder.request([&1, &2, &3, &4])},
      {:request, &ExVCR.Recorder.request([&1, &2, &3])},
      {:request, &ExVCR.Recorder.request([&1, &2])},
      {:request, &ExVCR.Recorder.request([&1])}
    ] ++ Compat.extra_target_methods(nil)
  end

  @doc """
  Returns list of the mock target methods with function name and callback.
  """
  def target_methods(recorder) do
    [
      {:request, &ExVCR.Recorder.request(recorder, [&1, &2, &3, &4, &5])},
      {:request, &ExVCR.Recorder.request(recorder, [&1, &2, &3, &4])},
      {:request, &ExVCR.Recorder.request(recorder, [&1, &2, &3])},
      {:request, &ExVCR.Recorder.request(recorder, [&1, &2])},
      {:request, &ExVCR.Recorder.request(recorder, [&1])}
    ] ++ Compat.extra_target_methods(recorder)
  end

  @doc """
  Generate key for searching response.
  """
  def generate_keys_for_request(request) do
    url = Enum.fetch!(request, 1)
    method = Enum.fetch!(request, 0)
    request_body = Enum.fetch(request, 3) |> parse_request_body()
    headers = Enum.at(request, 2, []) |> Util.stringify_keys()

    [url: url, method: method, request_body: request_body, headers: headers]
  end

  @doc """
  Callback from ExVCR.Handler when response is retrieved from the HTTP server.
  """
  def hook_response_from_server(response) do
    apply_filters(response)
  end

  defp apply_filters({:ok, status_code, headers, body_or_client}) do
    filtered_headers = ExVCR.Filter.remove_blacklisted_headers(headers)
    {:ok, status_code, filtered_headers, body_or_client}
  end

  defp apply_filters({:ok, status_code, headers}) do
    filtered_headers = ExVCR.Filter.remove_blacklisted_headers(headers)
    {:ok, status_code, filtered_headers}
  end

  defp apply_filters({:error, reason}) do
    {:error, reason}
  end

  @doc """
  Callback from ExVCR.Handler when response is retrieved from the json file cache.
  """
  def hook_response_from_cache(_request, nil), do: nil
  def hook_response_from_cache(_request, %ExVCR.Response{type: "error"} = response), do: response
  def hook_response_from_cache(_request, %ExVCR.Response{body: nil} = response), do: response

  def hook_response_from_cache(request, response) do
    Compat.hook_response_from_cache(request, response)
  end

  @doc """
  Returns the response from the ExVCR.Response record.
  """
  def get_response_value_from_cache(response) do
    if response.type == "error" do
      {:error, response.body}
    else
      case response.body do
        nil -> {:ok, response.status_code, response.headers}
        _ -> {:ok, response.status_code, response.headers, response.body}
      end
    end
  end

  @doc """
  Default definitions for stub.
  """
  def default_stub_params(:headers), do: %{"Content-Type" => "text/html"}
  def default_stub_params(:status_code), do: 200
end
```

The three guard clauses of `hook_response_from_cache/2` are version-independent
and stay here; only the last clause delegates.

- [ ] **Step 2: Delegate the fourth-element translation in the converter**

In `lib/exvcr/adapter/hackney/converter.ex`, replace:

```elixir
  defp response_to_string({:ok, status_code, headers, body_or_client}) do
    body =
      case body_or_client do
        string when is_binary(string) -> string
        # Client is already replaced by body through ExVCR.Adapter.Hackney adapter.
        ref when is_reference(ref) -> inspect(ref)
      end

    %ExVCR.Response{
```

with:

```elixir
  defp response_to_string({:ok, status_code, headers, body_or_client}) do
    body = ExVCR.Adapter.Hackney.Compat.response_body(body_or_client)

    %ExVCR.Response{
```

Leave the rest of that function body unchanged.

- [ ] **Step 3: Use `:hackney_url.qs/1` for form encoding**

Still in `lib/exvcr/adapter/hackney/converter.ex`, replace:

```elixir
  def parse_request_body({:form, body}) do
    hackney_request_module().encode_form(body)
    |> elem(2)
    |> to_string()
    |> ExVCR.Filter.filter_sensitive_data()
  end

  def parse_request_body(body), do: super(body)

  defp hackney_request_module(), do: :hackney_request
```

with:

```elixir
  # hackney 1.23's hackney_request:encode_form/1 was a thin wrapper over
  # hackney_url:qs/1, and hackney 2.0 deleted the module. Both generations
  # export hackney_url:qs/1 with identical output, so no branch is needed.
  def parse_request_body({:form, body}) do
    :hackney_url.qs(body)
    |> to_string()
    |> ExVCR.Filter.filter_sensitive_data()
  end

  def parse_request_body(body), do: super(body)
```

- [ ] **Step 4: Confirm the adapter no longer holds divergent code**

```bash
grep -rn "make_ref\|handle_body_request\|hackney_request" lib/exvcr/adapter/hackney.ex lib/exvcr/adapter/hackney/converter.ex
```

Expected: no output.

- [ ] **Step 5: Run the compat unit tests and the adapter integration tests**

```bash
mix test test/adapter_hackney_compat_test.exs
mix test test/adapter_hackney_test.exs
```

Expected: the compat tests pass. `adapter_hackney_test.exs` will still have
failures — it is written against the hackney 1.x shape and the lockfile
currently resolves hackney 4. Task 6 fixes that.

- [ ] **Step 6: Commit**

```bash
git add lib/exvcr/adapter/hackney.ex lib/exvcr/adapter/hackney/converter.ex
git commit -m "refactor: delegate hackney version differences to Compat"
```

---

### Task 6: Make the integration tests shape-agnostic

**Files:**
- Modify: `test/adapter_hackney_test.exs`

- [ ] **Step 1: Add the helper**

Add this immediately above the existing `assert_response/2` private function at
the bottom of `test/adapter_hackney_test.exs`:

```elixir
  # hackney 1.x returns a client reference that must be resolved with body/1;
  # hackney 4.x returns the body inline. Accept either.
  defp body_of({:ok, _status_code, _headers, body}) when is_binary(body), do: body

  defp body_of({:ok, _status_code, _headers, client}) do
    {:ok, body} = :hackney.body(client)
    body
  end
```

- [ ] **Step 2: Rewrite "hackney request" (lines 41-49)**

Replace:

```elixir
  test "hackney request" do
    use_cassette "hackney_get" do
      {:ok, status_code, headers, client} = :hackney.request(:get, "http://www.example.com", [], [], [])
      {:ok, body} = :hackney.body(client)
      assert body =~ ~r/Example Domain/
      assert status_code == 200
      assert List.keyfind(headers, "Content-Type", 0) == {"Content-Type", "text/html"}
    end
  end
```

with:

```elixir
  test "hackney request" do
    use_cassette "hackney_get" do
      {:ok, status_code, headers, _} = response = :hackney.request(:get, "http://www.example.com", [], [], [])
      assert body_of(response) =~ ~r/Example Domain/
      assert status_code == 200
      assert List.keyfind(headers, "Content-Type", 0) == {"Content-Type", "text/html"}
    end
  end
```

- [ ] **Step 3: Rewrite "hackney request with gzipped response" (lines 59-72)**

Replace the whole test with:

```elixir
  test "hackney request with gzipped response" do
    use_cassette "hackney_get_gzipped" do
      request_headers = [{"Accept-Encoding", "gzip, deflate"}]

      {:ok, status_code, headers, _} =
        response = :hackney.request(:get, "http://www.example.com", request_headers, [], [])

      assert status_code == 200
      assert List.keyfind(headers, "Content-Type", 0) == {"Content-Type", "text/html"}

      assert List.keyfind(headers, "Content-Encoding", 0) == {"Content-Encoding", "gzip"}
      decoded_body = :zlib.gunzip(body_of(response))
      assert decoded_body =~ ~r/Example Domain/
    end
  end
```

The local `headers` variable was previously shadowed — the request headers and
the response headers shared a name. Renaming the request side to
`request_headers` is required here because `body_of/1` needs the intact
response tuple.

- [ ] **Step 4: Rewrite "hackney request with path_encode_fun option" (lines 74-86)**

Replace the whole test with:

```elixir
  test "hackney request with path_encode_fun option" do
    use_cassette "hackney_path_encode_fun" do
      encode_fun = fn x -> :hackney_url.pathencode(x) end

      {:ok, status_code, headers, _} =
        response = :hackney.request(:get, "http://www.example.com", [], [], path_encode_fun: encode_fun)

      assert body_of(response) =~ ~r/Example Domain/
      assert status_code == 200
      assert List.keyfind(headers, "Content-Type", 0) == {"Content-Type", "text/html"}
    end
  end
```

- [ ] **Step 5: Rewrite "stub request works for hackney" (lines 209-217)**

Replace the whole test with:

```elixir
  test "stub request works for hackney" do
    use_cassette :stub, url: "http://www.example.com", body: "Stub Response" do
      {:ok, status_code, headers, _} = response = :hackney.request(:get, "http://www.example.com", [], [], [])
      assert body_of(response) =~ ~r/Stub Response/
      assert status_code == 200
      assert List.keyfind(headers, "Content-Type", 0) == {"Content-Type", "text/html"}
    end
  end
```

- [ ] **Step 6: Tag the invalid-reference test as legacy-only**

The test at lines 95-102 depends on client references existing. Add a tag above it:

```elixir
  @tag :legacy_only
  test "hackney body request with invalid reference" do
```

Leave the test body unchanged.

- [ ] **Step 7: Exclude that tag when running against hackney 4**

Replace `test/test_helper.exs` with:

```elixir
_ = Application.load(:hackney)

exclude =
  case :hackney |> Application.spec(:vsn) |> to_string() do
    "1." <> _ -> []
    _ -> [:legacy_only]
  end

ExUnit.start(exclude: exclude)
Application.ensure_all_started(:http_server)
Application.ensure_all_started(:telemetry)
Finch.start_link(name: ExVCRFinch)
```

`Application.load/1` is needed for the same reason as in `Compat` —
`Application.spec/2` returns `nil` for an unloaded application. It returns
`{:error, {:already_loaded, :hackney}}` when hackney has already started, hence
the discard.

`Application.spec/2` returns a charlist, so `to_string/1` gives `"1.23.0"` or
`"4.7.2"`. If hackney is genuinely absent, `to_string(nil)` is `""`, which
falls to the modern branch — the correct default, matching
`Compat.detect_from_version/0`.

- [ ] **Step 8: Run the adapter integration tests**

```bash
mix test test/adapter_hackney_test.exs
```

Expected: PASS, with one test excluded (`legacy_only`). ExUnit prints
"1 excluded" in its summary.

- [ ] **Step 9: Commit**

```bash
git add test/adapter_hackney_test.exs test/test_helper.exs
git commit -m "test: make hackney integration tests shape-agnostic"
```

---

### Task 7: Remove the hackney-internal call from the recorder test

`test/recorder_hackney_test.exs:157-164` builds SSL options with
`:hackney_connection.ssl_opts/2`, which exists only in hackney 1.x (hackney 4
has `:hackney_ssl.ssl_opts/2`). The test's actual subject is whether SSL options
survive the converter's `sanitize_options/1`; reaching into a hackney internal
to construct them is incidental. Building them literally removes the divergence
without a branch.

**Files:**
- Modify: `test/recorder_hackney_test.exs:157-164`

- [ ] **Step 1: Run the test to see it fail**

```bash
mix test test/recorder_hackney_test.exs -k "hackney request with ssl options"
```

Expected: FAIL — `:hackney_connection.ssl_opts/2 is undefined` under the
hackney 4 lockfile.

- [ ] **Step 2: Build the options literally**

Replace:

```elixir
  test "hackney request with ssl options" do
    use_cassette "record_hackney_with_ssl_options" do
      host = @url |> URI.parse() |> Map.get(:host) |> to_charlist()
      options = :hackney_connection.ssl_opts(host, [])
      {:ok, status_code, _headers, _ref} = :hackney.request(:post, @url, [], [], options)
      assert status_code == 200
    end
  end
```

with:

```elixir
  # The point of this test is that ssl options survive the converter's
  # sanitize_options/1 round trip, not that hackney can build them. Constructing
  # them here keeps the test working on both hackney generations, whose internal
  # ssl modules differ (:hackney_connection vs :hackney_ssl).
  test "hackney request with ssl options" do
    use_cassette "record_hackney_with_ssl_options" do
      host = @url |> URI.parse() |> Map.get(:host) |> to_charlist()

      options = [
        ssl_options: [
          server_name_indication: host,
          depth: 100,
          verify: :verify_none
        ]
      ]

      {:ok, status_code, _headers, _body} = :hackney.request(:post, @url, [], [], options)
      assert status_code == 200
    end
  end
```

- [ ] **Step 3: Delete the stale cassette so it re-records**

The recorded request options change shape, so the old cassette will no longer
match:

```bash
rm -f tmp/vcr_tmp/vcr_cassettes_hackney/record_hackney_with_ssl_options.json
```

This directory is a scratch dir written by the recorder tests
(`@dummy_cassette_dir` at `test/recorder_hackney_test.exs:5`); it is not
checked in.

- [ ] **Step 4: Run the whole recorder file**

```bash
mix test test/recorder_hackney_test.exs
```

Expected: PASS. This file records against a local `HttpServer`, so it exercises
the real request path for whichever hackney is installed.

- [ ] **Step 5: Commit**

```bash
git add test/recorder_hackney_test.exs
git commit -m "test: build ssl options without hackney internals"
```

---

### Task 8: Add the cassette compatibility regression test

The spec's promise that cassettes recorded before the upgrade still replay is
currently an assertion. This makes it executable.

**Files:**
- Create: `test/hackney_cassette_compat_test.exs`

- [ ] **Step 1: Confirm the fixture predates the upgrade**

```bash
git log --oneline -1 -- fixture/vcr_cassettes/hackney_get.json
grep -c "Reference" fixture/vcr_cassettes/hackney_get.json
```

Expected: a commit well before today, and a grep count of `0`. This cassette
was recorded under hackney 1.x and contains a real body, not a reference.

- [ ] **Step 2: Write the test**

```elixir
defmodule ExVCR.HackneyCassetteCompatTest do
  @moduledoc """
  `fixture/vcr_cassettes/hackney_get.json` was recorded under hackney 1.x. It
  must replay byte-identically under both hackney generations — the synthesised
  client reference was always a runtime artifact and never reached disk.
  """

  use ExUnit.Case, async: true
  use ExVCR.Mock, adapter: ExVCR.Adapter.Hackney

  test "a cassette recorded under hackney 1.x replays unchanged" do
    use_cassette "hackney_get" do
      {:ok, status_code, headers, _} = response = :hackney.request(:get, "http://www.example.com", [], [], [])

      assert status_code == 200
      assert List.keyfind(headers, "Content-Type", 0) == {"Content-Type", "text/html"}
      assert body_of(response) =~ ~r/Example Domain/
    end
  end

  test "the cassette file is not rewritten by replaying it" do
    before = File.read!("fixture/vcr_cassettes/hackney_get.json")

    use_cassette "hackney_get" do
      :hackney.request(:get, "http://www.example.com", [], [], [])
    end

    assert File.read!("fixture/vcr_cassettes/hackney_get.json") == before
  end

  defp body_of({:ok, _status_code, _headers, body}) when is_binary(body), do: body

  defp body_of({:ok, _status_code, _headers, client}) do
    {:ok, body} = :hackney.body(client)
    body
  end
end
```

- [ ] **Step 3: Run it**

```bash
mix test test/hackney_cassette_compat_test.exs
```

Expected: both tests pass.

- [ ] **Step 4: Commit**

```bash
git add test/hackney_cassette_compat_test.exs
git commit -m "test: pin cassette compatibility across hackney generations"
```

---

### Task 9: Verify the hackney 1.x leg locally

Everything so far ran against hackney 4. This is the first check that the
`Legacy` path works end to end.

- [ ] **Step 1: Switch to the hackney 1 resolution**

```bash
HACKNEY_LINE=1 mix deps.get
HACKNEY_LINE=1 mix compile --force
```

Verify the right hackney is in the build:

```bash
HACKNEY_LINE=1 mix run -e 'IO.inspect(Application.spec(:hackney, :vsn))'
```

Expected: a `1.23.x` charlist.

- [ ] **Step 2: Run the full suite against hackney 1**

```bash
HACKNEY_LINE=1 mix test
```

Expected: green, with **no** exclusions — the `legacy_only` test runs on this
leg. The `detection` test in `adapter_hackney_compat_test.exs` now asserts
`Legacy`.

- [ ] **Step 3: Run it in global mock mode too**

```bash
HACKNEY_LINE=1 GLOBAL_MOCK=true mix test
```

Expected: green.

- [ ] **Step 4: Switch back to hackney 4 and re-verify**

```bash
HACKNEY_LINE=4 mix deps.get
HACKNEY_LINE=4 mix compile --force
HACKNEY_LINE=4 mix test
HACKNEY_LINE=4 GLOBAL_MOCK=true mix test
```

Expected: green, one test excluded in each run.

- [ ] **Step 5: Confirm neither lockfile drifted**

```bash
git status --porcelain mix.lock mix.lock.hackney1
```

Expected: no output.

- [ ] **Step 6: Commit any fixes**

If Steps 2-4 required changes, commit them now with a message describing the
specific failure fixed. If everything passed, there is nothing to commit —
proceed to Task 10.

---

### Task 10: Update the CI matrix

**Files:**
- Modify: `.github/workflows/tests.yml`

- [ ] **Step 1: Replace the matrix**

Replace the `matrix:` block with:

```yaml
      matrix:
        include:
          - otp: "25"
            elixir: "1.15"
            hackney: "1"
            global-mock: true
            experimental: false
          - otp: "25"
            elixir: "1.15"
            hackney: "1"
            global-mock: false
            experimental: false
          - otp: "27"
            elixir: "1.17"
            hackney: "4"
            global-mock: true
            experimental: false
          - otp: "27"
            elixir: "1.17"
            hackney: "4"
            global-mock: false
            experimental: false
          - otp: "28"
            elixir: "1.19"
            hackney: "4"
            global-mock: false
            experimental: false
            lint: true
```

- [ ] **Step 2: Export `HACKNEY_LINE` to the job**

In the `env:` block of the job, add the variable alongside the existing entries:

```yaml
    env:
      MIX_ENV: test
      GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
      GLOBAL_MOCK: ${{ matrix.global-mock }}
      HACKNEY_LINE: ${{ matrix.hackney }}
```

- [ ] **Step 3: Add the hackney line to the cache key**

This is required. Without it the two legs share a `deps/` and `_build/` cache
and will poison each other. Replace the `actions/cache` step's `key` and
`restore-keys`:

```yaml
          key: ${{ runner.os }}-${{ matrix.otp }}-${{ matrix.elixir }}-hackney${{ matrix.hackney }}-mix-${{ hashFiles('**/mix.lock', '**/mix.lock.hackney1') }}
          restore-keys: |
            ${{ runner.os }}-${{ matrix.otp }}-${{ matrix.elixir }}-hackney${{ matrix.hackney }}-mix-
```

- [ ] **Step 4: Validate the YAML parses**

```bash
python3 -c "import yaml,sys; yaml.safe_load(open('.github/workflows/tests.yml')); print('ok')"
```

Expected: `ok`.

- [ ] **Step 5: Confirm every leg sets a hackney line**

```bash
python3 - <<'PY'
import yaml
wf = yaml.safe_load(open('.github/workflows/tests.yml'))
legs = wf['jobs']['tests']['strategy']['matrix']['include']
missing = [l for l in legs if 'hackney' not in l]
assert not missing, f"legs without a hackney line: {missing}"
print(f"{len(legs)} legs, all pinned")
PY
```

Expected: `5 legs, all pinned`.

- [ ] **Step 6: Commit**

```bash
git add .github/workflows/tests.yml
git commit -m "ci: test against both hackney 1.x and 4.x"
```

---

### Task 11: Documentation and version bump

**Files:**
- Modify: `mix.exs:5` (`@version`)
- Modify: `CHANGELOG.md`
- Modify: `README.md`

- [ ] **Step 1: Bump the version**

In `mix.exs`, change `@version "0.17.1"` to `@version "0.18.0"`.

- [ ] **Step 2: Add the CHANGELOG entry**

Insert at the top of `CHANGELOG.md`, immediately below the title line:

```markdown
## 0.18.0

* Support `hackney ~> 4.0` alongside `hackney ~> 1.21`, and `httpoison ~> 3.0`
  alongside `~> 2.0`. hackney below 4.0.1 carries ten reported CVEs; this
  release lets you move to a patched hackney without leaving exvcr behind.
* No code changes are required. The correct behaviour is selected at runtime
  from the installed hackney's version, and existing cassettes replay unchanged
  on both.
* The minimum Elixir version is now 1.15. hackney 4 additionally requires
  OTP 27+, but only for projects that actually resolve it — users of the finch,
  ibrowse or httpc adapters are unaffected, since hackney is an optional
  dependency.
* hackney 2.x and 3.x are **not** supported. They are a third API shape and
  nothing in the ecosystem resolves them (httpoison 2.x pins `hackney ~> 1.21`,
  httpoison 3.0 pins `~> 4.0`). Installing one raises
  `ExVCR.UnsupportedHackneyError`.
* Detection can be overridden with `config :exvcr, hackney_api: :legacy | :modern`.

### Supported combinations

| exvcr adapter | hackney | httpoison |
|---|---|---|
| `ExVCR.Adapter.Hackney` | `~> 1.21` | `~> 2.0` |
| `ExVCR.Adapter.Hackney` | `~> 4.0` | `~> 3.0` |
```

- [ ] **Step 3: Document the client requirements in the README**

The README's `Install` section (`README.md:37-44`) shows only the `:exvcr`
dependency — there are no hackney or httpoison version constraints to edit.
Add a new subsection immediately after the closing ` ``` ` of that deps block
at line 44, before the `preferred_cli_env` paragraph:

```markdown
#### HTTP client requirements

Each adapter needs its HTTP client available in your `deps`. The hackney
adapter works with either of two combinations, and picks the right behaviour
automatically at runtime:

| hackney | httpoison | Notes |
|---|---|---|
| `~> 1.21` | `~> 2.0` | Works on OTP 25+ |
| `~> 4.0` | `~> 3.0` | Requires OTP 27+; fixes the hackney CVEs |

```elixir
{:hackney, "~> 4.0", only: :test},
{:httpoison, "~> 3.0", only: :test},
```

hackney 2.x and 3.x are not supported. The ibrowse, httpc and Finch adapters
are unaffected by hackney's OTP requirement, since hackney is an optional
dependency and is never resolved unless you ask for it.
```

Note the nested fenced block: the inner Elixir block needs its own fences
inside the markdown you are inserting.

- [ ] **Step 4: Commit**

```bash
git add mix.exs CHANGELOG.md README.md
git commit -m "docs: changelog and version bump for 0.18.0"
```

---

### Task 12: Full verification

- [ ] **Step 1: Clean verification of the hackney 4 leg**

```bash
mix deps.clean --all
HACKNEY_LINE=4 mix deps.get
HACKNEY_LINE=4 mix compile --force --warnings-as-errors
HACKNEY_LINE=4 mix test
HACKNEY_LINE=4 GLOBAL_MOCK=true mix test
```

Expected: compiles with no warnings; both runs green with one excluded test.

- [ ] **Step 2: Clean verification of the hackney 1 leg**

```bash
mix deps.clean --all
HACKNEY_LINE=1 mix deps.get
HACKNEY_LINE=1 mix compile --force --warnings-as-errors
HACKNEY_LINE=1 mix test
HACKNEY_LINE=1 GLOBAL_MOCK=true mix test
```

Expected: compiles with no warnings; both runs green with **no** exclusions.
The test count should be exactly one higher than the hackney 4 leg.

- [ ] **Step 3: Verify the unqualified resolution still works**

```bash
mix deps.clean --all
mix deps.get
mix test
```

Expected: green. With `HACKNEY_LINE` unset, `mix.exs` advertises
`"~> 1.21 or ~> 4.0"` and Hex resolves the newest satisfying version. This is
what a consumer installing from Hex will get.

- [ ] **Step 4: Confirm no cassette was rewritten**

```bash
git status --porcelain fixture/vcr_cassettes/
```

Expected: no output. Any modification means a test recorded fresh data instead
of replaying — investigate, because it indicates the request key generation
changed between generations.

- [ ] **Step 5: Confirm both lockfiles are intact and distinct**

```bash
git status --porcelain mix.lock mix.lock.hackney1
grep -E '"hackney":' mix.lock mix.lock.hackney1
```

Expected: no status output; `mix.lock` shows 4.7.x and `mix.lock.hackney1`
shows 1.23.x.

- [ ] **Step 6: Check formatting**

```bash
mix format --check-formatted
```

Expected: no output. If it fails, run `mix format` and amend.

- [ ] **Step 7: Confirm both implementations are genuinely covered**

```bash
mix test test/adapter_hackney_compat_test.exs --trace 2>&1 | grep -c "Legacy\|Modern"
```

Expected: a non-zero count covering both describe blocks. The point of this
check is that the `Legacy` tests run even on the hackney 4 leg — if they were
silently skipped, the dual-support guarantee is unverified.

- [ ] **Step 8: Push and open the PR**

```bash
git push -u origin hackney-4-compat
```

Open a PR against `master`. In the description:

- Link the spec at `docs/superpowers/specs/2026-08-11-hackney-4-upgrade-design.md`,
  noting it lives on the `docs/hackney-4-upgrade-spec` branch and is deliberately
  not merged here.
- State that this is an alternative to the `hackney-4-upgrade` branch, not a
  follow-up, and that only one should be merged.
- Call out the two decisions that need explicit maintainer agreement: refusing
  hackney 2.x/3.x with a raised exception, and the added catch-all clause in
  `hook_response_from_cache/2` that fixes a latent `FunctionClauseError` for
  request lists shorter than five elements.
