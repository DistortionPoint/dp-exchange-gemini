# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Status: EXPERIMENTAL

Stated here rather than only per-release, because a reader arriving at a specific version
needs it as much as one reading the top.

This package has not run in production. While it is `0.x` the API may change without a
major version. Coverage is uneven by design: fakes and live public endpoints are well
covered, order placement and authenticated flows are not.

**Whenever an endpoint moves to `:proven`, the entry that does it states the evidence** —
what was run against the live venue, and when. "Marked proven" with no evidence is not an
acceptable changelog line.

## [Unreleased]

## [0.2.159] - 2026-12-04

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.2.158] - 2026-11-11

### Changed

- Requires `dp_exchange_core` 0.3.123 or later, the release that adds the required
  `start_options/0` and `call_options/1` callbacks and conformance group 55.

### Added

- **`start_options/0` and `call_options/1` declare which options the venue accepts**
  (DistortionPoint/dp-exchange-core#43), on `DpExchange.Gemini` and `DpExchange.Gemini.Fake`.
  `start_options/0` is the list `start_link/1` and `child_spec/1` refuse against
  (`OptionKeys.start_keys/0`, the very list `check_start/1` uses). `call_options/1` answers
  `{:ok, keys}` for a facade function (exactly `OptionKeys.allowed/1`, the list its own check
  refuses against; `{:ok, []}` for a function taking no options; the start options for
  `child_spec` and `start_link`), `{:error, :not_supported}` for an endpoint the declaration
  marks `:unsupported`, and `{:error, {:unknown_function, name}}` for anything else, including
  a non-atom. A consumer takes its options with `Keyword.take(opts, keys)` instead of being
  refused with `{:unknown_option, key}`. Proof: `declared_options_test.exs`. Requires a
  `dp_exchange_core` that defines both callbacks.

## [0.2.157] - 2026-10-21

### Fixed (tick AR)

- **`Fake`'s candle bar no longer ages out of the venue's window.** It was pinned to 2026-08-28,
  so a ranged ask that started at it was refused `{:range_unavailable, ...}` once the fixed window
  (1h reaches back about 61 days) moved past that date. The bar opens two widths before the clock
  on a width boundary (`bar_open/1`, the Fake's one clock read; its prices stay fixed). Tests that
  pinned the date derive the bar instead (`fake_test.exs`); a new test asks for the bar's own
  range at every served width. No other fixed Fake date meets a window or age check.

- **An order whose flags or amounts contradict each other has `status: nil`, not a guess.**
  `Private.status_of/1` mapped `is_live` + `is_cancelled` both true to `:cancelled`/`:filled`, a
  "live" order with its whole amount executed to `:partially_filled`, a not-live, not-cancelled
  order with part executed to `:partially_filled` (a claim that it is still working), and a fully
  executed one with `remaining_amount` above zero to `:filled`. Each is `nil` now (the contract's
  "the venue did not say"). Cancelled-with-a-fill stays `:cancelled` with `filled_quantity` and
  `average_price` kept; neither-flag-and-unfilled is never `:filled`. Proof:
  `test/dp_exchange/gemini/tick_ar_status_test.exs`.
- **An order never carries a status its amounts contradict (Core `Order.new` refuses them).**
  `status_of/1` states no status (`nil`) when `executed_amount` is above `original_amount` or
  below zero, or `original_amount` is not above zero (so never `:filled`/`:partially_filled` with
  nothing filled, or a working status with the whole quantity filled). `get_order/3` and
  `get_orders/2` refuse a negative quantity or filled quantity with
  `{:error, :unexpected_response_shape}`; a placement reply reads it as `nil`. The Fake's placed,
  cancelled and history orders were checked and are self-consistent. Proof:
  `tick_ar_status_test.exs`.
- **`list_approved_addresses/2` read any status but `active` and `rejected` as `:pending`.** It
  now reads the documented `pending-time` and `pending-mua` as `:pending`, an absent status stays
  `:pending`, and a stated status it has no word for refuses the page with
  `{:error, :unexpected_response_shape}`. Proof: `tick_ar_private_docs_test.exs`.
- **`Private` docs name the refusals the code returns** (`{:missing_option, :network}`,
  `{:missing_option, :address}`, `{:unsupported_scope, s}`, `:from_and_to_together`,
  `{:invalid_side, s}`, `:missing_clearing_terms`, the margin-preview errors), say zero-quantity
  positions are dropped, list the full staking `transactionType` mapping, and cite current
  `rest.yaml` lines.
- **`Socket.subscribe/3` and `unsubscribe/3` refuse what they used to ignore.** An unknown channel
  is `{:error, {:unknown_channel, channel}}` and a blank or non-text symbol
  `{:error, {:invalid_symbol, symbol}}`; both used to send nothing and answer `:ok`, and a batch
  holding a bad symbol subscribed the rest. Proof: `tick_ar_socket_docs_test.exs`.
- **Docs (socket/auth/decoder).** `Socket` states a `Quote` is sent only when `c` is new or
  changed; `subscribe/3` and `start_link/1` document `:unknown_channel`, `:invalid_symbol`,
  `:partial_depth_symbol_conflict` and `:tls_trust_store_unavailable`; `WsDecode.to_trade/2`
  documents `side` and its full error set; `Auth.headers/5` documents its missing-credentials
  answer; `Auth.seed_nonce/1`'s `@spec` is `term()`.
- **`Fake` order reads state `updated_at: nil`**, as the real decoder does (they claimed the fixed
  clock). **`Fake.get_orders(history: true)`** with no `:limit` that fills the 500-row page is
  `{:error, :history_truncated}`, as the real call. **`Fake.start_link/1`** refuses a bad
  `:channels` or `:max_queue_len` as `{:error, {:invalid_option, key, value}}` instead of `:ignore`
  (the real feed raises from `init/1`). Proof: `tick_ar_fake_docs_test.exs`.
- **Docs (feed/fake).** `Feed.update_symbols/3` and the feed moduledoc say a failed update leaves
  the removed symbols removed when only the subscribe half failed; `check_start_options/1` says
  `environment: nil` is refused; the `Fake` moduledoc lists the functions not wired to failure
  injection.
- **`child_spec/1` raised `ArgumentError` for an unknown `:environment`** inside the consumer's
  supervisor, before `start_link/1` could refuse it as `{:error, {:invalid_option, :environment,
  value}}`. It returns a spec (default id `DpExchange.Gemini`) and `start_link/1` refuses.
- **`get_conversion/2` is listed in `venue_does_not_serve/0`**, not "not ported": the vendor
  specifications publish no quote-status endpoint (negative-claims row added). Already declared
  `:unsupported`, so no behaviour change; README counts 23 of 24 unsupported as the venue's own.
- **`capabilities/0` `measured_against`** now says `max_leverage`, `supported_order_types` and
  `supported_time_in_force` are read from documentation and not probed.
- **Docs (facade/rest).** Candle moduledoc ("a `:start` before the window is refused"; perpetuals
  serve `1m` only), `get_historical_prices/4`'s full refusal list, `wanted/1`, the
  `get_symbols/1` and `get_market_overview/1` specs (`{:refused, _}`), `OptionKeys`, vendored
  websockex change numbering (six changes), `usage-rules.md` "Two exceptions". Proof:
  `tick_ar_rest_docs_test.exs`.
- **Docs.** `usage-rules.md` gains the order status table, says `cancel_order/3`'s `{:ok, order}`
  is the order as the venue now describes it (a late cancel is `:filled`), that no private order
  events WebSocket is served, and quotes the `dp_exchange_core` floor `~> 0.3.119`.
  `cancel_order/3`'s `@doc` says the same.

### Tests (tick AR, lens W)

- Strengthened weak or unguarded assertions (always-truthy `assert`, `{:ok, _}` where the value
  is the point, 100 ms receive/refute windows, `refute_received` on messages meant to arrive
  seconds later) across the suite; no test was removed.

### Dependencies

- `dp_exchange_core` floor raised to `~> 0.3.120` (tick AR: conformance group 54 rebuilds
  every Order and Fill the Fake answers through `new/1`, and `Order.new/1` refuses a status
  that contradicts its filled quantity; groups 33, 35 and 37 no longer pass having examined
  nothing).

## [0.2.156] - 2026-10-21

### Fixed

- **A WebSocket frame's JSON numbers lost digits.** `Socket` decoded frames with `Jason.decode/1`, so
  a price or size sent as a number became a float (17 significant digits). Frames are decoded with
  `floats: :decimals` now, as REST bodies are; a bare fractional number is an `:undecodable_frame`
  notice, not an object. The last-trade table is bounded at 4_096 symbols (restarts; costs one
  repeated `Quote`, never a lost one).
- **Conversion pair, margin symbol, FX pair, clearing hours.** A blank or `-`-bearing asset, or a
  blank `:symbol`, is `{:invalid_asset | :invalid_option, ...}` instead of a derived symbol such as
  `usd`; a margin `:symbol` that is not a non-blank string is `{:invalid_option, :symbol, v}`
  (it raised `FunctionClauseError`); `E-U-R-U-S-D` is no longer the pair `EURUSD`;
  `:expires_in_hrs` must be a positive integer and `:counterparty_id` a non-blank string. The Fake
  refuses the same.
- **A symbol-details reply stating neither increment** is `:unexpected_response_shape`, not an
  all-`nil` success.
- **Start options are judged at start.** `Feed.start_link/1`, `Supervisor.start_link/1` and
  `Fake.start_link/1` refuse an unknown key (a misspelt `max_queu_len:` kept the default), a
  non-positive-integer socket timeout, an unknown `:environment` and an unparseable `:url` with
  `{:error, ...}` and start nothing.
- **A resubscribe worker outlived a killed feed.** It is linked as well as monitored.

### Dependencies

- `dp_exchange_core` floor raised to `~> 0.3.119` (tick AQ: value types refuse non-positive
  prices and negative sizes, conformance groups 52 and 53, group 26 requires coverage to
  empty after the last unsubscribe).


## [0.2.155] - 2026-10-20

### Dependencies

- **Requires `dp_exchange_core ~> 0.3.116`** (was `~> 0.3.114`). Its conformance groups
  now have teeth this package passes: group 39 counts a success only if it holds something to
  inspect, group 37 judges a bar's timeframe label, group 42 requires the sent
  `client_order_id` on `:order_unconfirmed`, and group 19 checks all 37 secret names.

### Fixed

- **A feed's delivery record was stamped with the wall clock.** `Feed` kept `:os.system_time/1`
  beside each symbol it had seen a frame for. Nothing reads the instant today, but a stored
  instant is read for age sooner or later, and the wall clock steps with NTP, so an age from it can
  be negative or hours long. It is `System.monotonic_time(:millisecond)` now, like every other
  interval here (the socket's liveness and resync windows, the notice window, the crash run).
  `coverage/1` and `coverage_by_kind/1` answers are unchanged.
- **A resubscribe blocked the feed on the wire.** The 60 s tick, a reconnect report and a crash
  redial sent their frames inside the feed's callback, up to WebSockex's 5 s window per frame (two
  frames with `:trades`, plus the retried unsubscribe), while every `bookTicker` frame the socket
  received queued in the feed's mailbox, unbounded, behind a send that was itself waiting on a
  socket too busy to answer. The sends now run in a worker the feed monitors
  (`{:resubscribe_done, token, results}` is judged by token): the feed keeps delivering and
  answering, one resubscribe is in flight at a time, a request made meanwhile runs once more when
  it settles, a worker that dies unanswered is a failed send, and a symbol unsubscribed while its
  subscribe was in flight is queued for a wire unsubscribe. The failure latch, the recovery
  notice and the pending-unsubscribe bookkeeping are what they were, applied when the answer
  arrives. The socket's 15 s ack deadline is unchanged. Tests: `tick_ap_test.exs` (the feed
  handles frames and calls while a send is unanswered, the fold, the dead worker) and
  `test/support/feed_sync.ex`, which the tests that read the outcome of a resubscribe now wait on.
- **A call held behind a dial could outlive its caller.** The held `subscribe/3`,
  `unsubscribe/2` and `update_symbols/2` were replayed one after another inside the feed, each
  waiting out up to 5 s per frame, so a caller far enough back in the queue exited at its 25 s call
  timeout and its request was applied afterwards: told "no answer" for a subscription that then
  existed. A held call is now replayed only if its worst case still fits before its own deadline;
  otherwise it is answered `{:error, :dial_deadline_exceeded}` with nothing sent or recorded.
  Test: `tick_ap_test.exs` "a waiter whose deadline has passed is refused by name".
- **A seconds epoch in a milliseconds field was read as January 1970.** `timestampms`,
  `fundingTimestampMilliSecs`, `nextFundingTimestamp`, a candle's time, a fill's, an order's and
  an approved address's `createdAt`, and an FX `asOf` accepted any positive integer, so
  `1787270400` (seconds) was `1970-01-21`: a valid `DateTime` in the wrong century. Nothing on
  this venue is dated before 2015, so a millisecond time below `1_420_070_400_000` (and a seconds
  time below `1_420_070_400`) is refused as another unit. (The socket's nanosecond `E` has had its
  window since tick AC.) Tests: `tick_ap_test.exs`.
- **`get_transactions/2` read a seconds `:since` as 1970.** It multiplies the caller's
  milliseconds into the venue's `timestamp_nanos`, the one place this package assumes a unit,
  and a seconds epoch became a 1970 window answered with the whole history. A `:since` below 2015
  in milliseconds is `{:error, {:invalid_option, :since, value}}`, on the real call and the Fake;
  `:since_nanos` on `list_clearing_trades/2` is refused the same way below 2015 in nanoseconds.
  Other window bounds go to the venue as given (its `TimestampType` takes seconds or
  milliseconds). `tick_am_test.exs` used `since_nanos: 1` to reach the conflict check and now uses
  a real value.
- **A staking `dateTime` was dated by "10^12 and up is milliseconds".** The schema allows both units
  (`rest.yaml:7900-7920`) and the payload names neither, so the unit is still read from the value,
  but only inside the window 2015 to 2099 in either unit; `10^11` (1973 as milliseconds, the year
  5138 as seconds) used to be dated and is refused now. The schema lines are cited in the code.

### Documentation

- **The socket's liveness claims now say what the venue's reference says.** The moduledoc said
  the venue "documents no heartbeat of its own". Its AsyncAPI does list request methods `ping`,
  `time` and `conninfo`, with the request envelope only: the reply to `ping` is not enumerated and
  none has been measured, which is why the socket keeps using the WebSocket protocol's own ping
  and pong. The venue pushes no heartbeat frame and no `socket_sequence`; the only sequence on the
  wire is a depth diff's `U`/`u`. Also stated, in the moduledoc and `usage-rules.md`: silence is
  judged on the 30 s ping tick, so a silent connection is closed between 90 s and just under
  120 s after it was last heard, not at 90 s to the second.
  `tick_ap_test.exs` fails if the reference ever models a pong, heartbeat or sequence.

### Tests

- **A candle-window test no longer sleeps out the end of the UTC day.** "the window's edge is the
  real one" read the clock itself and the fake read it again, so it waited up to eleven real
  seconds when started within ten seconds of midnight. It now repeats the two answers if the day
  turned over while they were taken, and sleeps never.
- **The socket's 90 s silence limit is pinned at its edge.** The liveness tests only tried 0 s and
  100 s. `socket_test.exs` now checks that 89 s of silence pings and 90 s closes, driven through
  the state's `last_heard_at`, with no sleeps.

## [0.2.154] - 2026-10-20

### Dependencies

- **Requires `dp_exchange_core ~> 0.3.114`** (was `~> 0.3.111`). The conformance suite now runs
  group 51 against this package: its supervisor, feed, ledger and socket are started with
  canary credentials (`test/support/process_probe.ex`) and `:sys.get_status/2` of each must
  not print one. 0.3.114 also refuses an improper-list `opts` instead of raising.

### Fixed

- **A Feed restart lost every subscription, silently.** The supervisor restarts a crashed feed
  from its start options, which never hold a consumer's later `subscribe/3`: the wanted symbols,
  the data subscribers and the notice subscribers were gone, and no consumer was told. The tree
  is now `:rest_for_one` over a new `DpExchange.Gemini.Ledger` (an `Agent`), the limiter and the
  feed. The feed records its accepted intent after every change (a refused change leaves it as
  it was, so nothing is written) and a restarted one restores it in `handle_continue/2`
  (`init/1` is not held): it re-monitors the subscribers, resubscribes, and, when anything was
  wanted, sends its notice subscribers a `:coverage_change` notice with
  `details.reason: :feed_restarted` (data-only subscribers have no notice channel and receive
  data again). The tree now has three children, and a limiter crash restarts the feed after it
  (the feed restores from the ledger). The feed holds no credential, so none is kept.
- **Two trees in one environment needed all three names.** A tree started with a non-default
  atom `name:` and no `:feed` or `:limiter` now names its processes `Module.concat(name,
  "Feed")`, `"RateLimiter"` (and the feed's `"Ledger"`), so distinct `name:`s are enough. A
  facade call carrying the same `name:` addresses that tree's feed and limiter. The default
  names (no name, `nil`, the default supervisor names, a non-atom name) are unchanged, and an
  explicit `:feed`/`:limiter` wins. `:name` is now a key every call that addresses a feed or a
  limiter reads, except `live?/1`, `rename_account/3` (the new name is positional) and
  `create_account/1` (its `:name` is the subaccount's).

- **A feed that stopped left the socket it dialled connected.** The socket is linked to its
  `Feed` but does not trap exits (nor does `websockex`), and an exit signal with reason
  `:normal` is ignored by a process that does not trap, so `GenServer.stop/1` on a feed (reason
  `:normal`) left its socket connected, reconnecting for good and delivering to a subscriber
  that no longer existed. `Feed.terminate/2` now ends the socket the feed itself dialled
  (`:shutdown`); a socket handed in through `:socket` was not dialled there and is left alone.
- **A caller's `:ssl_options` printed in a supervisor's report.** They travel in the same
  options list as `:credentials`, so they sat unwrapped in the supervisor's stored
  `start_link` arguments and in the `Feed` child spec, and any child report and
  `:sys.get_status/1` of the tree printed a client `:key` or `:password` in them (the `Feed`'s
  own state was already redacted). `Credentials.wrap_opt/1` now wraps a non-empty list in a
  struct that does not print; `Feed` and `Socket` read it back (`Credentials.unwrap_ssl/1`),
  and the list the socket is started with is unchanged.
- **The vendored socket's telemetry carried the connection's `:ssl_options`.** Every
  `[:websockex, ...]` event put the whole `WebSockex.Conn` in its metadata, so a telemetry
  handler that logs metadata wrote out a key or password a caller put in `:ssl_options`. They are
  `:redacted` in the metadata now; nothing else in an event changes (vendored change 6).
- **`{:error, {:invalid_options, opts}}` echoed the credentials.** Passing the credentials where
  the options go (`get_balances(creds, creds)`, or the two arguments swapped) is an ordinary
  slip, and the whole argument came back in the error tuple, and, from the four reads that raise
  (`coverage/1`, `coverage_by_kind/1`, `wanted/1`, `live?/1`), in an `ArgumentError` message that
  callers log. A value under a credential-looking key (`:api_secret`, `:credentials`,
  `:access_token`, ...) is `:redacted` at any depth; everything else is returned as given.
  `DpExchange.Gemini.Fake` refuses with the same function.

### Changed

- **A depth frame is checked against the connection's subscriptions by membership.** A frame for
  a symbol on a `snapshot` connection was matched against `depth_streams` by walking every
  `{symbol, channel}` in it, so a connection carrying N symbols paid O(N) per frame (about 700
  tuple comparisons per frame with the whole 346-symbol catalogue on both diff channels, at the
  rate of the busiest stream). It is two `MapSet.member?/2` calls now (`:depth`, `:depth_fast`:
  the only keys `subscribe/3` records). The answer is identical.

### Documentation

- `seed_nonce/1` states that the nonce counters are the node's, not one key's (no key material
  names them), so a seed raises the sequence for every `:incremental` key signed for on the
  node; seed only when the node signs for the one key the seed is for.

## [0.2.153] - 2026-10-19

### Dependencies

- **Requires `dp_exchange_core ~> 0.3.111`** (was `~> 0.3.109`). That release refuses a GET with a body
  before sending (Req 0.7.0-0.7.2, which the Core floor admits, sent it as a retried POST) and
  refuses URL userinfo over plain http.

### Fixed

- **A fractional JSON number where an object belongs raised in the caller's process.** Bodies
  are decoded with `floats: :decimals`, so `1.5` is a `%Decimal{}`: a struct, and so also
  `is_map/1`. A reply of `[1.5]` or `1.5` where rows or an object belong passed every
  `is_map/1` / `%{} = row` check and then raised on `row["field"]` (`Access` refuses structs) or
  on enumerating it: in `get_balances/2`, `get_trade_history/2`, `get_positions/1`, the staking
  reads and `Rest.get_staking_rates/1`, and in `withdraw/5` after the money had moved. One
  guard (`is_object`: a map and not a struct) now decides "is this an object" in `Rest` and
  `Private`. A shape error (`{:error, :unexpected_response_shape}`) for a read, an
  unconfirmed write for the once-only writes, and `withdraw/5` keeps its documented
  `{:ok, %Withdrawal{}}` carrying the `clientTransferId` it sent. `Rest.get_staking_rates/1`
  also stopped building an all-`nil` `StakingRate` out of such a value.
- **A reply of the wrong JSON kind was `{:ok, garbage}` on calls typed `{:ok, map()}` or
  `{:ok, [map()]}`.** `get_roles/1`, `get_account_margin/1`, `get_margin_account/1`,
  `preview_margin_order/2` and `get_clearing_order/2` returned whatever decoded;
  `test_connection/2` reported `reachable: true` for a `null` or a string;
  `refresh_access_token/3` handed back a list or a string as the token reply. All are
  `{:error, :unexpected_response_shape}` now. `get_transfers/2`, `get_transactions/2`,
  `list_custody_fees/2`, `get_notional_balances/3`, `list_funding_payments/1`,
  `funding_payment_report/1`, `list_accounts/1`, `get_margin_rates/1` and the clearing lists
  returned a list of strings or numbers as rows; a row that is not an object refuses the reply.
- **`get_deposit_address/3`, `create_account/1` and `rename_account/3` answered a bare
  `{:error, _}` after a send** although `usage-rules.md` lists all three as sent once and
  every other once-only write answers `{:error, {:write_unconfirmed, key, reason}}`. A timeout, a
  reset, a 5xx or an unreadable `2xx` after the request left is `{:error, {:write_unconfirmed,
  nil, reason}}` now (the venue gives these calls no key): read `list_accounts/1` (or check the
  account's deposit addresses at the venue) before asking again. `create_account/1` and `rename_account/3` also refuse a `2xx` that is not
  an object that way instead of returning it in `{:ok, _}`; `revoke_access_token/1` likewise.
- **decimal 2.0.0 and 3.x read different numbers.** decimal 3 refuses to parse 35 significant
  digits; decimal 2, down to the 2.0.0 floor this package admits, parses any length. The same
  venue string was a `Decimal` under one and `nil` under the other, and a caller's integer or
  `Decimal` of thousands of digits reached `Decimal.to_string(value, :normal)`, which raises on
  decimal 3 past 6,178 digits, in the calling process. Every `bounded/1` (`Rest`, `Private`,
  `WsDecode`) now refuses a coefficient of 35 digits or more, and integers pass through it too, so
  `place_order/3` and the other money writes answer `{:error, {:invalid_quantity, value}}` and
  its kin instead. Two tests that asserted a decimal-3-only refusal (a JSON number with an
  exponent of 999999999 is an undecodable body only under decimal 3) accept either refusal.
- `DpExchange.Gemini.Fake` accepted any `:nonce_mode`; the real call refuses a value it has no
  nonce for as `{:error, {:unsupported_nonce_mode, mode}}`, after the credentials and only under
  an API key. The fake refuses it the same way, from `Auth.check_nonce_mode/1`.

### Added

- `Auth.check_nonce_mode/1`: whether a `:nonce_mode` can be drawn for, without drawing one.
  Exposed for the fake.

### Changed

- `usage-rules.md`: where a nonce comes from and what two callers of one key can rely on; the
  three refusals made before signing (`:unsupported_nonce_mode`, `:nonce_exhausted`,
  `:unencodable_payload`); the 34-digit bound and the decimal 2/3 difference; the wrong-kind
  `2xx` answers; the once-only writes that answer `:write_unconfirmed`; the stale core floor
  (`~> 0.3.109`); `get_roles/1` in the option table. `docs/design/README.md` no longer lists a
  `closed/README.md` that does not exist.

## [0.2.152] - 2026-10-19

### Added

- **The venue's documented list filters are options.** Each is sent only when given, checked
  before a request goes out (`{:error, {:invalid_option, key, value}}`), and refused or
  honoured the same way by `DpExchange.Gemini.Fake` from the one `OptionKeys` table:
  - `list_clearing_orders/1`: `:funded` (boolean), `:status` (non-blank string), `:timestamp`
    (only orders after it; a `DateTime` is milliseconds) and `:limit_orders` (whole number
    >= 1), beside the filters it already took. `false` for `:funded` is sent, not dropped.
  - `list_clearing_brokers/1`: the submission window (`:submission_start` /
    `:submission_end`, each needing both bounds) and the same four, which
    `/v1/clearing/broker/list` documents beside `symbol` and the expiration window.
  - `list_clearing_trades/1`: `:timestamp` and `:limit_trades`, the venue's second spelling of
    `:since_nanos` and `:limit`. Naming both of a pair is
    `{:error, {:conflicting_options, [first, second]}}`: the venue states no precedence, so
    none is guessed. With `:limit_trades` the default `limit_per_account` is not sent.
  - `get_transfers/2`: `:show_completed_deposit_advances` (boolean).
  - `get_staking_history/1`: `:currency`, `:interest_only` (`interestOnly`) and `:sort_asc`
    (`sortAsc`). `get_staking_rewards/1`: `:currency`.
  - **Not exposed, on purpose:** `showPendingBalances` on `/v1/balances`. It slows the venue's
    reply to add `pendingDeposit` / `pendingWithdrawal`, and `Core.Types.Balance` has nowhere
    to carry either, so the option would cost latency for a figure dropped on arrival.
- `Private.validate_clearing_trades/1` (exposed for the Fake, like its siblings).
- A text frame on the socket that is not a JSON object raises one `:data_quality` notice
  (`details.reason: :undecodable_frame`, `details.bytes`; never the text), as an unreadable
  trade, book ticker or depth frame already did. It was dropped in silence. `Feed` throttles it
  per `{kind, reason, symbol}` like the others.

### Fixed

- **One `link_down` per `link_up`.** `websockex` calls `handle_disconnect/2` again for every
  failed reconnect, and the socket reported the loss each time: a venue refusing connections
  for ten minutes sent a `:link_down` notice and a `[:dp_exchange, :link, :down]` event per
  attempt with no `link_up` between, so a metrics consumer's link gauge counted one outage as
  dozens. Only the first call after a connect reports the loss; every attempt is still a
  `[:dp_exchange, :link, :reconnect_attempt]`.
- **A subscribe answer whose `status` is not a number no longer crashes the socket.** The
  refusal notice interpolated the venue's `status` as it came, so `"status": {}` raised
  `Protocol.UndefinedError` in the socket process and took the connection (and a `Feed`
  restart) with it. The status is shown bounded; an integer is unchanged.
- **A depth diff in flight when its symbol was unsubscribed is no longer delivered as the
  absolute book.** On a `snapshot` connection `unsubscribe/3` forgets the symbol's anchor so a
  later resubscribe is read as a snapshot; the venue's next in-flight diff then arrived as the
  "first frame" and was delivered as an `OrderBook` holding only the levels that diff changed.
  A frame for a symbol with no depth subscription on such a connection is dropped.
- **Decoders read only the field names the vendor's schema has.** `estimate_withdrawal_fee/5`
  no longer falls back to `feeAmount` / `feeCurrency` (`/v2/transfers` row names; the estimate
  has `fee` and `currency`), a staking stake or redemption no longer reads `id` as its
  `transactionId`, and a withdrawal reply no longer reads `clientTransferId` or the invented
  `txn_hash`. A reply that only had the old spelling is now `:unexpected_response_shape` /
  `{:write_unconfirmed, _, _}` rather than a value read from a field nobody documented.
  `withdraw/6` also no longer reads `status` or `txHash` from the reply: neither is in
  `WithdrawCryptoFundsResponse` (`withdrawalId`, `address`, `amount`, `currency`, `fee`), and no
  captured withdraw response in `docs/reference/gemini` carries them (they appear only on
  `/v2/transfers` rows, rest.yaml:3330-3353 and :8942). A `Withdrawal` is always `:pending` with
  `tx_id: nil`; `get_transfers/2` is where a transfer's status and hash are read. The tick AA
  stated-outcome behaviour rested on those undocumented fields and is withdrawn.
- **`DpExchange.Gemini.Fake` canned bodies match the vendor's schema.** `get_accounts` answers
  `account` as the object the venue sends (`accountName`, `shortName`, ...) beside `users`;
  `get_transactions` answers the vendor's `Transaction` trade and transfer shapes instead of
  `type: "Trade" | "Deposit" | "Fee"`; `list_custody_fees` answers `txTime`, `feeAmount`,
  `feeCurrency`, `eventType` instead of `currency`, `amount`, `timestampms`; `list_networks`
  by asset answers `NetworkToken` (`token`, `network` list); `request_approved_address` and
  `remove_approved_address` answer the one `message` the venue sends; `add_payment_method`
  answers `referenceId` (US) or `result: "OK"` (CA) and no longer echoes the caller's bank
  fields back; `get_clearing_order` / `create_clearing_order` carry `is_confirmed`, the field
  their docs tell a caller to read; the fixed clearing orders carry `quantity`;
  `get_notional_balances` no longer invents a `notionalCurrency` field and carries the
  `availableForWithdrawal` pair `NotionalBalance` names.
- The Fake now narrows the clearing listings by `:counterparty`, `:status`, both windows,
  `:timestamp` and `:limit_orders` (it filtered only `:symbol` and `:side`), and the staking
  reads by `:currency`, `:interest_only` and `:sort_asc`. `:funded` is validated and narrows
  nothing: no document says what the venue filters on.
- `Fake.get_trade_history/2` answered `[]` whatever it was asked. It now answers two `Fill`s
  shaped as `MyTrade` decodes, and applies the real call's checks (`validate_history_opts`
  before the credential) and filters (`:symbol`, `:since` on or after, `:limit` the most
  recent N).
- `get_staking_history/1` no longer reads `amountPaidSoFar` / `amountRemaining` off a history
  row: `StakingTransaction` (rest.yaml) has neither (they belong to the unstake reply,
  `StakingWithdrawal`). `amount_paid_so_far` / `amount_remaining` are `nil` on a history row.
  `Fake.get_staking_history/1` states no progress either, so it is no more capable than the
  real call.
- `stake/4` and `unstake/4` each read only their own reply schema. `stake/4` reads
  `StakingDeposit` (`transactionId`, `providerId`, `currency`, `amount`): it no longer reads
  `amountPaidSoFar`, `amountRemaining` or `requestInitiated`, which that schema lacks, so
  progress and `venue_time` are `nil` and a present-but-hostile value in them is ignored.
  `unstake/4` reads `StakingWithdrawal` (`transactionId`, `currency`, `amount`,
  `amountPaidSoFar`, `amountRemaining`, `requestInitiated`) and no `providerId`, which that
  schema lacks, so its `provider_id` is `nil` (`Fake.unstake/3` states none either); an
  unreadable field of its own is still `{:write_unconfirmed, key, :unexpected_response_shape}`.
- Test canned bodies that used a type the schema does not state (a string `tid` on `MyTrade`,
  a string bookTicker `E` where `NanosecondTimestamp` is an integer, a `status` on the withdraw
  reply, a quote-shaped body for the instant-execute reply, a list for the single-object
  `/v2/network/{token}` reply, hand-built notices with a text `reason`) were corrected to the
  schema. The tier-2 live test now waits for the `TopOfBook` the stream delivers, not a
  `Quote` with a `bid` and a trade-less `venue_time`.
- Test canned bodies that used names or shapes the schema lacks were corrected to it
  (transactions, custody fees, add-bank, approved-address, internal-transfer and account
  replies); hostile-input bodies keep their hostile shape.

## [0.2.151] - 2026-10-18

### Changed — BREAKING

- A call that is always sent exactly once (the `@sent_once` writes: `place_order`,
  `cancel_order`, `cancel_all_orders`, `commit_conversion`, `convert`, `get_deposit_address`,
  `add_payment_method`, `transfer_internal`, `request_approved_address`,
  `remove_approved_address`, `stake`, `unstake`, `create_account`, `rename_account`,
  `revoke_access_token`, the four clearing writes) and `refresh_access_token/3` now refuse
  `:retry_delay` as `{:error, {:unknown_option, :retry_delay}}`, as they already refused
  `:retry_attempts`: with one attempt there is no retry to wait before, so nothing read it.
  Facade and Fake share the table.
- The money `:amount` of a write that is not a positive finite number is
  `{:error, {:invalid_amount, value}}`, the value as given (family rule W4). It was
  `{:non_positive_amount, :amount, v}` for zero and negatives and `{:invalid_decimal, :amount,
  v}` for NaN, Infinity and words; floats were already `{:invalid_amount, v}`. Applies to
  `stake`, `unstake`, `convert`, `withdraw`, `transfer_internal`, and the other calls that
  take an `:amount` (`quote_conversion`, `commit_conversion`, `estimate_withdrawal_fee`,
  clearing orders, margin preview) on the real path and the Fake. Other fields (`:price`,
  `:fee`, `:total_spend`) keep their tags.
- `transfer_internal` checks the asset and amount before the account names in its terms, on
  the real path and the Fake (positional arguments first), so a bad amount is
  `{:invalid_amount, v}` whatever the terms hold. `OptionKeys.check_terms/2` accepts
  `:credentials` for the terms, as every call may be handed one.

### Fixed — BREAKING

- `get_transactions/2` `:since` is milliseconds, like every other `:since` in the package
  (a `DateTime` is unchanged; an integer or a string of digits is now converted x 1_000_000
  to the venue's `timestamp_nanos`). It used to forward the integer as given, so a
  millisecond value was read by the venue as nanoseconds: a 1970 window that silently
  answered the whole history. A caller who passed nanoseconds must now pass milliseconds.
  The Fake filters identically. The clearing reads' explicitly named `:since_nanos` is
  unchanged.

### Tests

- The contract test declares `endpoint_opts:` for `stake`/`unstake` (`provider_id`) and
  `convert` (`symbol`, `side`) so groups 43, 47 and 48 reach the amount and get a
  `StakingTransaction`, and `unknown_order_id:` (a numeric id) for group 49.
- Tightened assertions that passed for any error: the trade-frame decoder tests now name
  `{:invalid_decimal, field, value}` / `:unexpected_frame_shape`, the `commit_conversion`
  sent-once test names `{:write_unconfirmed, "20930", _}`, and the `withdraw` retry-key test
  asserts the table accepts both keys instead of `!=` against one tuple.

## [0.2.150] - 2026-10-18

Depends on dp_exchange_core 0.3.105 (conformance group 46: a call that sends no request takes no transport key).

### Changed — BREAKING

- A shared transport key is accepted only by a call that reads it (tick AK). A call that
  sends no request (`market_status/1`, `subscribe/2`, `unsubscribe/2`, `update_symbols/2`,
  `subscribe_notices/1`, `coverage/1`, `coverage_by_kind/1`, `wanted/1`, `live?/1`) used to
  accept `:timeout`, `:plug`, `:weight` and the rest and read none of them. It now accepts
  only `:credentials`, plus `:environment` where it picks the feed or the environment, and
  its own keys; any other transport key is `{:error, {:unknown_option, key}}` on the facade
  and the Fake (an `ArgumentError` on `coverage/1`, `coverage_by_kind/1`, `wanted/1` and
  `live?/1`).
- The writes sent exactly once (`place_order`, `cancel_order`, `cancel_all_orders`,
  `commit_conversion`, `convert`, `get_deposit_address`, `add_payment_method`,
  `transfer_internal`, `request_approved_address`, `remove_approved_address`, `stake`,
  `unstake`, `create_account`, `rename_account`, `revoke_access_token` and the four clearing
  writes) refuse `:retry_attempts`: it was forced to 1 whatever the caller gave. A caller
  passing `retry_attempts: 0` to one of them must now drop the option.
- `refresh_access_token/3` refuses `:environment`, `:base_url` and `:retry_attempts`: it posts
  to `:auth_url` (so a sandbox `:environment` never moved it) and is sent once.
- `DpExchange.Gemini.OptionKeys.not_read/1` names, per call, the shared keys it sends a
  request and still does not read.

- `:adapter`, `:weight`, `:retry_delay`, `:max_retry_after_s` and `:max_body_bytes` were
  accepted on every REST call and dropped before `Core.HttpClient` (`Rest.request_opts/1` and
  `Private.request_opts/1` forwarded seven keys). They are forwarded now: `weight: 7` is what
  the limiter is asked for, and `max_body_bytes: 10` refuses a larger reply as
  `{:exchange_error, :gemini, {:response_too_large, 10}}`. Both are tested.


## [0.2.149] - 2026-10-18

Depends on dp_exchange_core 0.3.103 (conformance groups 44, fake export parity, and 45, notice shapes).

### Fixed

- `DpExchange.Gemini.child_spec/1` derives its default child id from the environment
  (`DpExchange.Gemini` for production, `DpExchange.Gemini.Sandbox` for sandbox). The tree the
  `Supervisor` moduledoc shows, production and sandbox side by side with nothing named,
  carried two children with one id, which the parent supervisor refuses to start. An explicit
  `:name` still wins.
- A signed call made with OAuth credentials and given `:account` answers
  `{:error, {:unsupported_option, :account}}` before anything is sent (the real adapter and
  `Fake`). An OAuth call signs nothing and carries no body, so the option was accepted and
  dropped, and the token's own account answered for the account the caller named.
- `revoke_access_token/1` no longer lists `:account` among its options. The call is OAuth-only,
  an OAuth call signs nothing and sends no body, so the key was accepted and never read: a
  stray `:account` there is now `{:error, {:unknown_option, :account}}`, like any other key
  the function does not use. `usage-rules.md`'s option table is corrected to match.

## [0.2.148] - 2026-10-17

### Fixed

- `get_symbols/1` refuses (`{:error, :unexpected_response_shape}`) a `/v1/symbols` array that
  holds an entry which is not a string. Such entries were silently dropped, so the catalogue
  came back with a hole in it and no way to tell.
- An order read back (`get_order/3`, `get_orders/2`, `cancel_order/3`, `place_order/3`)
  reports `order_type: nil` when the venue sent a `type` this package has no atom for. The
  catch-all answered `:limit` for any such string (an auction-only or block order, a spelling
  added later), so it read as an ordinary limit order the caller chose. `"exchange limit"`,
  `"limit"`, a `null` or an absent `type` are unchanged (the options array still names
  `:post_only`, `:ioc` and `:fok`).

### Changed — BREAKING

- **An option a facade call does not read is refused, not ignored.** Every
  `DpExchange.Gemini` function that takes `opts` answers `{:error, {:unknown_option, key}}`
  for the first key it does not read and `{:error, {:invalid_options, opts}}` for options
  that are not a keyword list, before anything is sent and before the credential is read. A
  misspelt `limt:` or `sinse:` used to be dropped and answered a different question from the
  one asked. `coverage/1`, `coverage_by_kind/1`, `wanted/1` and `live?/1` have no error
  channel and raise `ArgumentError`. `DpExchange.Gemini.Fake` answers identically (same
  table, `DpExchange.Gemini.OptionKeys`), so conformance group 43 passes. A call the venue
  does not serve still answers `:not_supported` whatever the options. Requires
  `dp_exchange_core ~> 0.3.101`. A funding payment report (`funding_payment_report/1`,
  `funding_payment_report_file/1`) no longer accepts, and silently drops, a shared `:symbol`;
  `rename_account/3` no longer accepts `:account` or `:name` (its arguments), and
  `transfer_internal/4` refuses an unknown key in its `[from:, to:, client_transfer_id:]`
  terms. The per-function keys are in `usage-rules.md`.

Present-but-unreadable no longer becomes `nil` (family rule: unreadable refuses, never
substitutes). Absent or `null` is still `nil` where the vendor's schema marks the field
optional (checked in `rest.yaml`: none of these is `required`). Each is now
`{:error, :unexpected_response_shape}`:

- `get_balances/2`: a row whose `amount` or `available` was sent and cannot be read (wrong
  type, `"NaN"`, absurd exponent). It was `balance: nil` / `hold: nil` inside `{:ok, _}`.
- `get_staking_rates/1`: a sent `ratePct`, `rate`, `apyPct` or `depositUsdLimit` that cannot
  be read. It was `nil` for that figure.
- `get_funding/2`: a sent `fundingTimestampMilliSecs` or `nextFundingTimestamp` that is not a
  positive, in-range epoch in milliseconds (zero, negative, out of range, text). It was `nil`.
- `quote_conversion/4`, `commit_conversion/2`, `convert/4`: a sent `price`, `fee`,
  `totalSpend` or `quantity` that cannot be read. It was `nil` (on a commit this is
  `{:write_unconfirmed, _, _}`, as for any unreadable settled reply).
- `get_market_overview/1`: a row that is not an object or has no string `pair` refuses the
  overview. It was skipped, so the overview looked complete with a priced pair missing.
- `get_price/2`: a ticker `volume` that is not an object, or a base-asset figure that cannot be
  read, refuses. It was `volume: nil`.
- `list_approved_addresses/2`: a sent `createdAt` that is not a positive, in-range epoch refuses
  the list. It was `requested_at: nil`.
- `get_order/3`, `get_orders/2`, `cancel_order/3`: an order row whose `order_id` is missing,
  `null`, blank or not an id, or whose `symbol` or `side` is sent and unreadable (not text; a
  side other than `buy`/`sell`), refuses (`get_orders/2` refuses the whole list, so no open
  order is hidden). It was an `%Order{}` with `id: nil`, `symbol: nil` or `side: nil`. An
  absent or `null` `symbol` or `side` is still `nil`.

Money writes whose 2xx reply cannot be read take the write's own unconfirmed tag instead (the
money may have moved, so a bare error would invite a second send):

- `withdraw/6`: a present, unreadable `fee` is `{:error, {:write_unconfirmed, transfer_id,
  :unexpected_response_shape}}`. It was `fee: nil` inside `{:ok, _}`.
- `stake/4`, `unstake/4`: a present, unreadable `amountPaidSoFar`, `amountRemaining` or
  `requestInitiated` is `{:write_unconfirmed, transactionId, :unexpected_response_shape}`. It was
  `nil`.

`place_order/3` is deliberately NOT in this list: a 2xx naming a readable `order_id` returns
the placed `%Order{}` with unreadable figures as `nil`, because the id is the handle the caller
needs to cancel it, and an unreadable or missing `order_id` stays `:order_unconfirmed`. Its
status is never vouched as a full fill from an unreadable amount.

## [0.2.147] - 2026-10-17

### Dependencies

- Requires `dp_exchange_core ~> 0.3.99`: its tightened conformance groups 12 and 38 run
  against this package's fake and pass.

### Fixed

- A socket process that crashed (rather than disconnecting) left its
  `[:dp_exchange, :link, :up]` open: only `Socket.handle_disconnect/2` emitted
  `[:dp_exchange, :link, :down]`, and a crash runs no `handle_disconnect/2`, so a metrics
  consumer's link gauge stayed up for a dead connection while the `:link_down` notice fired.
  `Feed` now emits `link_down` (bounded reason text) when it sees the socket's `EXIT`, once,
  and not when the socket already reported its own drop.
- `Fake` lacked every public `DpExchange.Gemini` function that is not a `Venue` callback, so a
  consumer's test got `UndefinedFunctionError` for a call that works against the real adapter.
  Added, at the facade's arities, each refusing with the real call's own validation in the real
  order (new `Private.validate_*` functions), then the credential, then a fixed answer in the
  vendor's response shape: `live?/1`, `venue_does_not_serve/0`, `seed_nonce/1` (process-local;
  never moves the node-wide counter), `next_funding_timestamp/2`, `get_account_margin/1`,
  `list_funding_payments/1`, `funding_payment_report/1`, `funding_amount_report/2`,
  `funding_payment_report_file/1`, `get_margin_account/1`, `get_margin_rates/1`,
  `preview_margin_order/2`, `create_clearing_order/2`, `create_broker_clearing_order/2`,
  `get_clearing_order/2`, `cancel_clearing_order/2`, `confirm_clearing_order/3`,
  `list_clearing_orders/1`, `list_clearing_brokers/1`, `list_clearing_trades/1`,
  `list_accounts/1`, `refresh_access_token/3` (rotates the refresh token) and
  `revoke_access_token/1`. A test asserts the facade's exports minus the Fake's are empty.
- README: the callback count was 88 with 64 experimental; `DpExchange.Core.Venue` defines 89
  `@callback`s (the four `@optional_callbacks` included, all defined here), 24 unsupported, so
  65 experimental.

### Added

- `Auth.check_seed/1` and `Private.validate_*` request validators (internal), so the Fake
  refuses exactly as the real calls do.

## [0.2.146] - 2026-10-16

### Changed

- Requires `dp_exchange_core ~> 0.3.98`; the conformance suite now runs group 42 (an ambiguous
  `place_order/3` is `:order_unconfirmed`) against the real path.

## [0.2.145] - 2026-10-16

### Changed

- Private reads (all POSTs) and `withdraw/6` now request three attempts explicitly instead of
  relying on Core's default, which becomes one attempt for a POST. A retry is signed afresh
  (new nonce); `withdraw/6` retries on its `clientTransferId`. Keyless writes are still sent
  once. A caller's `:retry_attempts` still wins.

## [0.2.144] - 2026-10-16

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.2.143] - 2026-10-16

- **The last subscriber dying releases the feed's wanted set (tick AG).** `wanted` is one set
  for the whole feed, and a symbol outlived every consumer that asked for it: the venue went on
  streaming it, the tick and every reconnect resent it, and each frame went to nobody. When the
  last pid subscriber is `:DOWN` (a registered-name subscriber is never monitored and keeps the
  set alive) everything wanted is dropped as an `unsubscribe/2` drops it, and the wire
  unsubscribe is retried on the tick if it fails. A dial still open is not sent to.
- **`Fake.cancel_all_orders/2` cancels what the process placed (tick AG).** It answered one
  invented id (`"fake-gemini-order-1"`) and touched nothing, so orders a test had placed kept
  resting and `get_orders/2` still listed them. It now cancels the open placed orders and names
  them in `cancelled`; with none open both lists are empty.
- **A failed `update_symbols/2` no longer resurrects the symbols it removed (tick AG).** When
  the unsubscribe half went out and the subscribe half failed, the previous wanted set was
  restored whole, so the removed symbols were wanted again though the venue had stopped them,
  and the next tick resubscribed them. Now only the removed symbols are dropped from `wanted`
  (the error is still returned and the added symbols are still queued for a wire unsubscribe).
  A failure of the unsubscribe half itself still leaves `wanted` unchanged.

## [0.2.142] - 2026-10-15

- **`subscribe/2` refuses a `channels:` option; the Fake no longer takes it per call (tick AF).**
  `channels:` configures the feed's one connection at start, and the real `subscribe/2`
  silently ignored it while `Fake.subscribe/2` honoured it, so a consumer's tests passed with
  per-subscribe channels that production never applied. Both now answer
  `{:error, {:invalid_option, :channels, value}}` (after the symbol and subscriber checks).
  The Fake takes its channels from `Config` (`:dp_exchange_gemini`, `:channels`; per process
  via `Config.put_override/2`; default `[:quotes, :top_of_book]`), validated as `Feed` does at
  start, and `update_symbols/2` now pushes with them rather than the default. New public
  `Feed.reject_channels/1`; `Feed.validate_channels!/1` is now public.

- **Socket timers are cancelled when their subject goes away, not only ref-checked (tick AF).**
  The depth resync's `:pending` wait, its `:timeout` (unanswered unsubscribe) deadline, the
  refused-resubscribe `:retry` wait and the liveness check were scheduled with
  `Process.send_after/3` and their refs dropped, so each lived to its full delay after the
  resync completed, the symbol was unsubscribed or resubscribed, the connection dropped or the
  socket stopped. They are now held in state (`depth_timers`, `liveness_timer`) and cancelled
  at each of those points and in `terminate/2`. The ref checks in the handlers stay as defence
  for a message already in the mailbox.
- **A snapshot with a price listed twice on one side is refused (tick AF).**
  `WsDecode.to_order_book/3`, `WsDecode.to_order_book_from_depth_update/3` and
  `Rest.get_order_book/2` carried both rows into the book as separate levels, leaving no answer
  to which size rests at that price (`1.0` and `1.00` count as one price). Now
  `{:error, :unexpected_response_shape}`. A diff is unchanged: its rows are applied in order.

## [0.2.141] - 2026-10-15

- **`dp_exchange_core` floor raised to `~> 0.3.95` (tick AE).** The old floor predated `wanted/1`
  (0.3.93), the conformance group 41 options this package's contract test passes (0.3.94,
  ignored by an older Core: a silent pass) and the groups that no longer pass vacuously
  (0.3.95).

### Fixed

- **`Feed` no longer dials the venue inside a callback.** `subscribe/3`'s first connect (up to
  about 25 s with its frames), the resubscribe tick's redial and the crash redial all ran in
  `Feed`'s own process, so every other call queued behind them and a caller could exit at the
  25 s call timeout. The socket now dials in its own process (`Socket.start_link/1` gained
  `async: true`, which reports `{:dp_exchange, :gemini, :connected, pid}` on the first connect
  and exits `{:error, reason}` when it fails; `Socket.dial_budget_ms/1` is new). While a dial
  is open `coverage/1`, `coverage_by_kind/1`, `wanted/1` and `subscribe_notices/1` answer at
  once, and `subscribe/3`, `unsubscribe/2` and `update_symbols/2` are held and replayed in
  arrival order, so their return values are unchanged. A failed dial answers every held
  `subscribe/3` `{:error, reason}` with nothing registered, and is not reported as a socket
  crash.
- A `{:dial_timeout, ref}` net ends a dial that neither connects nor exits.
- The periodic resubscribe timer is a ref-checked chain of one: a stray `:resubscribe`
  message used to re-arm a second timer beside the first, doubling the tick for the life of
  the feed. A hand-sent `:resubscribe` now does the work of a tick without touching the timer.
- A redial timer still pending when a socket is dialled by another path is cancelled.

### Added

- `{:error, :dial_backlog_full}` when more than 1_000 calls are already held behind one dial.

## [0.2.140] - 2026-10-14

### Changed (BREAKING)

- **`get_price/2` and `get_top_of_book/2` answer `{:refused, :not_listed}` for an unlisted
  symbol, not `{:refused, :no_quote}`.** `/v1/pubticker`'s plain-text 404, `'X' does not have
  available data yet`, was measured live (2026-09-06) for a symbol that does not exist, so
  what it names is an unlisted symbol. 0.2.139 read it as `:no_quote`, following the family
  design's first reading; Core's conformance group 41, opted into here, caught it. Real path
  and `Fake` alike. This venue never answers `:no_quote`.

### Added

- The conformance suite runs group 41 (family reasons) with `unlisted_symbol:` and
  `padded_credentials:`. `dp_exchange_core` 0.3.94.

## [0.2.139] - 2026-10-14

### Changed (BREAKING: returned reasons, notice kinds and shapes; facade consistency, tick AD)

- A symbol the venue does not list is `{:refused, :not_listed}` on every single-symbol read,
  real and `Fake`, with no venue text in the reason. It replaces `{:refused, :invalid_symbol}`,
  `{:refused, {:invalid_symbol, text}}`, `{:refused, {:unknown_reason, "Supplied value 'X' is
  not a valid symbol"}}`, `get_trades/2`'s `{:unknown_reason, "BadRequest"}` and the bare
  `{:refused, :refused}` of an empty 404 (`get_funding/2`, `next_funding_timestamp/2`,
  `get_contract_stats/2`). `place_order/3`'s `InvalidSymbol` is `:not_listed` too (the table
  `Private` shares with `Rest`). `{:error, {:invalid_symbol, value}}` is unchanged: it is the
  local answer for a symbol that is not a non-blank string.
- `'X' does not have available data yet` (`/v1/pubticker`'s 404: `get_price/2`,
  `get_top_of_book/2`) is `{:refused, :no_quote}`, not `{:refused, {:unknown_reason, text}}`.
- A depth sequence gap or restart (`:sequence_gap`, `:sequence_restart`) and an undecodable or
  unreadable depth update or partial-depth snapshot are `:data_quality` notices, not
  `:degraded`; `:degraded` stays for `:silent_connection`, `:subscribe_unanswered` and a
  dropped slow subscriber.
- A refused subscription's `:refusal` notice carries `details.symbols` (the canonical symbols
  of the request, `[]` when untracked) and `details.reason: :subscribe_refused`.
- Every notice's `details.reason` is an atom; the text moved to `details.message`
  (`:undecodable_depth_update`, `:undecodable_book_ticker`, `:unreadable_book_ticker_level`,
  `:undecodable_trade`, `:disconnected`, `:socket_crashed`, `:resubscribe_failed`,
  `:resync_unsubscribe_unanswered`, `:resubscribe_refused`, `:book_not_rebuildable`, ...).
- A plaintext `:base_url` or `:auth_url` is `{:error, {:insecure_url, :gemini}}`, not
  `{:insecure_url, :base_url | :auth_url}`.
- A malformed range is `{:error, {:invalid_range, range}}` for a bad bound as well; the
  `{:invalid_range, :start | :end, value}` shape is gone.

### Added

- `DpExchange.Gemini.wanted/1` and `Fake.wanted/1`: the symbols the consumer asked to stream
  (sorted, canonical), against `coverage/1`'s what-arrived. A plain public function; Core's
  `Venue` behaviour does not declare it at the pinned version.
- usage-rules.md states that `:credentials_rejected` is never emitted, because no Gemini
  feed authenticates.

### Fixed

- Vendored websockex re-joined the whole unparsed buffer on every TCP chunk, so a large frame
  arriving in `n` chunks copied O(n^2) bytes. Chunks now wait in a pending list (O(1) each)
  until the length the frame's own header declares has arrived and are joined once
  (`## VENDORED FIX (5)` in `lib/vendor/websockex.ex`; the 16 MiB bound and every other local
  change are unchanged). A test streams a 2 MiB frame in 1 KiB writes, with a ping behind it
  in the last write, and requires the frame and the leftover bytes to be read.
- Hot-path retention (tick AD). `Feed`'s `late_subscribes` set was emptied only by a wire
  unsubscribe that succeeded, so a symbol whose failed subscribe was later made good stayed in
  it for the life of the feed (one entry per such symbol) and gave a later failed unsubscribe
  of the same symbol the "subscribe may still land" treatment on reconnect. It is now narrowed
  to `unsubscribe_pending` wherever that set is narrowed. A symbol quoted in a `Socket` notice
  (`noticed/1`) and a `Trade`'s string id are now copied rather than left as sub-binaries of the
  frame they were decoded from, so a 64-byte symbol or an id no longer keeps a whole depth frame
  alive in `Feed`'s notice table or a consumer's tape.

## [0.2.138] - 2026-10-14

Decoder robustness against hostile or malformed venue payloads (tick AC). Every decoder in
`Rest`, `Private`, `WsDecode` and `Socket` was read for a raise, a stall, or a plausible value
standing in for an unreadable one.

- **`Auth`'s nonce-counter wait is measured on the clock, not counted in sleeps.** A caller that
  found the creation lock taken waited "5 s" by adding 1 per `Process.sleep(1)`, but each sleep
  is a lower bound and took several milliseconds under load, so the wait ran past 30 s (seen
  under the full cover gate) with a signing caller blocked for all of it. It now waits until a
  monotonic deadline 5 s out.
- **Hardening: `Private.epoch_ms/1` bounds a `Decimal` timestamp's exponent before any
  arithmetic**, as `staking_time/1` and `Rest.candle_time/1` already did. It only refused NaN and
  Infinity, so under `decimal ~> 2.0` (which this package still allows) a `timestampms` of
  `1e999999999` reached `Decimal.round/3` and `to_integer/1` and built an integer of a billion
  digits in the caller's process (fills, orders, transfers). Decimal 3 refuses that exponent
  while decoding, so this is not reproducible in this repository's lock.
- **A socket `E` in the wrong unit became a valid 1970 time.** Any positive integer was read as
  nanoseconds, so milliseconds or microseconds dated a trade or delta to January 1970. `E` must
  now fall between 10^17 and 5 * 10^18 ns; outside it the trade or delta is refused, and a
  bookTicker's `venue_time` is `nil`.
- **Non-positive and negative sizes and prices were carried as real values.** A WebSocket or REST
  trade with a quantity of zero or less, a book or depth level priced at or below zero or sized
  below zero, a bookTicker size below zero and a fill priced or sized at zero or less are refused.
  A quantity of zero on a depth diff is still the venue's removal.
- **`broken` and the order flags are read strictly.** A REST trade whose `broken` is not a boolean
  is refused (`"true"` was counted as a trade that stood). An order whose `is_live` or
  `is_cancelled` is not a boolean is refused (`:strict` reads; `place_order/3` stays lenient): a
  string `"true"` reported a resting order as pending or filled.
- **Present and unreadable figures refuse the reply instead of becoming `nil`:** a candle's
  `volume` (also negative, and a bar whose low is above its high), `get_funding/2` and
  `get_contract_stats/2` amounts, a position's prices and P&L, a non-text `symbol`, `product_type`
  or currency code, a negative market-overview price, a non-positive quantization increment or
  negative minimum, and a non-positive FX rate. An absent field is still `nil`.
- **A snapshot or diff whose update id is not a whole number is refused.** `lastUpdateId` and `u`
  were copied onto `sequence` whatever they held (absent is still `nil`).
- **Notices quote the venue's `s` bounded.** A depth or trade frame with a map or a megabyte
  string in `s` put it into the notice's `details` whole.
- **`WsDecode.to_top_of_book/3` and `to_order_book_delta/2` refuse a frame that is not an
  object** (they raised on a list or string), and `WsChannels.address/2` refuses a symbol that is
  not text (it raised on a map).
- **`Fake.get_historical_prices/4` no longer raises for a `:start` in the last bar of year
  9999**; it answers an empty list as the real call does for a range past every bar.

## [0.2.137] - 2026-10-14

- **A subscribe that failed during a reconnect could land on the new connection unsubscribed
  from nothing.** Its frame waited in the sleeping socket's mailbox and was written to the next
  connection, while the reconnect cleared the unsubscribe the failure had queued. The venue
  streamed a symbol nobody wanted until the next reconnect. Those unsubscribes now survive the
  reconnect and are sent right behind the late frame.
- **Under an incremental `nonce_mode:`, an `InvalidNonce` refusal is re-signed once.** Two
  processes draw ordered nonces, but the smaller can reach the venue second, and the venue
  refuses it without acting on it. Every signed private call answered that way is signed again
  with a fresh nonce and sent once more (safe for a write: nothing was done). A withdrawal's
  attempt count does not include the refused attempt, so a later refusal stays a refusal.
  Nothing is re-sent under `:time_based`, where the refusal means clock skew.
- **Docs:** `{:error, :feed_timeout}` is documented as "no answer", not "not applied": the
  request is still applied when the feed reaches it, and the streaming calls are idempotent.

## [0.2.136] - 2026-10-13

- **A candle at or before the epoch was dated 1970.** A bar time of `0` or below became a
  1970-or-earlier `opened_at`, which this package already refuses for a print; it is now
  `{:error, {:unparseable_venue_timestamp, value}}`, like any unreadable bar time.
- **`Socket.start_link/1` raised on a forwarded `url: nil`** inside `Feed`'s call; it now dials
  the default endpoint, as a forwarded `nil` means everywhere else in this family.
- **A subscriber registered by name never heard `:reconnected`**; it was sent to a pid only.
- **Tests:** every line the suite never executed was read and either tested, proven dead and
  removed (unreachable float and pass-through clauses in `Rest` and `Private`, among others),
  or kept as a commented defensive clause.

## [0.2.135] - 2026-10-12

- **Endpoint inventory re-dated 2026-10-12:** two prediction-market reward reports appeared
  (`maker-rebate/payouts`, `taker-rewards/payouts/summary`). This package implements none of
  the prediction-market API, so no declaration changes.

## [0.2.134] - 2026-10-12

- **Security: a credential with a control character anywhere is refused.** A key, secret or
  OAuth token holding CR, LF, NUL, TAB or DEL in its interior reached the `X-GEMINI-APIKEY` or
  `Authorization` header (only the ends were checked). It is now `{:invalid_credentials, :gemini}`,
  in the real calls and the `Fake` alike.
- **Security: authenticated calls and the token refresh are https only.** A non-https
  `:base_url` or `:auth_url` answers `{:error, {:insecure_url, :base_url | :auth_url}}` before
  anything is signed; it sent the key, signature, bearer token, refresh token and client secret
  in the clear. Loopback http stays allowed for a local stub.
- **A `.` or `..` path parameter is percent-encoded**, so it is not a dot-segment.

## [0.2.133] - 2026-10-12

- **Docs (`usage-rules.md` and README checked line by line against the code):** corrected the
  bookTicker `Quote` re-send rule, the `1w`/`1M` behaviour for a `:start` older than the reply
  (the bars the venue sent, not an empty list, also corrected in the `Rest` moduledoc), auth
  scheme inference, the nonce rate (a tenth of the private ceiling, not 1/600th), the
  `{:refused, :not_found}` condition, and `order_unconfirmed` for a placement; the
  `subscribe/2` doc no longer claims `:channels` is a per-call option. Documented the jittered
  reconnect and crash-redial backoff, the bookTicker and socket notices, `:depth`, the
  `get_trades/2` options, the candle refusals, the streaming-call error shapes, every call sent
  once, and the staking, OAuth, clearing and funding-report refusal shapes.

## [0.2.132] - 2026-10-12

- **A second socket crash left the first crash's redial timer live.** `Feed` scheduled an
  unidentified redial per crash and never cancelled one, so after two crashes the earlier timer
  fired first and redialled ahead of the doubled backoff the second crash had earned. The redial
  timer is now replaced on each crash and a stale one does nothing.
- **A Socket in its reconnect backoff ignored its parent stopping it.** The wait, up to 30s, was
  a bare sleep, so a socket `Feed` had stopped or orphaned slept out the delay and dialled the
  venue once more. The wait now exits with the parent's reason.
- **Reconnect backoff is jittered** (`Socket.jittered_delay_ms/1`: shortened by up to a quarter,
  never lengthened; an immediate first reconnect stays immediate), so sockets dropped together
  by one venue fault no longer retry in lockstep. The `link_reconnect_attempt` telemetry
  `delay_ms` reports the delay actually waited.
- **A bookTicker unsubscribe forgets the symbol's last reported trade.** It was only reset on
  connect, so a long-lived connection kept an entry for every symbol it had ever carried. A later
  resubscribe reports the current last trade once, as a reconnect already does.

## [0.2.131] - 2026-10-12

- Docs: every public facade function is documented in HexDocs (137 added); docs build is warning-free.

## [0.2.130] - 2026-10-12

- **A bookTicker frame with an absent, blank or non-text symbol was dropped in silence.** Trade
  and depth frames with the same defect raise one `:data_quality` notice; this one now does too
  (`"undecodable book ticker"`, the venue's value quoted bounded).
- **Test suite (tick V, every test file read line by line):** staking fixtures now match the
  vendor's `StakingDeposit`/`StakingWithdrawal`; a fake-versus-real test that compared the real
  call with itself now compares only reads that have a fake; guard tests run against a raising
  plug so a broken guard cannot reach the real host; direct tests for the depth gap, stale and
  restart checks; `coverage_by_kind` and supervisor tests assert real values; waits on spawned
  processes are 5s; forming-bar tests no longer depend on a minute rollover; duplicate,
  can-never-fail and Decimal-only tests removed.

## [0.2.129] - 2026-10-12

### Changed (documentation only, tick U)

- `Fake`: every code comment re-read against the code. Corrected: the `get_order_book/2`
  depth-check ordering, `list_instruments/1`'s status (`:tradable`), the placed-order and
  history-read comments (closed orders include any cancelled here), the "declared but not yet
  implemented" section header (that section is mostly implemented), the preview/replace refusal
  comment, `stake/4` -> `stake/3`, the withdraw, add-payment-method and transfer-internal
  ordering comments, the padded-credential refusal, and the non-string symbol note.
- `Private.validate_fx_pair/1` doc: refuses a pair outside the fourteen served.

## [0.2.128] - 2026-10-12

### Changed (documentation only, tick T pass over `private.ex`, `fake.ex`, `auth.ex`, `environment.ex`, `supervisor.ex`, `credentials.ex`, `symbol_format.ex`)

- `Private`: the moduledoc now covers the whole authenticated surface and states the DV6 rule
  (every 4xx but a 429 is `{:refused, _}`, not only 400/401/403) and that `credential_scheme/1`
  infers the single present scheme when `:auth_scheme` is absent. `get_orders/2` and
  `get_trade_history/2` no longer say the venue's default page applies: both ask for 500 and
  refuse a full page with `{:error, :history_truncated}`. `{:error, :history_truncated}` is
  documented as carrying no payload (it said "the page was N"). `refresh_access_token/3` states
  its own 400/401/403-only refusal. Arities now name `Private`'s own (`withdraw/6`,
  `commit_conversion/2`, `place_order/3`); a misplaced comment moved to `auth_scheme/2`, a
  duplicated one removed, and a comment that put cancelled partial fills under
  `:partially_filled` corrected to `:cancelled`.
- `Auth`: the moduledoc lists the scaled nonce mode, no longer says "nothing helps" above
  2^64 (a declared scale does), and no longer calls an `:incremental_ns` refusal conclusive;
  `headers/5` documents `{:invalid_credentials, :gemini}`, `{:unsupported_nonce_mode, mode}` and
  `:nonce_exhausted`; `nonce/1`, `ensure_counter/0` and `seed_nonce/1` describe the three
  counters.
- `DpExchange.Gemini.Supervisor.start_link/1` gains its `@doc`; `SymbolFormat` says two (not three) overlapping
  pairs bite.

## [0.2.127] - 2026-10-12

### Fixed (tick T review of the depth resync state machine)

- **A depth resync's unsubscribe answer is matched by id, not by "the oldest key waiting".**
  Every resync unsubscribe carries its own unique integer id (spec: client-chosen, echoed). The
  old shared id 3 let the LATE answer of a resync that had timed out, or whose symbol the caller
  had unsubscribed, release ANOTHER symbol's resync before its own unsubscribe was answered, so
  an old-subscription frame could be taken for the fresh snapshot. An answer no key waits on is
  ignored.
- Tests that pinned a whole socket state after `handle_frame/2` (which stamps `last_heard_at`
  with a millisecond clock) now compare `depth_resync`, so a clock tick between two frames
  cannot fail them.
- **Subscribe and unsubscribe answers are matched by id, never by announce order (BREAKING for
  anyone sending `{:awaiting_ack}`/`:ack_withdrawn` to a `Socket`, which is internal).** Every
  subscribe and unsubscribe frame carries its own unique integer id; the announce
  (`{:awaiting_ack, id}`), the deadline (`{:ack_deadline, id}`) and the withdrawal
  (`{:ack_withdrawn, id}`) name it, and an answer retires exactly the request whose id it
  echoes. Before, answers (all `id: 1`) retired the oldest request, so a resync subscribe sent
  between a caller's announce and its frame could retire the caller's deadline and hide the
  resync's own refusal. UNMEASURED against the live venue: that it echoes an integer id other
  than 1 and 2 (the spec says it echoes the client's id). If it did not, no subscribe would be
  answered and the 15s unanswered-subscribe deadline would close the connection, loudly. The
  `capabilities/0` `measured_against` text says so.

### Changed (tick T, depth)

- **A symbol is on one diff channel at a time.** `Socket.subscribe/3` refuses `:depth` for a
  symbol on `:depth_fast` and the reverse with `{:error, {:conflicting_depth_channel,
  symbol}}`, before any frame is sent; the check and the record are one atomic step. Their
  frames cannot be told apart, so a sequence check and a resync could not tell which stream a
  frame belonged to. `depth_streams` is also cleared on a reconnect, which carries none.
- **A gap on a connection without the `snapshot` parameter stops the symbol.** The parameter
  is a per-connection one (websocket.yaml:1264), so a resubscribe there brings diffs only and
  no book can be rebuilt. The socket now marks the symbol stopped (`depth_stopped`), raises a
  `:coverage_change` notice (`delivering: false`, "depth book cannot be rebuilt on a connection
  without the snapshot parameter") and drops its frames until the caller subscribes it again,
  unsubscribes, or the connection reconnects. Before, it resubscribed and delivered diffs
  onto a book nobody held.
- Documentation sweep (README, `usage-rules.md`, moduledocs): `usage-rules.md` opened with
  sections that preceded its own title and now sits under it; function arities name the
  facade's (`withdraw/5`, `transfer_internal/4`, `add_payment_method/2`, `create_account/1`,
  `confirm_clearing_order/3`, `cancel_clearing_order/2`, `create_clearing_order/2`,
  `create_broker_clearing_order/2`, `get_clearing_order/2`, `list_clearing_trades/1`,
  `get_staking_history/1`, `funding_payment_report/1`, `list_custody_fees/2`,
  `get_transactions/2`) instead of a mix with `Private`'s; the websocket section says three
  things (it listed three); a garbled `ssl_options` sentence and duplicated `venue_time`
  paragraphs were cut; the core requirement is `~> 0.3.65`, not `0.2.1`; the candle docs
  state that `include_partial: true` applies no upper bound on an absent `:end`; the depth
  section describes the snapshot and non-snapshot behaviour and the id matching.

## [0.2.126] - 2026-10-12

### Fixed (tick S review of the tick R changes)

- **`get_historical_prices/4` with `include_partial: true` no longer drops a bar that opened
  ahead of this clock.** The default `:end` of "now" cut it off when the venue's clock ran a
  little ahead. With `include_partial: true` and no `:end` there is no upper bound; an explicit
  `:end` is still exclusive. `Rest.select_candles/4` (shared with the Fake) does it.
- **The depth resync no longer depends on the order of the venue's subscribe answer and the
  snapshot.** It is now unsubscribe (own id 3), wait for its answer, subscribe, and take the
  FIRST frame after the subscribe as the snapshot. Before, a snapshot that came ahead of the
  subscribe answer was dropped and the next diff taken as the anchor. UNMEASURED: that the
  venue answers an unsubscribe and sends no old frame after it; an unanswered unsubscribe
  times out (15s) into a retry.
- **A refused resubscribe no longer leaves the symbol listed and unsubscribed.** It is removed
  from `depth_streams`, announced (`:coverage_change`, `details.delivering: false`) and
  retried after a backoff of 5s doubling to 60s.
- **A depth sequence that restarts (goes backwards by more than one frame's span) is a gap in
  effect** (`"depth sequence restart"`, resynced) instead of every frame being dropped as stale
  until the counter passed the old value. A duplicate or just-late frame is still dropped
  (`WsDecode.depth_restart?/2`).
- **`depth_streams` and `depth_resync` are keyed by `{symbol, channel}`**, so `:depth` and
  `:depth_fast` on one symbol no longer overwrite each other. `depth_streams` is a `MapSet`
  of keys (internal state).
- **Resyncs are rate-limited** to one per `{symbol, channel}` per 5s: a gap inside the window
  waits out the rest of it, so a book that keeps gapping is not unsubscribed and resubscribed
  in a loop.
- **`Fake.get_order_book/2` honours `:depth`** (the first N levels a side; `0` or absent is the
  whole ladder), as the real call's `limit_bids`/`limit_asks`.
- Removed a stray blank line before `Rest.validate_trade_opts/1`.

## [0.2.125] - 2026-10-12

### Changed (tick R market-data conventions, family rules MD1-MD9 and DV1, DV6, DV7)

- **BREAKING: REST `Quote.venue_time` and `TopOfBook.venue_time` are always `nil` (MD7).**
  They were the HTTP `Date` response header, which is when the reply was served and not when
  the last trade happened or the quote was true. `/v1/pubticker` states neither (its only
  `timestamp` stamps the 24-hour volume window). `observed_at` states freshness. The `Date`
  parser was removed from `Rest`. `Fake` agrees.
- **BREAKING: `get_historical_prices/4` no longer returns the bar still forming (MD1).** A bar
  is in progress while `opened_at + width > now`; it is dropped unless `opts[:include_partial]`
  is `true` (then the last bar is returned as sent and may change on the next call). A
  non-boolean `:include_partial` is `{:error, {:invalid_option, :include_partial, value}}`.
- **BREAKING: the candle range is `:start` inclusive, `:end` exclusive (MD2).** The end filter
  was inclusive on both ends. An absent `:end` is now.
- **BREAKING: candle `opts[:limit]` is `{:error, {:unsupported_option, :limit}}` (MD4).**
  `/v2/candles` has no such parameter and the value was silently ignored.
- **BREAKING: a candle whose `opened_at` is not aligned to its width refuses the whole reply,
  `{:error, {:unaligned_candle, time}}`, and two candles with one timestamp refuse it
  `{:error, {:duplicate_candle, opened_at}}` (MD3).** The vendor does not say whether a bar's
  timestamp is its open or its close, and its own example (`candles.json`) repeats a
  timestamp and sits on a half hour rather than an hour. **UNMEASURED against the live
  venue**: both checks fail closed on what is unstated; a live run may show the venue is
  aligned and unique, or that it stamps closes. `1w` and `1M` have no modelled width and are
  not alignment-checked. The vendor example is now asserted to be refused.
- **BREAKING: `get_trades/2` `:limit` above 500 is `{:error, {:invalid_option, :limit, v}}`
  (MD4),** the vendor's "at most 500 records". With `:since` or `:since_tid`, a reply of
  exactly `limit` rows (50 when none is given) is `{:error, :history_truncated}`: the venue
  answers the most recent `limit` after the cursor, so older ones may be missing. UNMEASURED
  beyond the vendor's text.
- **BREAKING: a traded price of zero or less refuses the item or reply (MD6):** `Quote`
  (`last`), `Trade` (REST and stream), candle open/high/low/close,
  `{:error, {:non_positive_price, field, value}}`. On the stream a non-positive trade is not
  delivered (a `:data_quality` notice says so) and a book ticker's `c` of zero or less is no
  `Quote`. A bid or ask of `0` is no resting order (`nil`, size `nil` on the stream); a
  negative or unreadable one refuses (REST `:unexpected_response_shape`, stream a
  `:data_quality` notice).
- **BREAKING: a depth sequence gap now resubscribes the symbol (MD9).** The socket records the
  channel (`:depth` or `:depth_fast`) each symbol was subscribed on (`depth_streams`); on a
  gap it raises the one `:degraded` notice, does not deliver the gapped frame, sends the
  unsubscribe and then the subscribe, and drops every diff for the symbol until the venue
  answers the subscribe, when the symbol's sequence and anchor are cleared so the next frame
  is the fresh snapshot. Where the channel is unknown (no `Socket.subscribe/3`) it keeps the
  old behaviour. A stale or duplicate frame (`u` at or before the last applied) is dropped
  (`WsDecode.stale_depth?/2`); it already was, now with a test.
- **BREAKING: history truncation is exactly `{:error, :history_truncated}` (DV7),** no payload.
  It was `{:error, {:history_truncated, page_size}}` from `get_orders/2`, `get_trade_history/2`,
  `get_transfers/2`, `list_custody_fees/1`, `get_staking_history/2`,
  `funding_payment_report/2`, `list_accounts/1` and `list_clearing_trades/2`.
- **BREAKING: every private 4xx but a 429 is `{:refused, reason}` (DV6),** on POST and on
  signed GET. A 405, 409, 413, 415 or 422 answered to a placement used to be a bare
  `{:error, {:exchange_error, :gemini, "HTTP 4xx: ..."}}`, which reads as "nothing was
  placed" and neither refused nor unconfirmed. A 429 and a 5xx are unchanged. A 4xx answered
  to a retried withdrawal was already unconfirmed and still is.
- **Confirmed, no change (DV1):** an order request key the builder does not read is refused
  `{:unsupported_order_field, key}` by key, so a `nil` value is refused too; now tested.
- `Fake` follows all of the above through the same `Rest` functions
  (`validate_candle_opts/1`, `select_candles/4`, `check_trade_window/2`): candle bars sit on
  their width boundary, and `venue_time` is `nil` on the quote and top of book.

## [0.2.124] - 2026-10-12

### Fixed (tick R regression review)

- **BREAKING: a placement answered 2xx with `"order_id": null`, blank or not an id is
  `{:error, {:order_unconfirmed, client_order_id, {:missing_required_field, :order_id}}}`.** It
  was `{:ok, %Order{id: nil}}`: a success with no handle on the order. The family rule is that a
  2xx without the order id is unconfirmed.

- **A 404 is `{:refused, :not_found}` from `get_order/3` and `cancel_order/3` only when the
  body is a JSON object naming a `reason` other than `EndpointNotFound`.** Every 404 used to
  be read as "no such order", including the spec's own `EndpointNotFound` 404 and the HTML 404
  page a wrong host answers (`docs/reference/gemini/demo-environment.md`), so a `cancel_order/3`
  against the wrong host or a retired path told the caller the order was not there while it
  stayed live. Those 404s are now `{:refused, reason}` carrying the venue's words, as any
  other refusal. Unmeasured: the body the live venue sends for a truly unknown order.
- **Correction:** the `OrderNotFound` reason is NOT in the committed spec
  (`docs/reference/gemini/openapi/rest.yaml` has no such word); the 0.2.123 entry called it
  "documented". It stays mapped to `:not_found` as an exact-match word, unprobed. A caller must
  not read `:not_found` from `cancel_order/3` as "never existed": an order that already filled
  or was cancelled may answer the same, so reconcile with `get_order/3` or the order history.

## [0.2.123] - 2026-10-12

### Changed (BREAKING) - non-order writes (tick Q)

- **BREAKING: a write that may have been acted on is `{:error, {:write_unconfirmed, key_or_nil,
  reason}}`.** Covers `withdraw/5`, `transfer_internal/4`, `convert/4`, `commit_conversion/2`,
  `stake/3`, `unstake/3`, `create_clearing_order/3`, `create_broker_clearing_order/3`,
  `confirm_clearing_order/4`, `cancel_clearing_order/3`, `add_payment_method/2`,
  `request_approved_address/4`, `remove_approved_address/3`, `cancel_all_orders/2` and
  `revoke_access_token/1`. A timeout or connection failure after the send, a 5xx, a `2xx` that
  is not JSON and a `2xx` whose body cannot show what was done were bare `{:error, {:exchange_error,
  :gemini, _}}`, `{:error, {:undecodable_response, :gemini}}` or `{:error,
  :unexpected_response_shape}` (or a missing-field tuple), all of which read as "nothing
  happened". `key` is the handle sent: the `clientTransferId` for `withdraw/5` and
  `transfer_internal/4` (generated ones included), the quote id for `commit_conversion/2`, the
  clearing id for `confirm_clearing_order/4` and `cancel_clearing_order/3`, the `transactionId`
  for `stake/3` and `unstake/3` when the reply carried one, else `nil`. Validation, credentials,
  our own limiter refusing before any send, a venue refusal and an unmapped 4xx stay plain.
- **BREAKING: `withdraw/5` drops no key.** It retries (3 attempts, the `clientTransferId` makes
  that safe) but the final failure dropped the id, so a caller that retried without it sent the
  money twice. Now every outcome after a send that is not a success carries it, including a
  4xx or an `error` body answered to a RETRY (a duplicate `clientTransferId`: was
  `{:refused, _}`, now `{:write_unconfirmed, key, {:refused_after_retry, _}}`), a limiter
  refusing a retry after an earlier attempt went out, and a `2xx` that is not JSON (was
  `{:error, {:undecodable_response, :gemini}}`). Signer calls are counted, so a limiter refusal
  before anything was sent, and a refusal to the only attempt made, are unchanged.
- **BREAKING: `cancel_all_orders/2`, `request_approved_address/4` and
  `remove_approved_address/3` are sent once** (were retried 3 times by `Core.HttpClient`). A
  repeat of one that took effect is answered with empty lists or a refusal, which read as
  "nothing happened".
- **An accepted stake, unstake, conversion or commit whose reply cannot be read is
  `{:write_unconfirmed, ...}`** (was `{:error, {:missing_required_field, _}}` or
  `{:error, :unexpected_response_shape}` after the venue had accepted it). An unreadable
  OPTIONAL field is still `nil` in the returned struct.
- **BREAKING: a float amount is `{:error, {:invalid_amount, value}}`** (was accepted through
  `Decimal.from_float/1`) for `withdraw/5`, `transfer_internal/4`, `stake/3`, `unstake/3`,
  `quote_conversion/4`, `convert/4`, `commit_conversion/2` (amount, price, fee), the clearing
  calls and the margin preview's numbers. A float has already lost digits.
- **BREAKING: `transfer_internal/4` with `from` equal to `to` is `{:error, {:invalid_transfer,
  :same_account}}`; `from`/`to` (and a broker order's `source_counterparty_id` /
  `target_counterparty_id`) that are not non-blank strings are `{:error, {:invalid_option, key,
  value}}`** (an integer or `""` was signed). Absent is still `{:missing_option, key}`.
- **Fake:** `commit_conversion/2` returns the pair, rate, fee and quantity that were committed
  (was a fixed `USD -> BTC` at 40000); `withdraw/5` with no key returns a unique generated id
  (was the fixed `"fake-transfer-1"`); `transfer_internal/4` returns the venue's reply fields
  `fromAccount`, `toAccount`, `amount`, `uuid`, `message` (was the request's `sourceAccount`,
  `targetAccount`, `asset` -- fields the real reply does not carry; `amount` is a field the
  spec's reply does carry, so it stays). New shared validators: `Private.commit_terms/2`
  (replaces `validate_commit_terms/2`), `validate_internal_accounts/1`, `generate_transfer_id/0`.
- Not measured: how the live venue answers a repeated `clientTransferId` on `/v2/withdraw` (the
  spec says it will not create an additional withdrawal; nothing here probed it).
  `{:refused_after_retry, _}` treats that answer as unconfirmed whatever it is.

## [0.2.122] - 2026-10-12

### Changed (BREAKING) - trading conventions (tick P)

- **BREAKING: `place_order/3` that may have reached the venue is `{:error, {:order_unconfirmed,
  client_order_id_or_nil, reason}}`.** A timeout or reset after the send, a 5xx, a `2xx` that is
  not JSON (was `{:error, {:undecodable_response, :gemini}}`) and a `2xx` map with no
  `"order_id"` (was `{:error, :unexpected_response_shape}`) used to be bare errors a caller
  would retry into a duplicate order. The id carried is the `client_order_id` sent, as a string,
  or `nil` (this package generates none; nothing shows Gemini dedupes on it). Venue refusals,
  validation, missing credentials, an unmapped 4xx, a venue 429 and our own rate limiter refusing
  stay plain and unwrapped. A `2xx` naming an `order_id` stays `{:ok, %Order{}}`. Reasons are
  bounded to 256 characters.
- **BREAKING: nothing in an order is defaulted.** `:order_type` absent was `:limit`, now
  `{:error, {:missing_field, :order_type}}`; `:time_in_force` absent was `:gtc`, now
  `{:error, {:missing_field, :time_in_force}}` on `:limit`. A time in force on `:stop_limit`,
  `:post_only`, `:ioc` or `:fok` (which carry their own option, or none) is
  `{:error, {:unexpected_field, :time_in_force}}`, and no longer `:conflicting_execution_options`
  or `{:unsupported_time_in_force, option, :not_allowed_on_stop_limit}`. A tif other than
  `:gtc`/`:ioc`/`:fok` on `:limit` is `{:error, {:unsupported_order_combination, :limit, tif}}`
  (was `{:unsupported_time_in_force, tif}`).
- **BREAKING: an unread request key is refused.** `post_only: true` (and any other key outside
  `:symbol :side :order_type :time_in_force :quantity :price :stop_price :client_order_id`) was
  dropped and a plain limit order placed; it is now `{:error, {:unsupported_order_field, key}}`.
- **BREAKING: `:maker_or_cancel` is refused** (`{:unsupported_order_type, :maker_or_cancel}`). It
  is not a Core order type and `capabilities/0` never declared it; use `:post_only`.
- **BREAKING: validation order and tags.** Checked as request map, unread keys, symbol, side,
  order type, time in force, quantity, price, stop price, client order id, `opts[:account]`
  (was type, tif, price, symbol, quantity, side). A non-map request is
  `{:error, {:invalid_order_request, request}}` (was a `BadMapError`). A nil symbol is
  `{:invalid_symbol, nil}` (was `{:missing_field, :symbol}`). `{:non_positive_amount, field, v}`
  and `{:invalid_decimal, field, v}` on `:quantity`/`:price`/`:stop_price` are now
  `{:invalid_quantity, v}`, `{:invalid_price, v}`, `{:invalid_stop_price, v}`, and a float is
  refused (floats were accepted via their shortest representation). A side is `:buy`/`:sell` or
  that word in any case. A non-string `opts[:account]` is `{:error, {:invalid_option, :account,
  v}}` (was stringified onto the order).
- **BREAKING: an integer order id is refused** by `get_order/3`, `cancel_order/3` (and the Fake):
  `{:error, {:invalid_order_id, v}}`. Every id this package returns is a string; digit strings
  are unchanged.
- **BREAKING: an unknown order is `{:refused, :not_found}`** from `get_order/3` and
  `cancel_order/3` on a 404 or the venue's `OrderNotFound` reason (the latter is the venue's
  documented error name and has not been probed against the live venue). Was `{:refused,
  :refused}` / `{:refused, {:unknown_reason, "OrderNotFound"}}`.
- Facade: `place_order/2`, `cancel_order/2`, `get_order/2` and `get_orders/1` exist (`opts \\ []`).

### Changed (BREAKING) - the Fake

- Every `Fake.place_order/3` mints its own numeric id (was `"1"` for all), keeps the order in
  the calling process, and `get_order/3`, `cancel_order/3` and `get_orders/2` answer for it:
  resting orders from `get_orders/2`, cancelled ones under `history: true`. An id the Fake did
  not issue is `{:refused, :not_found}` (was an invented `{:ok, order}`). The order carries the
  side as `:buy`/`:sell` (was the caller's string). The Fake validates with the same
  `Private.validate_order/2`, now including the `:account` option. Orders are per process, as
  the Fake's subscriptions are; a reused `client_order_id` is a second order because the venue
  is not known to dedupe on it.

### Tests

- `trading_conventions_test.exs` covers the above; the existing order tests now name
  `order_type` and `time_in_force`.

## [0.2.121] - 2026-10-11

### Fixed

- **A plain `ws://` connection no longer needs the operating system's trust store.**
  `Socket.start_link/1` loaded the CA list for every URL, so on an image with no
  `ca-certificates` a `ws://` proxy or local server was refused with
  `{:error, {:tls_trust_store_unavailable, _}}` for a handshake that never happens. Only a URL
  whose scheme is `ws` skips the TLS options; `wss`, anything else and anything unparsable
  still take the verified defaults and still fail closed. Test: `ws://` with a failing
  `:cacerts_loader` starts.

### Tests

- The vendored `websockex` 16 MiB bound is now pinned on its fragment-reassembly branch (two
  9 MiB fragments close with 1009 although no single frame passes the bound) and on the
  other side of the bound (a 3 MiB valid JSON frame is read, answered by a pong, and the link
  stays up). Only the unfinished-single-frame branch had a test.

## [0.2.120] - 2026-10-11

### Changed (BREAKING)

- **A missing or blank credential answers the venue atom, not the scheme.**
  `Auth.headers/5` (and so every signed and bearer call, and `DpExchange.Gemini.Fake`) answered
  `{:error, {:missing_credentials, :api_key}}` or `{:missing_credentials, :oauth}` for a blank,
  missing or non-string field; it answers `{:error, {:missing_credentials, :gemini}}` now,
  which is what the no-credentials case already answered and what every other venue answers.
  Match on `{:missing_credentials, :gemini}`; which scheme was empty is no longer in the tag.
- **A credential with surrounding whitespace is refused, not sent.** A key, secret or bearer
  token such as `"k\n"` (the usual `.env` trailing newline) was signed as given and failed at
  the venue with an error about signatures. It is `{:error, {:invalid_credentials, :gemini}}`
  now, before anything is signed; the value is never echoed.
- **A single-symbol read refuses a symbol that is not a non-blank string.** `get_price/2`,
  `get_top_of_book/2`, `get_order_book/2`, `get_historical_prices/4`, `get_trades/2`,
  `quantization/1`, `get_funding/2`, `get_contract_stats/2` and `next_funding_timestamp/2`
  raised `FunctionClauseError` in the caller for `nil`, an atom or an integer, and sent
  `GET /v1/pubticker/` (an empty path segment) for `""`. All answer
  `{:error, {:invalid_symbol, value}}` now, decided locally before any request.
  `list_instruments(symbols: [...])` refuses a blank element as `{:invalid_option, :symbols, _}`.
  `DpExchange.Gemini.Fake` answered `{:refused, {:unknown_reason, ...}}` for `nil`; it answers
  the same refusal as the real call (`Rest.validate_symbol/1` is shared).
- **`get_historical_prices/4` refuses a range that is not a keyword list.** It raised in
  `Keyword.get/3`. It is `{:error, {:invalid_range, range}}` now, before any request; a
  `:start`/`:end` that is not a `DateTime` keeps `{:invalid_range, :start | :end, value}`.
  The Fake refuses the same way (`Rest.validate_range/1` is shared).

### Fixed

- **`subscribe([])` opened a socket for nothing.** It dialled the venue, so a consumer that
  had asked for no symbol found a connection open. It registers the subscriber and opens
  nothing; the socket is dialled by the first `subscribe/2` that names a symbol.
- **`DpExchange.Gemini.coverage/1` and `coverage_by_kind/1` raised `ArgumentError` for a feed
  addressed by a pid on another node** (`Process.alive?/1` accepts a local pid only). A remote
  pid is answered as not running: the empty map.
- **`DpExchange.Gemini.Fake.subscribe/2` raised `ArgumentError` when `to:` named an atom no
  process holds.** The push is skipped, as `Core.Fanout` skips it for the real feed, and
  `coverage/1` does not report a symbol that was delivered to nobody.
- **An explicit `ssl_options: []` (or `nil`, or a value that is not a keyword list) no longer
  drops certificate verification.** `websockex` reads an empty value as none and falls back to
  `verify: :verify_none`. Those values now take the verified defaults (`verify_peer`, the OS
  trust store, HTTPS hostname matching), and a non-empty list that does not mention `:verify`
  gets verification added beneath the caller's own keys (a caller's `:cacerts` or
  `:cacertfile` replaces the OS trust store). Only an explicit `verify: :verify_none` turns
  verification off.
- **`DpExchange.Gemini.Supervisor.start_link/1` and `Feed.start_link/1` wrap raw credentials**
  (`Credentials.wrap_opt/1`, idempotent). Only `child_spec/1` did, so a tree started with
  `DpExchange.Gemini.start_link(credentials: ...)` held the raw map in the supervisor's init
  argument and child specs, printed by `:sys.get_status/1` and any crash report.

## [0.2.119] - 2026-10-11

### Fixed

- **A refusal carried the venue's words whole.** `Rest.refusal_reason/1` is shared by every
  public and signed call, and a 400 or 404 body reaches it unbounded (Core's cap is 16 MiB).
  A CDN or proxy error page became the payload of `{:unknown_reason, text}`, and from there
  went into every caller's log; a long `message` on a known reason (`{:invalid_nonce, text}`)
  and a long unknown `reason` did the same. `status_error/2` and Core already quoted the other
  statuses bounded. The text is cut at 2,048 bytes, on a character boundary, and ends
  `... [truncated]`; text inside the bound is byte-identical, so a real Gemini reason is
  unchanged.
- **`Socket.start_link/1` raised where the operating system has no CA list.**
  `:public_key.cacerts_get/0` raises on a host without a trust store (a minimal container
  image), and `start_link/1` runs inside `Feed`'s `handle_call`, so the shared feed died with
  every consumer's subscription and the restarted one raised again on the next subscribe. It is
  `{:error, {:tls_trust_store_unavailable, reason}}` now, from `Socket.start_link/1` and so from
  the subscribe call. The connection is still never made unverified.
- **The vendored WebSocket loop buffered an unfinished frame without limit.** A frame header may
  declare a length up to 2^63, and a peer that never finished one grew the socket process until
  the node ran out of memory. An unparsed buffer, or a fragmented message reassembled, past
  16 MiB is closed with status 1009 ("message too big") and surfaces as an ordinary
  `:link_down` and reconnect. Gemini's frames are a few kilobytes; 16 MiB is the size of
  Core's HTTP body cap. This is a fourth patch to the fork, listed in its moduledoc.
- **`Feed` printed the caller's `:ssl_options` in a crash report and in
  `:sys.get_status/1`.** The option holds whatever the consumer needs for its own trust: a
  `:cacerts` list (hundreds of kilobytes in one log line), and for a private CA or a client
  certificate a `:key` or `:password`. `Feed.format_status/1` shows it as `:redacted`;
  `:sys.get_state/1` is unchanged.
- **Two refusals echoed a value that can be a secret.** `refresh_access_token/3` answered
  `{:error, {:invalid_option, :client_secret, value}}` with the secret in whatever shape it
  could not be sent (a charlist, iodata, a map holding it); the value is `:redacted` now.
  `add_payment_method/3` answered `{:error, {:invalid_details, details}}` with the caller's
  whole value, and a keyword list of the same bank fields is the likeliest mistake; it is
  `{:error, {:invalid_details, :not_a_map}}`; the fake already runs that check through
  `Private.validate_payment_details/1`.
- `Private.decimal/1` bounded every branch but a float's, whose exponent `from_float/1` keeps
  (`1.0e300`). Bodies are decoded with `floats: :decimals`, so none arrives from the venue
  today; the branch now matches the other copies.

### Documentation

- `Credentials`' moduledoc called `{DpExchange.X, credentials: ...}` "the supported child form"
  while the README says nothing reads a credential from the child's options (the calls that
  sign take it as an argument). It now says what the option is for: a host that does hand one
  to the tree does not print it.
- `usage-rules.md` states the 16 MiB frame bound, the `:tls_trust_store_unavailable` answer
  and the redaction of `:ssl_options`.

### Tests

- `tick_o_review_test.exs` covers the bounded refusal (page, multi-byte cut, known and unknown
  reason, text at the bound, and a signed call end to end) and the `Feed` status redaction.
- `socket_vendored_websockex_test.exs` drives a 4 GB frame header followed by 20 MiB against a
  real socket (closed at the bound, `:link_down`, socket still alive), and a trust store that
  raises.
- `tick_n_review_test.exs` and `tick_l_private_test.exs` now assert the redacted shapes above.

### Unmeasured, left alone

- A subscribe frame names every wanted symbol at once, on each socket channel, and so does the
  minute resubscribe. 347 symbols was measured live; nothing documents a frame or subscription
  limit (the AsyncAPI is silent), and the venue lists 347 symbols in all, so a larger frame is
  not reachable from its catalogue. Not chunked: chunking would change how acknowledgements
  are counted against the ack deadline, on a limit nobody has measured.

## [0.2.118] - 2026-10-11

### Fixed

- **A credential wrapped with `Credentials.wrap/1` was refused as ambiguous.** The struct
  always carries `api_key`, `api_secret` and `access_token`, and the scheme was inferred from
  which keys were present, so `%Credentials{api_key: k, api_secret: s, access_token: nil}` read
  as both header families and every call made with it was
  `{:error, {:unsupported_auth_scheme, :ambiguous}}`. `wrap/1` is public for a host that builds
  its own child spec, and its moduledoc said nothing downstream changes. Only a non-`nil` value
  counts now (`Private.credential_scheme/1`, shared with `Fake`); a key with a `nil` value and
  nothing else is still that key's scheme, so the answer for it is unchanged.
- **`Fake` accepted a blank or `nil` credential the real call refuses.** `GEMINI_SECRET=` is
  `""` and `Auth.headers/5` answers `{:missing_credentials, :api_key}` for it, while the fake
  took any value for the pair. It answers the same refusal now, for a blank or non-string key,
  secret or OAuth token.
- **Calls that act on a clearing order, and the token refresh, raised `FunctionClauseError`.**
  `get_clearing_order/3`, `cancel_clearing_order/3` and `confirm_clearing_order/4` had an
  `is_binary` guard on the id, so a `nil` or atom id (an unset variable) raised in the caller's
  process, on the call that executes a trade, and `""` was signed. They answer
  `{:error, {:invalid_clearing_id, id}}`. `refresh_access_token/3` with a `nil` or other
  non-string id or token answers `:client_id_required` / `:refresh_token_required`. A blank
  `:client_secret` (an unset `.env` variable) is left out of the form, as "sent only when given"
  says, rather than sent as `client_secret=`; one that is not a string raised in
  `URI.encode_query/1` and is `{:error, {:invalid_option, :client_secret, value}}`.
- **`get_fees/2` dropped a `:symbol` it could not send.** `symbol: :btcusd` answered with the
  general fee schedule, a plausible tier for the wrong question. A symbol that is not a
  non-blank string is `{:error, {:invalid_option, :symbol, value}}` (`Private.fees_params/1`,
  shared with the fake).
- **`withdraw/6` and `transfer_internal/5` sent a memo or idempotency key of any type.** A map,
  list, float, boolean, atom or negative number as `:memo` went onto the wire as given; it is
  `{:error, {:invalid_memo, memo}}` (a string or a non-negative whole number is a memo). A
  `:client_transfer_id` that was not a string was sent as it was; a value that is neither a
  string nor absent is now `{:error, {:invalid_option, :client_transfer_id, value}}`, because
  a caller who passed a key to keep a retry idempotent across a restart must not be given a
  different one. A blank string is still none. The fake shares both checks.
- **`stake/4` and `unstake/4` signed any `:provider_id`.** It is a non-blank string or
  `{:error, {:invalid_option, :provider_id, value}}` (absent is still `:missing_provider_id`),
  from `Private.provider_id/1`, which the fake calls too.
- **`get_deposit_address/4` accepted a `nil` or blank asset** and returned a `DepositAddress`
  with `asset: nil` around an address the venue had issued. It is
  `{:error, {:invalid_asset, asset}}`, checked after the network, before anything is signed
  (`Private.validate_deposit_request/2`, shared with the fake).
- **A free-text field the venue sent as a map or list reached a string field.**
  `DepositAddress` `memo` and `label`, `ApprovedAddress.label` and `FxRate` `source` and
  `benchmark` are text or `nil` now; a whole number (a destination tag) is its digits. An
  `FxRate`'s `pair` is the venue's own only when it is a non-blank string, else the pair asked
  for.
- **`create_account/3` raised on a non-string name, signed a blank one and sent any `:type`.**
  A `nil` name was a `FunctionClauseError` in `Private`, and `""` created an account with no
  name. A missing, blank or non-string name is `{:error, :name_required}` (what the facade
  already answered for a missing one), and `:type` is `"exchange"`, `"custody"`, the same two
  as atoms, or absent: anything else is `{:error, {:invalid_option, :type, value}}`
  (`Private.create_account_params/2`, which the real call and the fake share). `rename_account/2`
  had the same hole: a blank `:name` was sent as a rename to nothing and a non-string was sent
  as the JSON value it happened to be. `:account`, `:name` and `:shortname` are each absent or a
  non-blank string, else `{:error, {:invalid_option, key, value}}`
  (`Private.rename_account_params/1`, also run by the fake).
- **`preview_margin_order/3` raised `Protocol.UndefinedError`** on a `:side` or `:type` that
  was a map, list or tuple. It is `{:error, :missing_order_fields}`.
- **The funding reports signed their query unchecked.** `funding_amount_report/3` with a `nil`
  or blank symbol left it out of the query (the venue requires it), `rows: "abc"`, `rows: 0`
  or `rows: -5` became `numRows=abc`, `fromDate=yesterday` was sent as a date, and a map
  raised in `to_string/1`. They are `{:error, {:invalid_option, key, value}}` before the path
  is signed: a symbol is a non-blank string, `:rows` a positive integer, `:from` and `:to` a
  `Date`, a `DateTime` or an ISO 8601 date string. The two payment reports
  (`funding_payment_report/2`, `funding_payment_report_file/1`) take no symbol in the vendor's
  spec, so a `:symbol` shared in an options list is no longer appended to their signed query.
- **`get_order_book/2` sent any `:depth`.** `depth: "ten"` was a venue 400, `depth: -1` a count
  the venue never describes, and a map raised in `URI.encode_query/1`. It is a whole number of
  levels, `0` included (the vendor's prose says `0` returns the full side), else
  `{:error, {:invalid_option, :depth, value}}` from `Rest.validate_book_opts/1`, which
  `Fake.get_order_book/2` calls before it looks at the symbol (the fake ignored its options).
- **`:ssl_options` could not reach the socket.** `usage-rules.md` told a consumer to pass its
  own `:ssl_options` to replace the verified-TLS defaults, and `Feed` forwarded only `:url`,
  `:environment` and the two timeouts to the sockets it dials, so the option was dropped. It is
  forwarded now.

### Documentation

- `README.md` showed `{DpExchange.Gemini, credentials: my_credentials()}` as the child spec.
  Nothing reads a credential from the child's options (they are arguments to the calls that
  sign), so the example read as if it configured something. It now starts `[]` and passes the
  credentials to `get_balances/2`.
- `get_market_overview/1`'s `change_24h` is documented as the venue's `percentChange24h`
  unchanged with its unit **unestablished**: the vendor's example reads as a percent (`5.23`)
  and this package's fixtures as a fraction (`-0.0424`); nothing here measured which.
- `get_orders/2` says `/v1/orders` takes no filter, so `:symbol` narrows nothing on the
  resting read. `docs/reference/gemini/order-book.md` no longer says `depth` is read with
  `Keyword.get/3`.

### Tests

- `feed_test.exs` "the feed survives a linked socket being killed" was decided by a 500 ms
  `refute_receive`. It waits for the `:link_down` notice the feed raises for the crash it
  trapped (5 s), which a feed killed by the link could never send.
- `tick_n_review_test.exs` covers each fix above, holding the fake to the real call's answer
  where the fake has the same call.

### Unmeasured, left alone

- `create_clearing_order/3`'s `:expires_in_hrs` and `:counterparty_id` are signed as given.
  The vendor types the first `integer` on `/v1/clearing/new` and `integer` with
  `format: float` (its own example is `1.0`) on the broker form, so there is no single shape
  to refuse against.
- `get_order_book/2`'s `depth: 0`: the vendor's prose allows it and its schema says
  `minimum: 1`. It is passed through.

## [0.2.117] - 2026-10-11

### Fixed

- **A transport failure on an authenticated call carried the wrong venue tag.** Private calls
  meter against the `:gemini_private` limiter bucket, and `Core.HttpClient` tags its errors
  with the `:provider` that keys it, so a timeout or an unavailable limiter came back as
  `{:error, {:exchange_error, :gemini_private, _}}` while a bad status from the same call was
  `{:exchange_error, :gemini, _}`. A consumer matching the venue's tag missed every private
  transport failure. They are now `{:exchange_error, :gemini, _}`; telemetry keeps
  `provider: :gemini_private`, which is what separates the two buckets. `usage-rules.md`
  said the old tag and now says this.
- **A fill's `fee_amount` the venue sent and this package could not read became `nil`.**
  `get_trade_history/2` read it with the lenient `decimal/1`, so `"abc"` or a map was "the
  venue stated no fee" and a reconciliation summed it as zero. It refuses the page with
  `{:error, :unexpected_response_shape}`, as an unreadable order amount does; an absent fee is
  still `nil`. A non-string `fee_currency` is `nil` rather than carried into a `String.t()`
  field.
- **`Withdrawal.tx_id` was whatever `txHash` held.** A number or a map from the venue reached
  a field typed as a string. It is a non-blank string or `nil`.
- **A disconnect or socket-crash reason went whole into notices, telemetry and logs.**
  `Socket.handle_disconnect/2` and `Feed`'s crash and resubscribe-failure notices used plain
  `inspect(reason)`; a refused upgrade carries the venue's response and a crash carries a
  stacktrace with frame arguments. Bounded now (`limit: 50`, `printable_limit: 1_024`). A
  short reason such as `:closed` prints as before.

### Unmeasured, left alone

- Whether the venue ever sends `fee_amount` as `""`. It is refused as unreadable until
  measured.

## [0.2.116] - 2026-10-11

### Fixed

- **A public-data read's unexpected status quoted the whole body.** `Rest`'s symbol-scoped
  GETs put `inspect(body)` into `{:exchange_error, :gemini, _}`, so a CDN error page became
  the message. Quoted bounded now (`limit: 50`, `printable_limit: 2_048`), as `Private`
  and Core do.

- **History reads sent whatever page size and window they were given.** `get_orders/2`
  (`history: true`), `get_trade_history/2`, `get_transfers/2`, `list_custody_fees/2`,
  `list_accounts/2`, `get_staking_history/2`, `get_staking_rewards/2`, `list_clearing_trades/2`,
  `list_clearing_orders/2`, `list_clearing_brokers/2`, `get_transactions/2` and
  `list_funding_payments/2` put `limit: 0`, `limit: "ten"`, `since: ~D[2026-01-01]` and
  `symbol: :btcusd` straight on the wire (or raised in the caller): a venue 400 read as a
  credential problem, or a `since` JSON-encoded as an ISO string where the endpoint takes an
  epoch number, so the filter narrowed nothing. They are now
  `{:error, {:invalid_option, key, value}}` before anything is signed, from the new
  `Private.validate_history_opts/2`: a limit is a whole number from 1 to the vendor's maximum
  for that endpoint (500 orders, trades, accounts and staking history; 50 transfers and custody
  fees; 300 clearing trades and `/v1/transactions`), a window bound a `DateTime`, a
  non-negative integer or a string of digits (the staking windows a `DateTime` or an ISO 8601
  string), a symbol, currency, network or provider id a non-blank string, a clearing `side`
  `:buy` or `:sell`. What the venue does with a larger limit is undocumented, so it is refused
  rather than clamped.
- **`request_approved_address/5`, `remove_approved_address/4` and `list_approved_addresses/2`
  signed a `nil` or blank network or address.** `nil` built `/v1/approvedAddresses//request`
  and went into the allowlist payload as JSON `null`. They are `{:error, {:invalid_network,
  value}}` / `{:error, {:invalid_address, value}}` first, after the label.
- **`Withdrawal.amount` and `.memo` came back as the caller held them.** An integer or string
  amount, or an integer destination tag, was returned in fields typed `Decimal` and string.
  The amount is the `Decimal` that was sent and the memo its string; a blank memo is `nil`.
- **A conversion commit, a clearing confirm, a clearing cancel, an account rename and a token
  revoke were retried after a transport error.** The signer signs every attempt afresh, so the
  repeat is a new request: answered "quote spent", "already confirmed", "no such account" or
  401, and reported as `{:refused, _}` for something that had worked. They are sent once, like
  the other writes the venue cannot tell from their repeat; the transport error says the
  outcome is unknown. (`post_once/4`'s comment still described the pre-signer behaviour, a
  repeat refused for its nonce.)
- **`validate_fx_pair/1` raised `Protocol.UndefinedError`** on a map, tuple or list. It is
  `{:error, {:unsupported_fx_pair, inspect(pair)}}`.
- **`add_payment_method/3` raised on details that were not a map**, and `Auth.headers/5` raised
  `Jason.EncodeError` on a payload holding a tuple or pid. They are
  `{:error, {:invalid_details, details}}` and `{:error, :unencodable_payload}`.

### Changed

- **`Fake` refuses what the real call refuses, and filters by the same options.**
  `get_orders/2` (history) narrows its one closed order by `:symbol`, `:since` and `:limit`
  where it returned it whatever was asked; `list_custody_fees/2`, `get_transactions/2` (whose
  `:since` is nanoseconds), `get_staking_history/2` (now dated) and `get_staking_rewards/2`
  filter by their windows, limits and `:provider_id`. `withdraw/5` shares the memo rule
  (`memo: ""` with `memo_required: true` was accepted by the fake and refused by the real
  call), treats a blank `client_transfer_id` as none, and returns a `Decimal` amount and string
  memo. `stake/3`, `unstake/3`, `convert/4` and `quote_conversion/4` return `Decimal` amounts
  whatever the caller passed; `commit_conversion/2` returns the id as a string;
  `request_approved_address/4`, `remove_approved_address/3`, `list_approved_addresses/1` and
  `add_payment_method/2` run the real validators; `test_connection/2` answers the real call's
  three keys (`reachable`, `environment`, `response`).

### Unmeasured, left alone

- `opts[:account]` is added to every private payload except `/v1/account/create`,
  `/v1/account/list` and `/v1/roles`. The vendor's request schemas for `/v1/account/transfer`,
  `/v1/transactions`, `/v1/oauth/revokeByToken`, `/v1/heartbeat` and `/v2/withdraw/...` list no
  `account` field; whether the venue ignores it there is unknown, and a host sharing one
  options list across calls will send it.
- What `timestamp` means on `/v1/orders/history` (the vendor's paging recipe contradicts
  itself). The fake reads it as "on or after".

## [0.2.115] - 2026-10-11

### Fixed

- **`WsDecode` decoded every book row twice per frame.** The snapshot, anchor and delta paths
  ran a `readable_side/1` pass (each price and quantity through `Decimal.parse/1`) and then
  parsed the same rows again to build the levels. Each side is now read once and the result
  checked against what the venue sent (`fully_read?/2`). The refusals are unchanged: a row that
  is not a pair of two readable decimals still refuses the whole side. Pinned by
  `ws_decode_single_pass_test.exs`, which drives eight kinds of damaged row through all four
  paths.
- **A JSON float skipped the exponent bound.** `decimal/1` in `WsDecode` and `Rest` bounded
  strings and `Decimal`s but not floats, so a frame carrying `1.0e300` (the socket decodes with
  plain `Jason.decode/1`) reached a consumer as `1E+300`. It is now unreadable like any other
  out-of-range number. The venue's AsyncAPI types these fields as strings, so this is a guard,
  not a repair of observed traffic.
- **`Environment.websocket_url/2` interpolated `:snapshot` as given.** `"1&x=y"`, `0` or `-2`
  became a query parameter the vendor does not define. It is `-1` or a positive integer, and
  anything else raises `ArgumentError`. `Socket` only ever passes `-1`.
- **`WsChannels.address/2` filled a blank symbol into the template** and answered
  `{:ok, "@bookTicker"}`, an address with no channel behind it. It is
  `{:error, {:invalid_symbol, symbol}}`.

- **`Fake.get_historical_prices/4` ignored `range`.** It returned its one candle at the fixed
  clock whatever the range, where the real call keeps only rows `Rest.within?/2` accepts. It
  now filters with that same function: a range ending before the bar is `{:ok, []}`. A
  `:start` after the fixed clock moves the bar to the first bar boundary at or after `:start`
  (the venue window for narrow widths only reaches the present), and `1w`/`1M` open at
  `:start` itself.
- **`Fake.get_trades/2` ignored `:since`, `:since_tid` and `:limit`.** It now honours them:
  `:since_tid` (exclusive) wins over `:since` (exclusive; a `DateTime`, or a raw epoch read as
  milliseconds from 1e11 up and seconds below, the vendor's "either" with no live
  measurement), and `:limit` keeps the most recent N after broken prints are dropped.
- **`Rest.get_trades/2` sent whatever `:since`, `:since_tid` and `:limit` it was given.**
  `limit: "ten"` was a venue 400 and `since: ~D[...]` raised in `URI.encode_query/1`. It is
  now `{:error, {:invalid_option, key, value}}` before any request, from the new
  `Rest.validate_trade_opts/1`, which the fake calls too. `:limit` of `0` is refused because
  the venue says nothing about what 0 returns.

### Tests

- Every bare `assert_receive` now waits up to 5 s (`assert_receive_timeout` in
  `test_helper.exs`), and the explicit 0.5 s, 1 s and 2 s waits in `feed_test.exs`,
  `fake_test.exs`, `socket_test.exs` and `money_movement_test.exs` were raised to 5 s.

### Unmeasured, left alone

- `Rest.get_historical_prices/4` checks a perpetual's range against the spot `1m` window
  (1440 bars). `/v2/derivatives/candles` documents no window, so the real size is unknown.
  The check errs toward refusing.

## [0.2.114] - 2026-10-11

### Fixed

- **An order id or quote id with a sign was accepted.** `order_id_param/1` (behind
  `cancel_order/3`, `get_order/3` and the fake's copies) and the `commit_conversion/2` quote id
  read `"+5"`, `"-0"` and, for the quote id, `"-5"` through `Integer.parse/1`, and a negative
  integer quote id was sent as is. Both are now digits only: `{:error, {:invalid_order_id, id}}`
  and `{:error, {:invalid_quote_id, id}}` before anything is signed.
- **`place_order/3` raised on, or wrote nothing for, a bad symbol or client order id.** A
  `:symbol` that is an atom or a number raised in `SymbolFormat` in the caller's process and
  `""` put an empty symbol in the order; a `:client_order_id` that is a map, list or atom
  raised in `to_string/1` and `""` was sent as an empty id. They are
  `{:error, {:invalid_symbol, symbol}}` and `{:error, {:invalid_client_order_id, id}}` (an
  integer id is still sent as its digits), from the same `validate_order/1` the fake uses.
  Whether the venue reads an empty `client_order_id` as absent is unmeasured, so it is refused.
- **`list_networks/2` asked for `/v2/network/` or `/v2/networks//assets` on a blank asset or
  network, and sent a non-string one through `to_string/1`.** It is now
  `{:error, {:invalid_asset, asset}}` or `{:error, {:invalid_network, network}}` before
  anything is signed, decided by the new `Private.network_lookup_path/2`, which
  `Fake.list_networks/2` calls too.
- **`refresh_access_token/3` posted a blank `client_id` or `refresh_token`.** It is
  `{:error, :client_id_required}` or `{:error, :refresh_token_required}`. The success body of
  `/auth/token` is documented nowhere in the vendor spec and is still returned unchecked.
- **`coverage/1` and `coverage_by_kind/1` raised `FunctionClauseError` for a `:feed` that is
  `{:global, name}` or `{:via, module, name}`.** The liveness check only had clauses for an
  atom and a pid; it now resolves any `GenServer.server()` through `GenServer.whereis/1`.

- **`Socket.unsubscribe/3` reset a depth stream's anchor, sequence and partial-depth claim
  before the frame was sent.** A send that failed left the stream flowing while the socket
  read its next diff as the absolute anchor. The reset now follows a send that returned `:ok`.
  The test for it holds the connection open instead of racing a closed one.
- **`Socket.subscribe/3` kept the partial-depth claim it took when the send failed**, so a
  different symbol was refused on a channel nothing was subscribed to. A claim this call took
  is released on a failed send; one already held stays.
- **A nonce counter at `2^64 - 1` raised a raw `:atomics` error out of the signing caller.**
  `headers/5` now returns `{:error, :nonce_exhausted}` and `nonce/1` raises an `ArgumentError`
  naming the 64-bit ceiling.

### Unmeasured, left alone

- The `account` field in the signed payload of private GETs, the
  timestamp format for orders and history, and the depth anchor on a resubscribe.

## [0.2.113] - 2026-10-11

### Fixed

- **An order row with a numeric field the venue SENT and this package could not read became a
  `nil` field.** `get_order/3`, `get_orders/2` and `cancel_order/3` turned an unreadable
  `original_amount`, `price`, `stop_price`, `executed_amount`, `avg_execution_price` or
  `timestampms` into `nil`, which reads as "the venue did not say". The row is now
  `{:error, :unexpected_response_shape}` (and refuses a `get_orders/2` page). Absent or `null`
  stays `nil`. `place_order/3` alone keeps the lenient reading: its order is already live, an
  error would read as "nothing was placed", and a retry places a second one.
- **The staking reads did the same for optional fields.** `get_staking_balances/2`
  (`available`, `availableForWithdrawal`, `balanceByProvider`, where an unreadable entry used to
  be silently dropped from the breakdown), `get_staking_history/2` (`amountPaidSoFar`,
  `amountRemaining`, `dateTime`) and `get_staking_rewards/2` (`apyPct`, `numberOfAccruals`,
  `firstAccrualAt`, `lastAccrualAt`) fail the reply on a present, unreadable field.
  `stake/4` and `unstake/4` keep `nil` for theirs: the venue has already accepted the funds.
- **`staking_time/1` read `0` and negative numbers as 1970, and a `Decimal` epoch with a huge
  exponent built a billion-digit integer.** Non-positive epochs are unreadable and the exponent
  is bounded before any arithmetic.
- **`get_notional_balances/3` raised on a non-string currency and requested
  `/v1/notionalbalances/` for a blank one.** Both are `{:error, {:invalid_currency, value}}`
  before anything is signed, and `Fake` refuses them the same way.
- **`revoke_access_token/2` signed a blank token.** It is `{:error, :oauth_token_required}`.
- **A venue number with a huge exponent could stall the process that decoded it.** Every copy
  of `decimal/1` (`Rest`, `Private`, `WsDecode`, `Socket`) refused NaN and Infinity but let
  `"1e999999999"` through, and `Decimal.compare/2`, `Decimal.add/2` and the sort every book goes
  through align exponents by building an integer of that many digits. A finite `Decimal` whose
  exponent is outside -100..100 is now unreadable, as NaN is: a trade or candle carrying one is
  refused, a book level refuses the book, a bookTicker or depth row refuses the frame. A
  `Decimal` handed in directly (bodies are decoded with `floats: :decimals`) is checked too.
- **`get_top_of_book/2` answered `{:ok, %TopOfBook{bid: nil, ask: nil}}` for any JSON object.**
  `TopOfBook` reads a `nil` side as "no resting order", so `{}` or `{"unexpected": true}` was a
  claim about the book the venue never made, while `get_price/2` refused the same body. An
  object naming neither `bid` nor `ask` is now `{:error, :unexpected_response_shape}`. One side
  absent, or stated as `""`, is still `nil`.
- **`get_funding/2` and `next_funding_timestamp/2` dated a zero or negative epoch to 1970.**
  `Rest`'s `epoch_ms/1` accepted any integer; `Private`'s was fixed in 0.2.112 and this copy was
  missed. Non-positive values are now unstated (`nil` in `Funding`, `:unexpected_response_shape`
  for the bare-integer endpoint).
- **`quantization/2` and `get_market_overview/1` turned a field the venue sent but this package
  could not read into `nil`.** Absent (or `null`) stays `nil`, meaning unstated. A field that is
  PRESENT and unreadable (a bad string, `""`, NaN, an absurd exponent, a boolean, an object; for
  `quantization/2` a non-string `status`) is a malformed reply and now answers
  `{:error, :unexpected_response_shape}`; in an overview one such row refuses the whole reply.
- **Amounts handed in as a `Decimal` with a huge exponent were written out in full.**
  `wire_positive/2` (every amount, price and quantity this package signs) checked a `Decimal`
  for NaN and Infinity only, so `Decimal.new("1E+999999999")` reached `Decimal.to_string/2` and
  built a billion-digit string into the signed request. It is now refused as
  `{:error, {:invalid_decimal, field, value}}` like any other unreadable amount.
- **A fill row with no `symbol` took the caller's spelling of the pair.** `get_trade_history/2`
  with `symbol: "btcusd"` returned `Fill.symbol == "btcusd"` for such a row, where every other
  fill (and every other decoder) reports `BTC-USD`. It is canonical now.
- **A conversion between assets that were not strings raised.** `quote_conversion/4` and
  `convert/4` called `String.upcase/1` on `from`/`to` in the caller's process when no `:symbol`
  and `:side` were given. `instant_pair/3` now answers `{:error, {:invalid_asset, value}}`.
- **`refresh_access_token/3` returned a refusal's body as raw bytes.** Since bodies stopped
  being decoded for the money fields (0.2.108) the 400/401/403 body of the OAuth endpoint
  arrived as the JSON string where callers had always received the map
  (`%{"error" => "invalid_grant"}`). It is decoded again; text that is not JSON stays as sent.

### Changed

- **`Fake` now refuses what the real calls refuse, and nothing it could not answer.**
  - `quote_conversion/4` and `convert/4` check the amount (a finite number above zero, through
    `Private.validate_amount/2`) after the direction and before the credential; a string or
    float amount no longer raises inside the fake's arithmetic.
  - `withdraw/5` checks asset, network, destination and amount (`Private.validate_withdrawal/4`)
    after the memo rule and before the credential; `estimate_withdrawal_fee/4` checks the
    destination, asset, network and amount (`Private.validate_fee_estimate/4`);
    `get_deposit_address/3` checks the network (`Private.validate_deposit_network/1`).
  - `request_approved_address/4` refuses a missing label BEFORE the credential, as the real
    call does (it asked for the credential first).
  - `get_funding/2` and `get_contract_stats/2` answer only for a perpetual. Anything else is
    `{:refused, :refused}`, the empty-body 404 measured for an unknown symbol on
    `/v1/fundingamount` (2026-09-06). What the venue says for a real SPOT symbol, and what
    `/v1/riskstats` says for either, was never probed.
  - `get_historical_prices/4` for a perpetual refuses any width but `1m` with
    `{:unsupported_timeframe, width}`, before the range, as `Rest` does.

## [0.2.112] - 2026-10-11

### Fixed

- **`seed_nonce(2^64 - 1)` was accepted and then every `nonce(:incremental)` raised.** The
  counter is a 64-bit cell and the next nonce after its maximum does not fit, so
  `:atomics.compare_exchange/4` raised `ArgumentError` in the signing caller. A seed at the
  maximum is now `{:error, :above_counter_range}`, like any mark that cannot be cleared.
- **Refused subscribes with different venue statuses shared one throttle key.** A `:refusal`
  states no `reason`, so a 429 inside the window of an earlier 400 was counted away. The
  venue's `subscribe_status` (100..599) now keys it; any other value shares one key, so the
  table stays bounded.
- **`transfer_internal/5`, `stake/4` and `unstake/4` signed any amount.** `"abc"`, zero, a
  negative or a `Decimal` NaN went to the venue, and a non-string asset (or, for staking, a
  non-`Decimal` amount) raised in the caller. Both now check the asset is a non-blank string
  and the amount a finite number above zero, in plain notation, before anything is signed:
  `{:error, {:invalid_asset, v}}`, `{:invalid_decimal | :non_positive_amount, :amount, v}`.
  `Private.validate_internal_transfer/2` and `validate_staking_terms/2` are the one
  implementation, and `Fake` calls them after the account names or provider and before the
  credential, as the real calls do.
- **Clearing create, broker create and confirm signed any amount, price or side.** The same
  checks as `place_order/3` now apply (`wire_positive` for amount and price, `buy`/`sell` for
  side) before a trade is offered or executed.
- **A zero or negative epoch read as 1970.** `Private`'s `epoch_ms/1` accepted any integer,
  so a fill with `timestampms: 0` was dated 1970 instead of refused by `required_time/1`, and
  an order's `created_at` likewise. Non-positive values are now unreadable (`nil`).
- **`get_deposit_address/4` could create a second address on a retry.** Every call generates
  a new address and nothing in the request lets the venue tell a retried timeout from a
  second ask, so it now sends once (`post_once/4`).
- **`preview_margin_order/3` signed any amount, price or total spend.** They are now finite
  numbers above zero in plain notation, as in `place_order/3`:
  `{:error, {:invalid_decimal | :non_positive_amount, field, value}}`. A missing required
  one keeps its existing `:amount_required`, `:price_required` and `:total_spend_required`.

### Added

- `Fake`: tests for the order round trip (place, get, cancel on the id `place_order/3`
  issued) and for the three declared-unsupported trading endpoints refusing.

## [0.2.111] - 2026-10-11

### Fixed

- **A subscribe request's ack deadline covered later requests too.** `Socket` armed one
  deadline for the first unanswered subscribe and let every request sent before it fired share
  it, so a request sent 14s after the deadline was armed could be closed 1s after it was sent.
  Each request now arms a deadline of its own (`ack_requests`, oldest first). An answer retires
  the oldest outstanding request, since the venue's answers say only `id: 1`, and a request
  whose frame never went out retires the newest.
- **`Feed.subscribe/3` and `Feed.update_symbols/2` recorded the intent and then reported
  failure.** On a failed connect or send they answered `{:error, _}` but kept the subscriber
  and symbols registered, to be dialled and sent on the next resubscribe tick, so a caller
  that gave up on the symbols received them anyway. An error now means nothing was recorded:
  the subscriber and new symbols are taken back, a failed `update_symbols/2` restores the
  previous set, and symbols whose frame may have landed are queued for a wire unsubscribe.
  `unsubscribe/2` still narrows at once and retries on the tick. Four tests that seeded their
  wanted set through a failing `subscribe/3` now seed it directly.
- **A `to:` that was not a pid or a registered name crashed the shared `Feed`.** `"consumer"`
  or `{:via, ...}` was stored and raised `FunctionClauseError` in `Core.Fanout.resolve/1` on
  the first payload or notice, dropping every other consumer's subscription. `subscribe/3`
  and `subscribe_notices/2` now answer `{:error, {:invalid_subscriber, value}}` in the caller,
  and `Fake` answers the same.
- **A notice per bad frame.** `Feed` forwarded every `:data_quality`, `:refusal` and
  `:degraded` notice `Socket` raised, at the rate of the stream when a field stayed
  malformed. The first per `{kind, reason, symbol}` now goes out at once, the rest within 30s
  are counted, and the next carries `details.suppressed`. The table is capped. Lifecycle
  notices pass untouched.
- `Feed`'s public functions now carry `@doc`.

## [0.2.110] - 2026-10-11

### Fixed

- **`Fake.place_order/3` issued an id its own `get_order/3` and `cancel_order/3` refused**
  (issue #5). Since 0.2.108 those two check the id through `Private.order_id_param/1`, as
  the real adapter does, which accepts only the venue's numeric ids, but the fake still
  issued `"fake-order-1"`, so a place -> get -> cancel round trip failed with
  `{:invalid_order_id, "fake-order-1"}`. It now issues `"1"`. An integer id given to
  `get_order/3` or `cancel_order/3` comes back as the string the real decoder makes of it,
  not as the integer.
- **`Fake.quote_conversion/4` issued a quote id its own `commit_conversion/2` refused.** The
  same defect as issue #5: the commit checks the id through
  `Private.validate_commit_terms/2`, which accepts only the venue's numeric `quoteId`, and
  the fake issued `"fake-gemini-quote-1"`, refused as `:invalid_quote_id`. It now issues `"1"`.

## [0.2.109] - 2026-10-11

### Fixed (public REST precision, depth sequence bookkeeping)

Found by reading `Rest`, `Socket`, `Feed` and `WsDecode` against `docs/reference/gemini/`.

- **Public REST money sent as a JSON number kept only a float's 17 digits.** `Rest` now
  passes `decode_body: false` and `decoded_body/1` decodes with `floats: :decimals`, as
  `Private` does. The vendor's own examples type `tick_size` and `quote_increment`
  (`/v1/symbols/details`), `fundingAmount` (`/v1/fundingamount`), `ratePct` (staking) and
  every candle price as numbers. `rate_pct/1` and `candle_time/1` accept the `Decimal` a
  fractional number now is; a candle time with an absurd exponent is refused rather than
  expanded. **Requires `dp_exchange_core ~> 0.3.65`** (the floor was `0.3.50`, which drops
  `:decode_body`). WebSocket frames are unchanged: the AsyncAPI types every price and size
  `DecimalString`.
- **A `depthUpdate` with no readable `u` erased the symbol's sequence.** It stored `nil`,
  which `depth_gap?/2` reads as "nothing applied yet", so a real gap behind it was never
  announced; a string `u` made the next check raise `ArithmeticError` in the socket process.
  The frame now raises `"undecodable depth update"`, keeps the last good `u`, and still
  marks the symbol anchored. `depth_gap?/2` treats a non-integer last-applied id as a gap.

## [0.2.108] - 2026-10-11

### Fixed (float money, order-id fidelity, withdrawal refusals)

- **Money sent as a JSON number kept only a float's 17 digits.** Private requests now pass
  `decode_body: false` and `decoded_body/1` decodes with `floats: :decimals`, so a fractional
  number (a balance, a fee estimate's `fee`, a staking `accrualTotal`) is a `Decimal` with
  every digit (`1234.567890123456789` used to arrive as `1234.567890123457`); integers stay
  integers. `epoch_ms/1` and `staking_time/1` accept the `Decimal` a fractional epoch now is.
  **Needs the dp_exchange_core release that passes `:decode_body` to Req;** until then Core
  drops the option, Req decodes to floats, and `decoded_body/1` passes the map through.
- **`Fake.cancel_order/3` and `Fake.get_order/3` accepted any id.** They now call the new
  public `Private.order_id_param/1`, in the same order as the real path (id, then
  credentials), so the fake refuses `{:error, {:invalid_order_id, id}}` identically.
- **`withdraw/6` reported a 2xx error body as an accepted withdrawal.** A body with `result`
  of `"error"` / `"failed"`, or an error `reason` / `message` and no `withdrawalId`, is now
  `{:refused, body}`. An unreadable-but-JSON 2xx body (empty object, array) stays accepted
  under the idempotency key that was sent; the reasoning is in `to_withdrawal/3`.

### Fixed (private.ex first half: orders, trades, balances, conversions, withdrawals)

Found by reading `Private` against `docs/reference/gemini/openapi/rest.yaml`.

- **Reversed trades were reported as executions.** `/v1/mytrades` marks a broken trade with
  `break`; the vendor says `full` "should not be accounted for ... as though the transfer of
  fund ... had simply not happened" and `manual` "must be included" for the balance to be
  correct. `get_trade_history/2` read neither, so a fully broken trade came back as an
  ordinary `Fill` and a reconciliation counted money that never moved. `full` is now left
  out, `manual` and absent/`""` are kept, and any other value (including the schema enum's
  undescribed `"trade correct"`) is `{:error, {:unknown_break_type, value}}`. The
  truncation check still counts the rows the venue sent.
- **`cancel_order/3` and `get_order/3` sent the order id as a JSON string.** Both request
  schemas name `order_id` an unsigned 64-bit integer. It is parsed back to the integer and
  an id that is not a whole number in range is `{:error, {:invalid_order_id, id}}` before
  anything is signed. (`Fake` still accepts any id string.)
- **Order, conversion and withdrawal numbers are validated before they reach the wire.**
  `place_order/3`, `quote_conversion/4`, `commit_conversion/2`, `convert/4`, `withdraw/6` and
  `estimate_withdrawal_fee/5` sent whatever the caller held through `to_string/1`: `"abc"`,
  a `Decimal` NaN or Infinity, zero and negative amounts, and floats as `"1.0e-8"`. They are
  now `{:error, {:invalid_decimal, field, value}}`, `{:error, {:non_positive_amount, field,
  value}}` (a commit's `:fee` may be zero and is `{:negative_amount, :fee, value}` below it)
  and always plain notation. `place_order/3` also refuses a `:side` other than buy/sell
  (`{:invalid_side, side}`; it used to send `to_string(side)`), a `:stop_limit` with no
  `:stop_price`, and a `:stop_price` on any other type (`{:unexpected_field, :stop_price}`),
  since the trigger exists only on a stop-limit order. `validate_order/1`, which `Fake`
  shares, enforces the same.
- **A conversion reply with no `side` was decoded as a buy.** `conversion_amounts` treated
  everything that was not literally `"sell"` as a buy, so a sell whose reply omitted `side`
  carried CCY1 amounts under CCY2 labels. The body's `side` wins; the side that was asked for
  stands in when the body is silent; any other value refuses the read
  (`:unexpected_response_shape`).
- **`estimate_withdrawal_fee/5` returned `fee: nil` inside `{:ok, _}`** when the reply had no
  readable `fee`, which a caller deciding affordability reads as "no fee". It is now
  `{:error, :unexpected_response_shape}`; a fee of `0` is still a fee.
- **`get_deposit_address/4` accepted an address on another network.** A reply whose own
  `network` disagrees with the one asked for is `{:error, {:network_mismatch, requested,
  returned}}`. A blank or non-string network (and, for `withdraw/6` and
  `estimate_withdrawal_fee/5`, a blank asset, network or address) is refused before a path with
  an empty segment is signed.
- **`withdraw/6` accepted a blank memo as satisfying `memo_required: true`,** sent `""` as a
  memo, sent an integer tag as a JSON number, and kept a blank `:client_transfer_id` (truthy)
  instead of generating one, so every such withdrawal shared one idempotency key.
- **`get_accounts/2`, `list_networks/2`, `get_fees/2` and `get_trade_volume/2` wrapped or
  passed through unreadable bodies.** `List.wrap/1` turned a JSON `null` into `[]` ("this
  account cannot move anything on that network") and a scalar into a one-row list; `get_fees/2`
  returned a list or string as the fee schedule; `get_trade_volume/2` flattened scalars into
  rows. All are `{:error, :unexpected_response_shape}` now.
- **`get_transfers/2` sent a `DateTime` `:timestamp` as an ISO string** (the filter wants
  milliseconds, so it silently narrowed nothing), and a `nil` option became a `null` field.
  It now converts to milliseconds, drops `nil`, and passes the venue's `network` filter.
- Tests: `test/dp_exchange/gemini/private_audit_test.exs`. `edge_cases_test.exs` and
  `fake_test.exs` now give their `:stop_limit` Fake orders the `:stop_price` the shared
  validation requires.

### Fixed (private.ex second half: wallet, staking, derivatives, margin, accounts, clearing)

- **A clearing `confirm` or `cancel` the venue declines is no longer `{:ok, _}`.** The venue
  answers a refused confirm (`result: "error"`, `reason`, `message`) and a failed cancel
  (`result: "failed"`, `details`) with HTTP 200, and both were returned as `{:ok, body}` —
  including `confirm_clearing_order/4`, which executes a trade. Only `result: "confirmed"` /
  `"ok"` is a success now; any other `result` is `{:refused, body}` (the venue's own fields
  travel), and a 200 naming no `result` is `{:error, :unexpected_response_shape}`. The two
  spec-example tests that pinned the old `{:ok, _}` were rewritten.
- **Reads capped by the venue with no cursor no longer answer a first page as the whole
  history.** `get_staking_history/2` (default 50, max 500), `list_accounts/2` (500),
  `list_clearing_trades/2` (default 100, max 300) and `funding_payment_report/2` (default
  8760 rows) now follow `list_custody_fees/2`'s rule: with no `:limit` / `:rows` a reply as
  full as the cap is `{:error, {:history_truncated, cap}}`, and staking history and clearing
  trades ask for the venue's maximum instead of its smaller default. Passing the limit takes
  one page on purpose.
- **`get_transactions/2` no longer turns a complete history into an error.** The page walk
  stopped only on an absent `continuationToken`; a venue that sends a token on the last page
  too made it fetch an empty page and then fail with `:repeated_continuation_token` (or the
  page cap). An empty page now ends the walk.
- **`request_approved_address/5` refuses a missing label and can send a memo.** `label` is in
  the request's `required` list (`rest.yaml:5702`) and was dropped when `nil`, so the venue's
  refusal was the first the caller heard of it; it is now
  `{:error, {:missing_required_field, :label}}` before any request, and `Fake` refuses the same
  way. `opts[:memo]` (documented for cosmos addresses) is sent when given.
- **`list_funding_payments/2` can be windowed.** The venue answers only the last 24 hours
  unless told otherwise, and there was no way to tell it. `opts[:since]` / `opts[:to]` go out as
  the documented `since` / `to` query parameters, signed with the path as
  `funding_payment_report/2` does. The signing of the query on this path is inferred from that
  sibling and not measured live.
- **`list_clearing_orders/2` and `list_clearing_brokers/2` refuse a half window.** Each
  `*_start` requires its `*_end` (and the reverse) at the venue; one alone is
  `{:error, {:window_needs_both_bounds, :expiration | :submission}}` before a request.
  `list_clearing_trades/2` now converts a `DateTime` `:since_nanos` to nanoseconds.
- **`preview_margin_order/3` refuses a side or type the venue does not list.** A `type` other
  than `market` / `limit` fell into the sized-by-`amount` branch and was previewed as a market
  sell; now `{:error, {:unknown_order_type, type}}` / `{:error, {:unknown_side, side}}`.
- **`get_notional_balances/3` percent-encodes the currency path segment**, as every other
  interpolated segment already does, so it cannot change the signed path.
- **Staking `dateTime` sent as a numeric string** (`TimestampType` allows `"1495127793000"`) was
  read as no time at all; a whole-string integer is now the epoch, as an integer is.

## [0.2.107] - 2026-10-10

### Fixed

- **Documentation contradicted the code in several places, found by an audit against the
  code.** The `DpExchange.Gemini` moduledoc said `Quote.venue_time` is never `nil` and that a
  missing `Date` header returns `{:error, :missing_venue_timestamp}`; `get_price/2` has
  returned the price with `venue_time: nil` since 0.2.30 (`Rest.get_price/2`'s `@doc` also
  still described bid and ask on the `Quote`). The same moduledoc declared
  `supported_order_types: [:limit, :stop_limit]`; `capabilities/0` also declares `:post_only`,
  `:ioc` and `:fok`, and `Private`'s order-type table listed `:post_only` as a
  `time_in_force`, which is refused (`{:unsupported_time_in_force, :post_only}`; it is an
  order type). `usage-rules.md` still headed its candle section "Seven candle widths" and
  omitted `1w` and `1M`. The README's counts were off by one (64 `:experimental` and 24
  `:unsupported`, not 63 and 25), it omitted the opt-in `:trades` stream, and it told
  consumers to pin `~> 0.1.0`, which cannot resolve a `0.2.x` release. No behaviour changed.

## [0.2.106] - 2026-10-10

### Fixed

- **A socket that crashed on connect was redialled at once, forever.** `Feed` redialled
  every crashed socket immediately, so a socket that died on connect (a frame it could not
  survive, a refused handshake) was a connect storm with no delay in it. The first crash in
  a run still redials at once; a crash within 30s of the last waits, doubling from 1s to
  30s.
- **`get_fx_rate/3` raised on an instant that is not a `DateTime`.** A `NaiveDateTime`,
  `Date` or integer raised `FunctionClauseError` in the caller's process. It is now
  `{:error, {:invalid_fx_instant, at}}` via `Private.validate_fx_instant/1`, which `Fake`
  also runs.

- **Streaming calls addressed the production feed under `environment: :sandbox`.** The
  facade's default feed was the literal `Feed`, while REST and the limiter follow the
  environment. With a production tree running, `subscribe/2`, `unsubscribe/2`,
  `update_symbols/2`, `coverage/1`, `coverage_by_kind/1` and `subscribe_notices/1` called with
  `environment: :sandbox` (or from a process on `Config.put_override(:environment, :sandbox)`,
  which `usage-rules.md` promises sends "everything it spawns" to demo) went to the live feed
  while the same process's `get_price/2` went to demo. The default is now
  `DpExchange.Gemini.Supervisor.feed_name/1`, environment-derived like the others; an explicit `:feed` still
  wins.
- **A symbol list that was not a list of strings crashed the shared feed.** `subscribe/2`,
  `unsubscribe/2` and `update_symbols/2` passed whatever they were given into the named `Feed`
  process, where `MapSet.new/1` raised on `subscribe("BTC-USD")` and `Socket.streams/2` raised
  on `[:btc_usd]` or `[nil]`. The raise crashed `Feed`, and its supervisor restarted it from its
  static options: every other consumer's subscription, subscriber and delivery record gone for
  one caller's typo. Refused in the caller now, as `{:error, {:invalid_symbols, offenders}}`,
  with spellings canonicalised and de-duplicated (`Feed.canonical_symbols/1`).
- **`list_instruments/1` detailed one pair twice.** `symbols: ["BTC-USD", "btcusd"]` was
  de-duplicated on the raw strings, so one pair cost two requests and came back as two identical
  instruments. De-duplicated by canonical spelling; a `symbols:` that is not a list of strings
  (`[nil]`) is `{:error, {:invalid_option, :symbols, _}}` rather than a `FunctionClauseError`.
- **`Fake` refused what the real package refuses in a different order, and accepted what it
  refuses.** Each is the same defect, the fake and the real path disagreeing about what is
  checked before a request is signed:
  - the credential was asked for first everywhere, where `Private` refuses a malformed request
    before it signs anything: `place_order/3` (type, price, `:symbol`/`:quantity`/`:side`),
    `cancel_all_orders/2` (`:scope_required`), `get_fx_rate/3` (`:unsupported_fx_pair`),
    `quote_conversion/4`, `convert/4` and `commit_conversion/2` (direction and terms),
    `withdraw/5` (`:memo_required`), `estimate_withdrawal_fee/4` (`:address`),
    `list_approved_addresses/1` (`:network`), `add_payment_method/2` (country),
    `transfer_internal/4` (`:from`/`:to`), `get_staking_rewards/1` (`:since`) and
    `stake/3`/`unstake/3` (`:provider_id`). The validation is now the real functions
    (`Private.validate_order/1`, `cancel_scope/1`, `validate_fx_pair/1`, `instant_pair/3`,
    `validate_commit_terms/2`), not second copies;
  - `list_networks/2` answered the asset direction with no credential ("the public
    direction"); the real call is signed in both directions;
  - `get_historical_prices/4` checked the symbol before the width and range, ran its own copy of
    the window arithmetic a bar away from the real edge, and had no `:invalid_range`. It now
    calls `Rest.validate_history/2`;
  - `commit_conversion/2` took `price: nil` as given and never checked the quote id, and a
    half-given `symbol:`/`side:` pair passed `quote_conversion/4`;
  - a symbol was looked up verbatim, so `get_price("btcusd")`, `"BTCUSD"` and every other
    spelling the real package resolves to `BTC-USD` were refused as unlisted, and
    `subscribe(["BTCUSD"])` upper-cased to a symbol the fake does not carry and delivered
    nothing where the real feed delivers `BTC-USD`;
  - a placed order echoed the request's `order_type`, so `:maker_or_cancel` came back as an
    atom no real order carries and `time_in_force: :ioc` on a limit order came back `:limit`; it
    now reports `:post_only`/`:ioc`/`:fok` as `Private.to_order/1` does, and carries `stop_price`;
  - `rename_account/3` ignored `id` as the account a master key names, and succeeded when
    nothing was to change (`:nothing_to_rename`).

## [0.2.105] - 2026-10-10

### Fixed

- **A market order the account holds was reported as a limit order.** `Private.to_order/1`
  recovered the type from `stop-limit` and the execution options only, so the venue's own
  `"type": "market buy"` (`rest.yaml:1259`), and `market sell` / `exchange market` from the
  type enums, fell through to `:limit`. They now map to `:market`.
- **`get_transfers/2` and `list_custody_fees/2` answered the venue's first page as the whole
  history.** Both endpoints page at 10 by default (50 at most) with no cursor, so a ledger of
  more than 10 rows was silently cut short. With no `:limit_transfers` / `:limit` they now ask
  for 50 and refuse a full page with `{:error, {:history_truncated, 50}}`, as `get_orders/2`
  and `get_trade_history/2` already do for 500. Pass a limit to take one page on purpose.
- **`refresh_access_token/3` was retried by `Core.HttpClient`.** The refresh token is
  single-use, so a refresh that timed out after the venue rotated it, retried with the old
  token, came back `invalid_grant` and the new pair was lost with the response. It is sent
  once now.
- **A `depthUpdate` frame with no `U` vanished.** It could not be sequence-checked and was no
  longer misread as a bookTicker, but fell to the catch-all with no notice, leaving the
  consumer's book missing a diff. It raises the `"undecodable depth update"` `:degraded`
  notice, as a gap does.

## [0.2.104] - 2026-10-10

### Fixed

- **`Private` treated a 404 as a transient error.** `post/4`, `signed_get/3` and
  `signed_get_bytes/3` refused only 400/401/403, so the `404 NotFound` that `rest.yaml`
  documents on order and account endpoints came back as `{:error, {:exchange_error, ...}}`,
  the shape reserved for retryable failures, while `Rest` already refused its own 404s. It is
  now `{:refused, reason}`, decoded by the same `Rest.refusal_reason/1`.
- **A depth snapshot with an unreadable row was delivered with a gap.**
  `WsDecode.to_order_book/3`, `to_order_book_from_depth_update/3` and `Rest.get_order_book/2`
  dropped a row whose price did not parse, kept one whose quantity did not as `{price, nil}`,
  and dropped non-pair rows. They now refuse the whole frame
  (`{:error, :unexpected_response_shape}`), as diffs already did; `Socket` raises its existing
  `:degraded` notice for a streamed snapshot.
- **An undecodable trade frame vanished without a notice.** `Socket` now raises a
  `:data_quality` notice (`"undecodable trade"`) when the symbol or the print cannot be read,
  as it does for depth and bookTicker frames.
- **`get_historical_prices/4` and `get_trades/2` echoed the caller's symbol spelling**, and
  the candle path interpolated the native symbol unescaped. They now return the canonical
  symbol and build the path with `segment/1`, like `get_order_book/2` and `get_price/2`.
- **A perpetual's symbol was mangled on the way back.** `get_price/2`, `get_top_of_book/2`
  and `get_order_book/2` reported `"BTC-GUSD-PERP"` as `"BTCGUSD-PERP"`, which maps to a
  different native symbol. A perpetual now reports the symbol asked, uppercased, since it
  has no canonical form; a spot pair still reports its canonical one.

### Documentation

- `Socket`'s moduledoc and `usage-rules.md` state that a depth sequence gap raises exactly one
  `:degraded` notice and then advances, so the consumer must act on that first notice.

## [0.2.103] - 2026-10-10

### Fixed

- **`Feed`'s call timeout was shorter than its own worst case.** With `:trades` on,
  `update_symbols/2` can send an unsubscribe and a subscribe on each of two socket channels:
  four 5s send windows. The timeout was 15s, set before `:trades` existed, so a slow socket
  exited the caller instead of returning `{:error, :send_timeout}`. It is now 25s.
- **A wire unsubscribe that failed was never retried.** `wanted` narrowed, so nothing reached
  the consumer, but the venue kept streaming the symbol until the next reconnect. The
  periodic resubscribe now retries it, unless the symbol has been wanted again since.
- **`Fake.subscribe/2` consumed failures queued for `get_price/2`**, because it built its
  push through the injected `get_price/2`. It now builds the push directly.
- **`Fake` never pushed a `TopOfBook`**, though the real Feed's default channels deliver one.
  It now pushes one when `:top_of_book` is in `:channels`, the default.
- **`Fake.update_symbols/2` counted an added symbol as covered with nothing pushed.** It now
  pushes for each symbol it adds.
- **`Fake.subscribe_notices/1` sent a `:link_up` the real Feed never sends.** It now only
  registers.

## [0.2.102] - 2026-10-10

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.2.101] - 2026-10-10

### Fixed

- **An unfilled order reported `average_price` as 0.** The venue states `"0.00"`
  (rest.yaml:847,1369). A notional computed from it read a fill at zero. It is now `nil`
  until something executes.
- **An order neither live nor cancelled was `:filled` on any fill.** It is now `:filled` only
  when the whole amount executed, and `:partially_filled` otherwise.
- **`updated_at` repeated the placement time.** The order status body carries one time, and
  repeating it claimed the order had not changed through every fill. It is now `nil`.
- **Order and trade history answered one page of the venue's default 50 as the whole
  history.** Both now ask for the documented maximum of 500. With no `:limit`, a full page
  is `{:error, {:history_truncated, 500}}`, because the vendor's paging recipe contradicts
  itself and has not been probed. Narrow with `:since`, or pass `:limit` for one page.
- **The fake defaulted a missing quantity and side to "1" and `:buy`.** It now refuses each
  by name, as the real path does.

### Reverted

- A placed order whose id the venue did not return readably is `{:ok, %Order{id: nil}}`
  again, not `{:error, :order_id_not_returned}` as in 0.2.99. The venue accepted the order,
  and an error reads as "nothing was placed". Because this venue's `client_order_id` is no
  idempotency key, a caller retrying on it places a second order.

## [0.2.100] - 2026-10-10

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.2.99] - 2026-10-10

### Fixed

- **A depth resubscribe on the same connection decoded the venue's fresh snapshot as a diff.**
  `unsubscribe/3` left the symbol anchored with its old `u`. A depth unsubscribe now forgets
  both, so the snapshot after the resubscribe that the vendor prescribes for a gap re-anchors
  the book.
- **A replayed depth frame was applied and moved the sequence back.** A frame whose `u` is at
  or before the last applied one is now dropped.
- **A delta row with an unreadable price was dropped, and one with an unreadable quantity kept
  as `nil`.** On a diff both are silent gaps. The frame is now unreadable and reported as one,
  which means discard and resubscribe.
- **A failed subscribe send closed a healthy connection 15 s later.** The ack expectation was
  counted before the send and never withdrawn. It is now withdrawn when the frame does not go
  out. Unsubscribe requests use their own id, so their answers no longer clear a pending
  subscribe's deadline.
- **`place_order/3` raised `KeyError` for a missing `:symbol`, `:quantity` or `:side`.** It now
  returns `{:error, {:missing_field, key}}`. A placed order whose id the venue did not return
  readably is `{:error, :order_id_not_returned}`, not `{:ok, %Order{id: nil}}`.
- **A top-of-book side the venue stated and this package could not read became `nil`**, which
  `TopOfBook` reads as "no resting order". REST now refuses the book. The stream sends a
  `:data_quality` notice and still delivers the last trade. A depth frame missing its `U` is no
  longer read as a bookTicker.
- **The candle pre-flight ignored the bar in progress**, so a `:start` up to one bar past the
  real edge came back short. The oldest bar is now computed from the current bar's open. A
  `:start` or `:end` that is not a `DateTime` is refused instead of raising.
- **Path segments were interpolated raw.** A symbol, network or ticker carrying `/` or `?`
  changed the path, signed requests included. Each segment is now percent-encoded.
  `list_instruments(symbols: "BTC-USD")` returns `{:error, {:invalid_option, :symbols, _}}`
  instead of raising.
- **`Feed` held symbols as the caller spelled them.** `subscribe(["BTCUSD"])` subscribed on
  the wire and then dropped every frame as unwanted. Symbols are now held canonical.
- **A venue that accepted the upgrade and closed at once was reconnected with no delay.**
  `attempt_number` restarts at 1 after every connect. Consecutive sessions shorter than 5 s
  now count toward the backoff.

### Documentation

- `Rest`'s moduledoc and `usage-rules.md` said REST `Quote.venue_time` is never `nil`. It is
  `nil` when the `Date` header is absent or unreadable, which has been the case since 0.2.30.

## [0.2.98] - 2026-10-08

### Added

- **`list_instruments/1`: each symbol's trading status** (issue #4). `/v1/symbols` keeps
  closed symbols, and so does `/v1/pricefeed`, which lists all 347. On 2026-10-08 `efilfil`
  was in both, and only its details said `"status":"closed"`. So `get_symbols/1` handed a
  consumer EFIL-FIL as a live pair for two months. Status comes from
  `/v1/symbols/details/{symbol}`: `open` → `:tradable`, `closed` → `:delisted`,
  `post_only`/`limit_only` → `:tradable`, `cancel_only` and anything unrecognised →
  `:unknown`. That is one request per symbol, because the venue has no bulk endpoint, so
  each request waits for its limiter slot, and `symbols:` details only the pairs you name.
  A symbol whose details cannot be read fails the whole call. It left `@not_ported`. The
  fake implements it.

## [0.2.97] - 2026-10-05

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.2.96] - 2026-10-03

### Fixed

- **The fake's history window is counted back from now, as the real adapter's is.** It
  was counted back from a fixed date. So the fake's `{:range_unavailable, …}` boundary
  drifted a day per day against the real one, and a `start:` the real adapter refuses came
  back as candles from the fake once the calendar moved far enough. `FakeParityTest`
  caught it on 2026-10-03.

## [0.2.95] - 2026-10-02

### Fixed

- **Requires dp_exchange_core `~> 0.3.50`**, the first release whose `Quote` has the
  `volume_window` field this package now sets. The old floor admitted core releases
  without it, and a consumer resolving one would fail to compile. Locks 0.3.51, which also
  stops a blocking request being metered twice: a feed pacing itself with
  `rate_limit_blocking: true` had been running at half its declared ceiling.

## [0.2.94] - 2026-10-02

### Changed

- **`get_price/2`'s volume now says it is a rolling 24-hour total**
  (`volume_window: :rolling_24h`, dp_exchange_core 0.3.50, dp-exchange-core issue #42).
  The ticker documents it as "the 24 hour volume on the exchange". Per-interval volume
  comes from the `:trades` stream.

### Fixed

- **The fake's streamed `Quote` no longer carries a volume the real stream never sends.**
  The real `bookTicker` quote has `volume: nil`, with the venue's volume arriving as
  `Trade.quantity`. The fake reused `get_price/2`'s struct, 24-hour total included.

## [0.2.93] - 2026-10-02

### Fixed

- **A connection that answers pings but not subscribe requests is now detected and
  reconnected.** On 2026-10-02 the venue closed the socket with `1012 "Server shutting
  down"`. The reconnect succeeded and the resubscribe went out, but for three minutes 90% of
  the subscribed pairs delivered nothing while the connection kept answering pings, so the
  liveness check saw a healthy link and only the host noticed. The socket now gives each
  subscribe request 15 seconds to be answered. Measured the same day on production and
  sandbox, the venue answers every subscribe, repeats included, within about 550ms. If any is
  still unanswered at the deadline, it raises a `:degraded` notice with
  `details.reason: :subscribe_unanswered` and reconnects. Quiet market data alone never
  triggers it.

## [0.2.92] - 2026-10-01

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.2.91] - 2026-09-29

### Added

- **A streamable `:trades` kind** (dp-exchange-core issue #39). Start the feed with
  `channels: [:quotes, :top_of_book, :trades]` and it also subscribes each symbol's `@trade`
  stream, delivering every execution as a `Core.Types.Trade`: price, quantity, taker side, the
  venue's trade id and time. `:quotes` reports only last-trade price changes (since 0.2.85), so
  a run of trades at one price produced nothing, and thin pairs went near-silent. The default
  is unchanged (`[:quotes, :top_of_book]`), and an unknown kind or an empty list raises at
  start. `:trades` is kept across symbol changes, resubscribes, reconnects and socket
  recovery. `coverage_by_kind/1` now always carries a `:trades` key, as it does for every
  declared kind. `Fake.subscribe/2` takes the same `channels:`. Declared from the vendor's
  AsyncAPI, not measured live.

## [0.2.90] - 2026-09-29

### Fixed

- **`opts[:account]` now reaches every account-level private call**, not only
  `place_order/3` and `rename_account/2` (dp-exchange-core issue #38). A master-scoped API
  key must name the subaccount on each account-level request, and without it the venue
  answers `MissingAccounts`. On a master key, balances, trades, transfers, orders, staking
  and the rest had no way to send it. It is added where every private request is signed, so a
  later endpoint cannot miss it. An explicit `"account"` a function already sends wins, and
  the group-level calls (`/v1/account/create`, `/v1/account/list`, `/v1/roles`) never get it.
- `Fake`: a credential with `key_scope: :master` refuses an account-level call without
  `account:` as `{:refused, {:unknown_reason, "MissingAccounts"}}`, the shape the real path
  returns.

## [0.2.89] - 2026-09-29

### Added

- `nonce_mode: {:incremental_ns, scale: k}`, `k` from 1 to 12, for an incremental key whose
  mark was set above 64 bits, typically by a client used before this package
  (dp-exchange-core issue #37). It sends `max(now_ns, previous + 1) * 10^k` as a decimal
  string. It is the nanosecond counter unchanged, times a power of ten the host declares for
  that key. It advances with the clock, needs no seed and survives restarts, so it is not the
  runtime escalation this package refuses. A refused nonce leaves the key's mark where it
  was, so declare the smallest `k` that works and go up one at a time. An accepted nonce
  holds the key at that scale permanently. Under it, `{:nonce_mark_out_of_reach, message}`
  means "declare a larger scale".

### Changed

- `{:nonce_mark_out_of_reach, _}` under `:incremental_ns` is no longer documented as proof
  that a key must be rotated. It means no 64-bit nonce reaches the mark, which a key whose
  mark was set by larger integers can still pass with a declared scale.

## [0.2.88] - 2026-09-29

### Added

- `nonce_mode: :incremental_ns` for an incremental key whose stored mark is above epoch
  microseconds, which `:incremental_us` cannot reach (dp-exchange-core issue #36). It sends
  `max(now_ns, previous + 1)` from its own node-wide counter: ~1.79e18 now, below `2^64`
  until about 2554, re-anchored at boot, nothing seeded or persisted, one-way per key.
  Under it, a "has not increased" refusal is `{:nonce_mark_out_of_reach, message}` as under
  `:incremental_us`, and there it is conclusive: no 64-bit nonce reaches the mark, so the key
  must be rotated.

## [0.2.87] - 2026-09-29

### Added

- `nonce_mode: :incremental_us` for an incremental API key whose stored mark is above epoch
  milliseconds, which neither `:time_based` nor `:incremental` can reach (dp-exchange-core
  issue #34). It sends `max(now_us, previous + 1)` from its own node-wide counter: above
  any millisecond-scale mark, re-anchored on every boot, so a host needs no seed and nothing
  persisted. It is a separate mode because moving a key onto it is one-way: once the venue
  accepts a microsecond nonce, a millisecond client of that key is locked out.
- Under `:incremental_us`, a venue "has not increased" refusal is
  `{:refused, {:nonce_mark_out_of_reach, message}}` instead of `{:invalid_nonce, message}`.
  This package cannot send a larger nonce, so the key must be rotated by a person; the
  distinct shape lets a host stop retrying and alert. Other modes keep the existing shape.

### Fixed

- An unrecognised `:nonce_mode` is refused with `{:error, {:unsupported_nonce_mode, mode}}`
  before anything is signed. It raised `FunctionClauseError` in the caller's process.

## [0.2.86] - 2026-09-29

### Fixed

Found by spec-example tests that drive the vendor's own documented examples through each
call.

- `get_margin_account/2` requires and sends `symbol`, which the endpoint requires
  (`rest.yaml:2255-2257`). It sent an empty body.
- A cancelled order that filled in part is `:cancelled`, with the fill in
  `filled_quantity`. It was `:filled`, which says the whole quantity traded. The vendor's
  own `cancelledOrder` example is a 75% fill.
- A stop-limit order reported as `"stop-limit"`, the spelling in the vendor's own response
  example, is `:stop_limit`. Only the schema's `"exchange stop limit"` was recognised, so
  such orders decoded as plain `:limit`.

### Added

- Spec-example tests: every REST endpoint and WebSocket frame this package uses, driven with
  the vendor's documented examples (or cited schema-built instances), with request shapes
  checked against the spec. Fixtures and their source lines are under
  `test/fixtures/spec_examples/`.

## [0.2.85] - 2026-09-29

### Fixed

Checked against the vendor's WebSocket AsyncAPI (`websocket.yaml` 0.10.7), fetched 2026-09-29
and now committed at `docs/reference/gemini/asyncapi/websocket.yaml`.

- The last-trade `Quote` from `@bookTicker` has `venue_time: nil`, and is sent only when the
  last trade price changes. It was stamped with the book update's time and re-sent on every
  tick, so an old trade arrived as a fresh quote. `Fake`'s streamed quote matches.
- Depth-diff sequence checks are per symbol and reset on reconnect. One key for the whole
  connection compared one symbol's `U` with another's `u`, raising false gap notices and
  able to hide real ones.
- A socket started with `channels: [:depth]` (or `:depth_fast`) sets the venue's `snapshot`
  connection parameter, and delivers the first `depthUpdate` per symbol as a full
  `OrderBook` and the rest as `OrderBookDelta`. A diff stream previously had no base to apply to.
- A partial-depth snapshot (`@depth5/10/20`) is attributed to the one symbol its connection
  carries, since the frame names none. A second symbol on the same connection is refused
  with `{:error, {:partial_depth_symbol_conflict, symbol}}`, and a frame that cannot be
  attributed raises a notice. Such frames were dropped in silence because the code
  required an `s` the frame does not have.

## [0.2.84] - 2026-09-29

### Fixed

Checked against the vendor's `rest.yaml`, fetched 2026-09-29 and now committed at
`docs/reference/gemini/openapi/rest.yaml`.

- `get_staking_history/2` sends `since`/`until` as ISO datetimes and decodes the documented
  `[{providerId, transactions: [...]}]` nesting. Any non-empty history was refused before.
- `get_staking_rewards/2` sends its window as ISO datetimes and requires `:since`, which the
  endpoint requires (`{:error, {:missing_option, :since}}`).
- `funding_payment_report/2` is a POST, the only verb the endpoint defines.
- `get_fx_rate/3` is signed. The endpoint requires authentication and the Auditor role, and
  it was sent unauthenticated, so it could not succeed.
- `list_payment_methods/2` decodes the documented `{balances, banks}` reply, tagging each row
  with `"kind"`. The whole envelope came back as one row.
- `commit_conversion/2` sends `quoteId` as an integer and requires `:fee`, which must match
  the quote. It defaulted the fee to `"0"`, which no quote with a fee matches.
- A sell conversion no longer reports the sold asset's quantity as the amount received;
  `to_amount` is `nil`, because the venue states no proceeds figure for a sell.
- `get_order_book/2` sets `venue_time` to `nil`. It was built from a per-level `timestamp`
  the vendor documents as a dummy value not to be used.
- Staking balances carry `balanceByProvider`; stake and unstake results carry the call's own
  type and the unstake's `requestInitiated` time.
- `hold` is computed when balances arrive as JSON numbers, as documented.
- `get_account_margin/2` requires `:symbol`, which the endpoint requires.
  `get_trade_history/2` no longer refuses a call without `:symbol`, which the endpoint allows.
- `get_funding/2` reads `amount`, and `fundingAmount` where the reply uses the example's name.
- `transfer_internal/5` sends a `clientTransferId`, and is still sent once.

## [0.2.83] - 2026-09-29

### Fixed

- `get_transactions/2` sent its filters under names the endpoint does not use and read its
  reply in the wrong shape, checked against the vendor's `rest.yaml` on 2026-09-29. `:since`
  went out as `timestamp` in milliseconds and is now `timestamp_nanos` in nanoseconds;
  `:limit` went out as `limit_transactions` and is now `limit`. The reply is `{"results":
  [...], "continuationToken": ...}`, not a bare array. Without `:limit` the call now follows
  `continuationToken` to the end, at up to 300 rows a page and at most 50 pages
  (`{:error, {:too_many_pages, 50}}`), instead of returning the first 100 rows as the whole
  history. A token the venue echoes back is `{:error, :repeated_continuation_token}`. With
  `:limit` it returns one page.
- `get_staking_rewards/2` decodes the documented reply, an object keyed by provider and then
  currency whose `ratePeriods` each carry their own `apyPct`, `accrualTotal`,
  `numberOfAccruals` and accrual window. It read a flat array with fields the endpoint does
  not send, so it could not produce a reward from the real reply. It now returns one
  `StakingReward` per rate period. ISO 8601 accrual times are parsed; they read as `nil`
  before.
- Every endpoint documented as a bare JSON array (orders, order history, trades, staking
  balances and history, notional balances, custody fees, funding payments and their report,
  account list, trade volume, public trades) refuses a body that is not an array. `List.wrap/1`
  turned `null` into `{:ok, []}` and an object into a one-row list of the wrong thing. The
  three clearing list calls refuse a reply missing their `orders`/`results` key, which read
  as empty.

## [0.2.82] - 2026-09-29

### Fixed

- A reply whose list cannot be found is now `{:error, :unexpected_response_shape}`, not an
  empty list. `get_positions/2` answered `{:ok, []}`, "no positions", for a reply whose
  `openPositions` was not a list, and `list_payment_methods/2`, `list_approved_addresses/2`,
  `get_margin_rates/2`, `list_fee_promos/1` and `cancel_all_orders/2`'s id lists did the
  same. A wrapper holding `null` is still empty.
- `get_staking_rates/1` refuses a reply in which the body, a provider's entry or an asset's
  row is not an object. Such a provider was skipped and such a row became a rate with every
  number `nil`, so a caller chose among what could be read, believing it was everything.
- A WebSocket depth snapshot whose `bids` or `asks` is missing or not a list is no longer
  delivered as a book with an empty side. `WsDecode.to_order_book/3` now returns
  `{:error, :unexpected_response_shape}` for it.
- A depth diff that cannot be decoded now raises a `:degraded` notice, as a sequence gap
  does. It was dropped in silence while the sequence advanced past it, so the next frame
  showed no gap and the subscriber's book was wrong from then on.
- Locked `dp_exchange_core` 0.3.48.

## [0.2.81] - 2026-09-29

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.2.80] - 2026-09-28

### Fixed

- A retried private request is signed again, with a fresh nonce. Every retry replayed the
  first attempt's nonce, which the venue refuses because nonces must increase, so a retry
  could never succeed. Headers are now a function `Core.HttpClient` calls per attempt;
  non-idempotent writes are still sent once through `post_once`. Requires
  `dp_exchange_core` 0.3.46.

## [0.2.79] - 2026-09-28

### Fixed

- **Creating the nonce counter no longer stalls concurrent signers for seconds.** The first
  creation was serialised with `:global.trans/2` retrying forever, and `:global` backs off
  between retries with random sleeps that grow to 8 s. Measured 2026-09-28: 10 to 100
  concurrent first callers took 0.2 to 1.2 s with the machine idle, and more than 10 s
  under load, where a test timed out. Only one caller now takes the lock, on this node
  only. The others poll the stored counter every millisecond. The same 10 to 100 callers
  take about 2 to 22 ms, and all still receive the one counter.

## [0.2.78] - 2026-09-28

### Fixed

- **The fake upper-cases subscribed symbols, as the real facade has since the previous
  release.** `Fake.subscribe/2`, `unsubscribe/2` and `update_symbols/2` took symbols exactly
  as given. So a `btc-usd` subscription delivered nothing against the fake while the real
  package delivered `BTC-USD`, and a consumer's tier-1 tests certified silence where the
  venue delivers.

## [0.2.77] - 2026-09-28

### Fixed

- **A lower-case symbol subscribes under its canonical form again.** `subscribe/2`,
  `unsubscribe/2` and `update_symbols/2` now upper-case their symbols. The previous release
  made `Feed` drop a payload for a symbol it does not want. The venue delivers the
  canonical upper-case symbol, so a `btc-usd` subscription received nothing, where before
  it had received data. Measured 2026-09-28: `update_symbols(["btc-usd"])`, then a
  `BTC-USD` quote, and `coverage/1` was `%{}`. Case is the only difference normalised.

## [0.2.76] - 2026-09-28

### Fixed

- **A frame arriving after `unsubscribe/2` is no longer delivered or counted.** A venue
  keeps sending for a moment after an unsubscribe. Those frames used to reach the
  subscribers who had just asked to stop, and they re-entered delivery tracking, which
  `unsubscribe/2` had just pruned. A streaming route has no staleness window, so one late
  frame left `coverage/1` answering `:stream` for an unsubscribed symbol indefinitely.
  `Feed` now drops a payload whose symbol it no longer wants.

## [0.2.75] - 2026-09-28

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.2.74] - 2026-09-28

### Added

- **`config :dp_exchange_gemini, websocket_url: ...` overrides the endpoint a socket dials
  when no `:url` is passed.** The default is still the venue. It exists because this
  package's tier-1 test suite had been opening live connections to the venue on every run
  (measured 2026-09-27), from tests that never meant to reach it. `config/test.exs` now
  points it at loopback, and the suite opens no connection off the machine. It also works
  for a proxy. See `DpExchange.Gemini.Socket`.

## [0.2.73] - 2026-09-28

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.2.72] - 2026-09-28

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.2.71] - 2026-09-28

### Changed

- **`decimal` may now resolve to 3.x** (`~> 2.0 or ~> 3.0`), alongside `dp_exchange_core`
  0.3.41, which widened the same way. Decimal 3.0 makes the mitigations for
  CVE-2026-32686 the default, so an input such as `1e1000000000` is rejected rather than
  materialised. This package's full suite, its REST mutation fuzz and its socket frame
  fuzz were run on 3.1.1 first, with numbers of more than 34 digits added to the fuzz
  values, since 3.x refuses to parse those. All pass with no raise and no hang.

## [0.2.70] - 2026-09-27

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.2.69] - 2026-09-27

### Fixed

- **A streaming facade call answers instead of exiting the caller's process.**
  `subscribe/2`, `unsubscribe/2`, `update_symbols/2`, `subscribe_notices/1`, `coverage/1`
  and `coverage_by_kind/1` called into `Feed` with a bare `GenServer.call/3`, which exits
  the caller when no `Feed` is running (`:noproc`) or when one is too busy to answer in
  its call budget (`:timeout`). Every one of these callbacks is specified to return a
  value. Measured 2026-09-27: with no Feed started, four of them exited :noproc here. They now answer `{:error, :feed_not_started}` (`:ok` for `unsubscribe/2`),
  `{:error, :feed_timeout}`, or `{:error, {:feed_exited, reason}}`, and the coverage calls
  answer an empty map.

## [0.2.68] - 2026-09-27

### Fixed

- **A failed frame send answers `{:error, {:send_exit, reason}}` with the reason alone.**
  `send_frame/3` exits with `{reason, {module, :call, [pid, frame]}}`, and the whole tuple,
  frame included, was logged and returned, although this module's own comment named
  `{:send_exit, :noproc}`. This venue's frames carry no credential today, but the same
  shape leaked a signed JWT in `dp_exchange_coinbase`, so the frame is dropped here too.

## [0.2.67] - 2026-09-27

### Security

- **The WebSocket now verifies the venue's TLS certificate.** websockex defaults to
  `insecure: true`, which is `verify: :verify_none`, and this package passed no TLS
  options. So its `wss://` connection accepted any certificate, from anyone able to sit
  on the network path, who then received everything sent after the upgrade, credentials
  included. Measured 2026-09-27: against a local TLS server with a certificate from a CA
  nothing trusts, the handshake completed and the upgrade request went out. The socket
  now defaults `:ssl_options` to `verify: :verify_peer`, the operating system's trust
  store (`:public_key.cacerts_get/0`) and HTTPS hostname matching. A caller may pass its
  own `:ssl_options`. This venue's live endpoints (`ws.gemini.com`, `ws.sandbox.gemini.com`) were checked the same day
  and verify under these options. HTTP requests were never affected, because Mint
  verifies by default.

## [0.2.66] - 2026-09-27

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.2.65] - 2026-09-27

### Fixed

- **`paxgusd` and `usdgusd` were read as `PAX-GUSD` and `USD-GUSD`.** The symbol mapping
  splits a separatorless native by matching the longest known quote suffix, so `GUSD`
  won over `USD` for these two real listings, whose bases are PAXG and USDG. PAXG/USD data
  was labelled with a pair that does not exist, and every number in it was right. The
  2026-09-27 live `/v1/symbols` list was checked split by split against the bases its own
  unambiguous listings name: 157 of 335 spot symbols have more than one split, and these
  two were the only wrong ones. Both now map correctly. The list is committed at
  `docs/reference/gemini/symbols-2026-09-27.json`, and a test re-runs the same check
  against it, so a refreshed snapshot catches a new mis-split by name.

## [0.2.64] - 2026-09-27

### Fixed

- **The WebSocket opening handshake now has a deadline: `socket_connect_timeout` plus
  `socket_recv_timeout`.** websockex bounds each `recv` of the HTTP upgrade response
  separately, and every chunk restarts that timer. So a peer that trickled the response
  held a start open indefinitely, which blocked the caller of `start_link/1` and queued
  every other consumer's call behind it. It could do the same to a reconnect, where the
  socket delivered nothing and its silence check could not run. Measured 2026-09-27
  against a local server sending one byte every 200 ms: still connecting at 12 s. The
  attempt now ends at the deadline with `%WebSockex.ConnError{original: :timeout}`, the
  error a timed-out `recv` already produced.
- **A malformed WebSocket close frame no longer crashes the socket.** websockex 0.5.1
  raised `CaseClauseError` on a close frame with an invalid status code, before
  `handle_disconnect/2` could run. `dp_exchange_webull` found this live, and its fix is now
  here as well. The frame now disconnects and reconnects like any other close.
- Both fixes come from `DpExchange.Gemini.Vendor.WebSockex`, a private patched fork of
  websockex 0.5.1's process loop, carried from `dp_exchange_webull`. The `websockex`
  dependency is pinned `== 0.5.1`, up from `~> 0.4`, because the fork calls that
  release's internals.


## [0.2.63] - 2026-09-27

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.2.62] - 2026-09-27

### Fixed

- **A conversion quote with an extreme `maxAgeMs` no longer stalls the caller.**
  `quote_conversion/4` and `commit_conversion/2` passed `maxAgeMs` straight to
  `DateTime.add/3`. That function computes a date for any offset, and a mutation fuzz
  (2026-09-27) found that a value of 10^27 left the call running with no answer.
  A window outside 0 to one hour now gives `expires_at: nil`. The venue documents about
  60 seconds; the one-hour bound is chosen, not measured. `Conversion.expired?/2` already
  reports `nil` as unknown, not as still valid.

### Fixed

- **A REST response carrying a value of the wrong type no longer raises in the caller's
  process.** A mutation fuzz (2026-09-27) replaced every nested value of real response
  bodies with the wrong shape (`nil`, `true`, `[]`, `[%{}]`, a map, a string, out-of-range
  numbers), one value at a time, across 41 endpoints. 232 of those mutations raised. Now
  each gets an answer that follows its endpoint's existing policy:
  - These are refused with `{:error, :unexpected_response_shape}`:
    - a row that is not an object in balances, fills, the public tape or approved
      addresses;
    - a balances body that is not a list;
    - a symbol-details or fee-estimate body that is not an object;
    - an order-book side that is present but is not a list.
  - Order ids and trade ids are no longer passed to `to_string/1`. On an order, an absent
    or unreadable id is now `nil`; `to_string(nil)` used to turn an absent one into `""`.
    A symbol that is not a string is also `nil`. On a fill, an `order_id` that is not an
    id is refused.
  - A pricefeed row that names no pair is skipped. An order-book level that is not an
    object is dropped, the same way an unreadable price already was.
  - `cancel_all_orders/2` refuses a result when any cancelled or rejected entry is not an
    id. It no longer raises, and it no longer reports `""`.
- **`withdraw/6` no longer reports an accepted withdrawal as failed.** A 2xx with an
  unreadable body, or with no readable `withdrawalId`, used to be an error or a raise. A
  caller retrying after that, without `opts[:client_transfer_id]`, would generate a new key
  and send the funds a second time. Now the result is `{:ok, %Withdrawal{status: :pending}}`
  carrying the `clientTransferId` this request sent. The venue documents that key as the
  idempotent reference for this withdrawal.

## [0.2.61] - 2026-09-27

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.2.60] - 2026-09-26

### Fixed

- **Four ways a malformed stream frame crashed the socket, or invented a symbol.** Found by
  mutating every value of real frames into wrong shapes:
  - Three handlers read the symbol as `message["s"] || ""`, so a trade, book or delta the
    venue sent without `s` was delivered for the symbol `""`. That value passes every
    `nil` check and names nothing. Such a frame is now dropped.
  - A non-string `s` raised in `SymbolFormat`.
  - A trade id that was a map or list raised in `to_string/1`. It is now `nil`.
  - An event time outside `DateTime`'s range raised in `from_unix!/2`, and zero or a
    negative dated the event to 1970. It is now refused.

  A raise in `handle_frame/2` drops the connection. Break-verified: all four new tests fail
  on the previous code.

## [0.2.59] - 2026-09-26

### Fixed

- **A flaky test: `SideBySideTest` intermittently failed with `{:already_started, pid}`.**
  Both of its trees use the default global names, and its `on_exit` stopped them with
  `Process.exit(pid, :shutdown)`, which only sends the signal. The next test could start
  before the old supervisor had unregistered, measured at 2 of 6 `mix test --cover` runs.
  It now starts both trees with `start_supervised!/1`, which stops each and waits before
  the next test. 8 of 8 runs clean afterwards. Test-only; no library change.

## [0.2.58] - 2026-09-26

### Fixed

- **`get_fx_rate/3` labelled a rate with the time asked for when the venue gave none.**
  `Core.Types.FxRate` says `:as_of` is the instant "echoed by the venue" and that "a rate
  without it is a number with no time attached, which is not a rate". `Rest` fell back to
  the requested instant when `asOf` was absent, although its own comment said the venue may
  answer for a nearby moment. It also dated a non-positive `asOf` to 1970, and raised in the
  caller's process on one outside `DateTime`'s range. A missing or unreadable `asOf` is now
  `{:error, :missing_venue_timestamp}`. **Behaviour change**: a caller that received a rate
  with no `asOf` now receives that error. The test that pinned the fallback is replaced.
  Break-verified: both new tests fail on the previous code.

## [0.2.57] - 2026-09-26

### Fixed

- **A `Date` header in any zone was read as UTC.** Both HTTP-date parsers (`Rest` and
  `Private`) split off the header's zone and discarded it, although their comment called
  the parse strict. So `Fri, 28 Aug 2026 17:00:01 PST` became 17:00 UTC, eight hours from
  the instant it names, with nothing to show it. The zone must now be the literal `GMT`,
  as RFC 7231 requires, and anything else is unreadable. The public path leaves
  `venue_time` `nil`, as it already did for an absent header, and a private call fails
  with `:missing_venue_timestamp`. Break-verified: both new tests fail on the previous
  code.

## [0.2.56] - 2026-09-25

### Fixed

- **A half-open connection stayed "connected" indefinitely.** A network path that dies
  without either end being told leaves the socket open until TCP notices, which for a
  subscribed socket that rarely sends can take as long as the OS allows. It delivers
  nothing meanwhile and is never reconnected. The venue documents no heartbeat, so each
  connection now pings every 30s (RFC 6455 requires a pong). A frame or a pong counts as
  being heard from, and after 90s with neither the socket raises a `:degraded` notice
  (`:silent_connection`) and closes, taking the ordinary reconnect path. Break-verified:
  three of the four new tests fail on the previous code.

## [0.2.55] - 2026-09-25

### Fixed

- **`get_trades/2` returned the tape newest first, as the venue sends it, and
  `get_trade_history/2` returned the venue's order.** Both are now oldest first by
  `:timestamp`, keeping the venue's order for equal timestamps, as `Core.Venue` now
  documents. Break-verified: the new test fails on the previous code.

## [0.2.54] - 2026-09-25

### Fixed

- **Under OAuth, a retried internal transfer or clearing order took effect twice.** `post/4`
  signs once and `Core.HttpClient` re-sends the same signed request after a transport
  error. Under API-key auth the repeat is refused for its nonce (no second transfer, but a
  success reported as a failure). Under OAuth there is no nonce, so the repeat moved the
  funds, or made the offer, a second time. `transfer_internal/5`,
  `create_clearing_order/3` and `create_broker_clearing_order/3` now use `post_once/4`.
  `commit_conversion/2` sends the quote's own id, which the venue executes once, and is
  unchanged. Break-verified: all three new tests fail on the previous code.

## [0.2.53] - 2026-09-24

### Documentation

- **`usage-rules.md` said nothing about ordinary reconnects.** It now says a reconnect
  resends `wanted` at once, and that `Feed.subscribe/3`, `unsubscribe/2` and
  `update_symbols/2` answer `:ok` without touching a reconnecting socket and send on
  reconnect, as shipped in 0.2.51 and 0.2.52.

## [0.2.52] - 2026-09-24

### Fixed

- **Sends to a reconnecting socket blocked `Feed` for 5s each.** `Socket` sleeps its
  backoff and answers no `send_frame/2` while it reconnects, so each timer tick and each
  consumer `subscribe/3`, `unsubscribe/2` or `update_symbols/2` during an outage blocked
  `Feed` for the full window and came back `:send_timeout`. The tick also raised a
  "resubscribe failed" notice for a socket that was only reconnecting. `Feed` now sets
  `link_down?` on the socket's `:link_down`, clears it on `:reconnected`, and sends nothing
  in between. `wanted` stays current and a reconnect re-issues all of it. Break-verified:
  the new test fails on the previous code.

## [0.2.51] - 2026-09-24

### Fixed

- **A reconnect left the feed silent for up to a minute.** WebSockex reconnects `Socket` in
  place, with no subscriptions, and `Feed` only resubscribed on its 60s timer. `Socket` now
  reports each re-connect to `Feed` (`{:dp_exchange, :gemini, :reconnected, pid}`, the first
  connect excluded because `Feed` subscribes on that one itself), and `Feed` resubscribes
  at once without re-arming the timer. The timer stays as the net for a lost report.
  Break-verified: the new socket and feed tests fail on the previous code.

## [0.2.50] - 2026-09-24

### Fixed

- **Seven endpoints raised on a response of the wrong shape.** The decoders read
  `body["field"]`, and `Access` on a LIST raises `ArgumentError`: `get_top_of_book/2`,
  `get_funding/2`, `get_contract_stats/2` and `get_deposit_address/3` all raised on `[]`. They
  iterate rows, and iterating `null` raises while iterating an object walks key/value pairs
  into a row decoder: `get_symbols/1`, `get_market_overview/1` and `get_historical_prices/4`.
  `Rest.object/1` and `Rest.list/1` now check the shape and refuse with
  `:unexpected_response_shape`, the atom this module already used for the same condition.

- **`get_transfers/2` returned an object as a transfer.** It used `List.wrap/1`; the vendor's
  OpenAPI document gives the 200 as `type: array` of `V2Transfer`, never an object, so any
  object is now refused. `list_networks/2` keeps `List.wrap/1` deliberately — its documented
  200 is a single `NetworkAssets` object, which is one row honestly.

  Found by feeding every active facade callback a set of plausible-but-wrong bodies — `[]`,
  `null`, `{}`, an object whose list fields are all `null`, and `{"data": {}}` — and
  flagging any call that raised, or that answered with a wrapper as a row or a record with
  no identity. `Core.Venue`'s error discipline is that a facade answers and never raises in
  the caller's process. `response_shape_test.exs` pins each body that used to fail, driven
  through the facade, red against the previous code.

## [0.2.49] - 2026-09-24

### Fixed

- **A wrapper came back as a row.** `payment_rows/1` and `Rest.promo_rows/1` each end in a
  clause that wraps any map as one row, and it caught the wrapper itself when its list was
  `null`: measured, `list_payment_methods/2` answered `{:ok, [%{"methods" => nil}]}` and
  `list_fee_promos/1` answered `{:ok, [%{"symbols" => nil}]}`. The wrapper key, when present,
  now decides the shape whatever it holds, and both answer `{:ok, []}`. The same defect
  `dp_exchange_webull`'s `rows/1` had, found the same day.

## [0.2.48] - 2026-09-23

### Fixed

- **Three money-moving calls sent amounts in scientific notation.** `withdraw/6`,
  `transfer_internal/5` and the conversion execute built `"amount"`/`"quantity"`/`"price"`
  with `to_string/1`, which on a `Decimal` goes through `String.Chars` and so the scientific
  format. Measured on the wire: a one-satoshi quantity went out as **`"1E-8"`** and 1,500,000
  as **`"1.5E+6"`**. `place_order/3` in this same module already sent through
  `decimal_string/1` for exactly this reason; these three were the ones an earlier sweep
  missed. All now send full notation.

- **`commit_conversion/2` sent `"quantity": ""` and `"price": ""` for a forwarded `nil`.**
  Its required-option guard was `Keyword.has_key?/2`, which is `true` for `price: nil`, so a
  caller forwarding options its own caller never set passed it and `to_string(nil)` put empty
  strings into a signed `/v1/instant/execute` — measured on the wire. The function's own
  comment promises "a missing one is an error rather than a value invented here", and an empty
  string is an invented value. Presence is now judged by the value, blank strings included,
  and nothing is sent.

  Tests assert both on the wire, red against the previous code.

## [0.2.47] - 2026-09-23

### Fixed

- **A forwarded `nil` option was used as the value instead of meaning "not set".** This
  family forwards `opts` unchanged through every layer, so an option a caller's own caller
  never set arrives as `key: nil`, and `Keyword.get/3` substitutes its default only for an
  ABSENT key. `Core.Config.opt/3` exists for exactly this; these call sites predated it and
  now use it.

  The one that mattered most was **`:to`**, and its two halves failed in opposite
  directions. The real `Feed` put `nil` in its subscriber set, and `Core.Fanout.deliver/4`
  resolves `nil` the way it resolves any name nothing answers to — nobody — so
  `subscribe/2` answered `:ok` and **data never arrived**. The fake called `send(nil, _)`,
  which raises. A consumer's tier-1 tests could not have shown them the real behaviour even
  by accident: the fake crashed where the venue went quiet.

  `:depth` on the order book, and the fake's `:client_transfer_id` — which, `nil`, gave a
  fake withdrawal an id of `nil` where the real package always generates one — are
  converted for the same reason.

  **`:name` was deliberately left alone.** There `nil` is not "unset" — it is OTP's own way
  to say "do not register this process", and this package's test support starts unnamed
  feeds with it. The first pass converted it too and several test files went red at once,
  which is how that was found; it is recorded so it is not tried again. `:credentials` is
  unchanged as well, since `nil` and `%{}` already end in the same `missing_credentials`
  refusal.

  Each changed call site is tested red-before, green-after: `forwarded_nil_test.exs` drives
  `Feed.subscribe/3` and `subscribe_notices/2` against a probe standing in for the feed
  process, so what is measured is exactly the client-side resolution that changed. Core's
  conformance suite gains assertion 27 for the fake half.

## [0.2.46] - 2026-09-23

### Fixed

- **Two writes that create durable artifacts were retried with nothing the venue could
  dedupe on.** `Core.HttpClient` retries a timeout or a 5xx three times by default, and
  `post_once/4` exists in this module precisely because a retried write is only safe when
  the venue can tell the second attempt from the first. Two calls were on the wrong side of
  that test:

  * **`add_payment_method/3`** — the body is the caller's own map, opaque here, so there is
    nothing this module could offer as a key. Adding a bank account twice is not a retry, it
    is a second payment method, and this API does not remove one.
  * **`create_account/3`** — the account name is the only candidate key, and this package has
    no evidence the venue rejects a duplicate. A second subaccount is an artifact only an
    Administrator can clear up.

  Both now use `post_once/4`. A caller whose call times out re-issues it deliberately, which
  is the right way round.

  **`request_approved_address/4` deliberately still retries**, and that is asserted rather
  than left implicit: the thing being created IS the key — one address on one network — so
  re-sending asks for the same allowlist entry rather than a second one. A rule flattened
  onto every write would cost callers their retries on requests that are perfectly safe to
  repeat, so the test breaks in that direction too.

## [0.2.45] - 2026-09-23

### Added

- **`seed_nonce/1` — a bounded way back for an incremental key whose mark is out of reach**
  (issue #2). A key whose stored high-water mark sits above epoch milliseconds cannot be
  satisfied by `nonce/1` in either mode: `:time_based` emits seconds and `:incremental`
  emits milliseconds, and both are below the mark, so every request returns `InvalidNonce`.
  The reporter measured both modes back to back on one key, restarting the node between them.

  The host sets the counter **once**, to a value it chooses and can record.
  `nonce(:incremental)` is unchanged afterwards — `max(now_ms, previous + 1)`, advancing by
  exactly one per call — so the property this module calls the one worth preserving,
  structurally incapable of running a key's mark away, holds before and after. That is the
  whole distinction the reporter drew and it is the right one: a seed is bounded and
  auditable; repeated escalation by a scale factor is what consumes a key's space, and this
  module still will not do that on its own.

  It refuses to lower the counter (`{:error, :below_current}`), so a seed cannot rewind under
  a concurrent caller, and it reports `{:error, :above_counter_range}` for a value beyond
  `2^64 - 1` rather than raising — the counter is one unsigned 64-bit `:atomics` cell, so a
  mark beyond it is out of reach of a seed too, and **that key must be rotated**.

  On the facade, not only on `Auth`, because `Auth` is internal and a host has no other way
  in. The moduledoc also gained the plain statement the reporter asked for as their fallback:
  the guidance and the reachable range were in different paragraphs, and a reader could
  conclude `:incremental` would help when it cannot.

- **`Private.get_fees/2` takes `opts[:symbol]`** — the route fee promotions moved to. See
  below.

### Fixed

- **`script/check_endpoint_inventory.sh` word-split its own diff output.**
  `printf '      %s\n' $removed` was unquoted, and this venue's entries are `METHOD /path`,
  so a vanished `GET /v1/feepromos` was reported as two entries — `GET` and `/v1/feepromos`
  — as though the verb itself had disappeared from the venue. An entry containing a glob
  character would have been expanded against the filesystem too. A checker whose entire
  output is a diff has to render that diff exactly as it found it.

### Documentation

- **`GET /v1/feepromos` vanished from the vendor's specification**, found 2026-09-21. On this
  venue absence is the announcement — it removes things with no changelog entry.

  **The capability moved rather than disappeared, and that was checked rather than assumed.**
  The current `rest.yaml` gives the authenticated `/v1/notionalvolume` an optional `symbol`,
  in the vendor's own words "The symbol to get fee promotions or specific fee schedule rates
  for", with a worked example named `withSymbol` summarised "Request with symbol parameter
  for fee promotions". So it went from a public path to a signed one, and
  `Private.get_fees/2` now sends that parameter.

  `Rest.list_fee_promos/1` is **kept**, and still `:experimental`. A path removed from a
  document is not a refusal the venue made — `Core.Capabilities` is explicit that
  `:unsupported` "would claim a refusal the venue never made" — and this repository cannot
  probe the live endpoint to find out which it is, because tier 2 never runs on a schedule.
  Its `@doc` now carries the warning and points at the replacement.

  Read from the specification, not probed: this repository holds no Gemini credentials.

## [0.2.44] - 2026-09-15

### Fixed

- **`Fake.subscribe/2` replaced the live subscription instead of adding to it.** It was the
  identical line `update_symbols/2` carries — the two callbacks were byte-for-byte the same
  function — so a second `subscribe/2` silently dropped whatever the first had subscribed.

  The real facade unions (`wanted: MapSet.union(state.wanted, MapSet.new(symbols))` in
  `Feed`), and so does every other venue package in this family. A consumer's tier-1 tests
  against this fake therefore certified the opposite of what the venue does: subscribe twice,
  keep one symbol here and both there. That is precisely the "differently capable" divergence
  a fake exists not to have.

  `c:DpExchange.Core.Venue.subscribe/2`'s own doc does not state which it is, and it does not
  need to — the contract settles it by shape. `c:DpExchange.Core.Venue.update_symbols/2` exists to "change a live
  subscription's symbol set" and `c:DpExchange.Core.Venue.unsubscribe/2` to stop delivery for named symbols; neither
  has any purpose if `subscribe/2` already replaces, since a caller would just subscribe the
  new list. Two callbacks the contract distinguishes, implemented as one function, is the tell.

  Found by asking all five fakes the same three questions in order — subscribe, subscribe
  again, unsubscribe, replace — and four of the five answered differently from the fifth.
  Core's conformance suite gains assertion 26 so the next venue cannot reintroduce it.

## [0.2.43] - 2026-09-15

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.2.42] - 2026-09-15

### Fixed

- **The fake's order book was one level a side, which made the conformance suite's ordering
  assertion incapable of failing on this package.** `Core.AdapterContract`'s assertion 25
  checks that bids come back highest-first and asks lowest-first. It ran here, reached
  `Fake.get_order_book/2`, compared a one-element list to itself and passed — as it would
  have for any content whatsoever, because a list of one is sorted under every comparator.

  Measured by breaking it on purpose: adding a second, deliberately misordered level took the
  suite from 48 tests / 0 failures to 48 tests / 1 failure. The assertion was never broken.
  It had nothing to work on.

  The fake now carries a three-level ladder each way, with tests in this package pinning both
  the depth and the ordering next to the fixture they constrain. Core refuses a book this
  thin as of the same day, so the two say the same thing from both ends.

  The test that pinned `bids: [{price, size}]` — one level, exactly — was part of why the
  fixture stayed one level deep, and now asserts the shape across every level instead.

- **Concurrent first callers of the incremental nonce counter were handed different
  counters, and so the same nonces.** `ensure_counter/0` created an `:atomics` ref, stored
  it, and then re-read the key — which converges only if every racing `put` lands before the
  first caller's re-read. `:persistent_term.put/2` is one of the slowest operations on the
  VM (it copies the literal area and scans every process), so the window to lose is the
  whole duration of a global scan.

  Measured rather than assumed, because "narrow" was the assumption: forty processes calling
  into an absent counter received **up to 39 distinct counters**, and forty concurrent
  `nonce(:incremental)` calls produced **7 distinct nonces**. Under incremental validation
  that is thirty-three requests the venue rejects as replays, from a package whose signing is
  otherwise correct. Creation is now serialised with `:global.trans/2` and every caller
  receives the winner's ref; the steady-state path is still a bare `:persistent_term.get/2`,
  so nothing is paid once the counter exists.

  The test that was meant to cover this asserted monotonicity across processes — the right
  property — but opened with `ensure_counter/0`, which establishes the counter and removes
  the race before measuring it. It proved the `compare_exchange/4` loop, which was never the
  broken part. `auth_nonce_race_test.exs` enters cold.

- **An empty or blank `api_key`, `api_secret` or OAuth `access_token` was signed with rather
  than refused.** `is_binary/1` was the whole gate and `""` satisfies it. HMAC-SHA384 over an
  empty key is a perfectly good HMAC, so nothing local failed: the request went out and came
  back refused for a reason naming signatures, sending the reader to the signing code — which
  is correct — instead of to the credential, which was never set. That is the outcome this
  module's own `@doc` says it refuses ("Never a partially-signed request"). Reachable by
  the commonest misconfiguration there is: a `.env` line reading `NAME=` with nothing after
  it. `System.get_env/1` returns `""` for that, not `nil`, so every `nil`-shaped guard
  upstream passes it through intact. Blank is now trimmed and treated as absent, which is the
  answer `{:missing_credentials, _}` already existed to give. Two venues in this family were
  already safe from this, and both by accident rather than by check — their credential
  formats are structured (base64 key material, a trimmed token), so the blank failed a format
  test rather than a presence test. The fields that are opaque strings had nothing to fail.
  A non-binary credential also no longer crashes the caller. The `:api_key` head carried no
  `is_binary/1` on either field, so a number or a `nil` matched it and died inside
  `:crypto.mac/4` — in the caller's process, naming crypto. It is the same condition as an
  absent field and now gets the same answer.

## [0.2.41] - 2026-09-14

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.2.40] - 2026-09-14

### Fixed

- **An order price or size could go onto the wire in scientific notation.**
  `Decimal.to_string/1` defaults to `:scientific`, and `to_string/1` on a `%Decimal{}`
  reaches that same default through `String.Chars` — so a value carrying an exponent was
  serialised as `"1.5E+2"` or `"1E-8"`. That is not a number this venue reads, and a
  different order if it read one at all.

  **An exponent is not exotic.** `Decimal.normalize/1` — the ordinary way to strip trailing
  zeros — turns `150.00` into `1.5E+2`, and anything below a millionth carries one by
  construction: `Decimal.new("0.00000001")` is `1E-8`. A caller normalising a price before
  placing an order is doing something entirely reasonable.

  Every money field now goes through a helper that asks for `:normal` explicitly, and the
  generic map-building helpers refuse a `%Decimal{}` before it can reach `String.Chars` at
  all — so a money field added to a payload later cannot reintroduce it.

  This was found in four of the five venue packages at once. Each of them already said
  `:normal` *somewhere* — in a conversion helper, a withdrawal amount, an option parameter —
  and none of them had said it on the order path, which is the one that spends money.

- **A timed-out order, conversion or staking write was retried, and could happen twice.**
  Those calls went through the shared `post/4`, which forwards `:retry_attempts` into
  `Core.HttpClient` — and that retries anything that is not a 4xx, including a timeout and a
  connection reset. Those are exactly the failures where the venue may have **received and
  acted on** the request, so a retried `/v1/order/new` places a second order, a retried
  `/v1/wrap/...` converts twice, and a retried `/v1/staking/stake` stakes twice.

  Retrying is only safe where the venue can tell the second attempt from the first. Gemini
  accepts `client_order_id` on `/v1/order/new`, but this repository has no evidence it is an
  idempotency key, and the wrap and staking endpoints take no such field at all. Those calls
  are now sent exactly once, through a `post_once/4` that drops `:retry_attempts` so a
  caller forwarding its own opts cannot re-enable it.

  **`withdraw/6` deliberately still retries.** It always sends a `clientTransferId`,
  generated when the caller gives none — the existing test "an idempotency key is ALWAYS
  sent, even when the caller gives none" pins exactly that — so the venue answers a repeat
  with the original transfer. That is the distinction: not "is it a write" but "can the
  venue tell the second attempt from the first". Reads are unchanged and still retry.

## [0.2.39] - 2026-09-14

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.2.38] - 2026-09-14

### Fixed

- **`convert/4` returned a `Conversion` with `id: nil` on every single call.** It read the
  identifier from `quoteId`, which is what the quote-and-commit endpoints send. The one-step
  wrap endpoint that `convert/4` actually posts to names it `orderId` and sends no `quoteId`
  at all — so the field came back `nil` every time, on a field `Conversion` marks required.
  The test covering that path asserted on `status` and `expires_at` and never on the id, so
  it passed throughout. Both spellings are read now.

- **More required fields the contract says cannot be `nil`.** Nothing here calls a type's
  `new/1` — every struct is built literally — so `@enforce_keys` never runs on venue data and
  each guard is hand-written.

  * `withdraw/6` built a `Withdrawal` with an unguarded id. A withdrawal with no id is a
    transfer the caller cannot look up, reference, or reconcile — and the money has left.
  * `to_conversion/5` left `from_asset` and `to_asset` unguarded. They fall back to the body
    only when the caller did not name them, which `convert/4` does — so a body without
    `totalSpendCurrency` produced a conversion naming neither side of itself.
  * `get_staking_balances/2` and `get_staking_rewards/2` both carried
    `String.upcase(row["currency"] || "")` — the same `""` substitution fixed in
    `to_staking_transaction/1` last release. **That line appeared in three functions and only
    one was fixed.** `""` is not a weaker answer: it passes every `nil` check a consumer
    might write while naming no asset at all. Their `staked` and `amount` were unguarded too.

  And two more fallback clauses hand-built the placeholder those guards exist to prevent —
  `%StakingBalance{asset: "", staked: nil}` and `%StakingReward{asset: "", amount: nil}` —
  for any row that was not a map. Both answer `{:error, :unexpected_response_shape}` now.

- **Three money-surface types could come back with the fields their own contract says cannot
  be `nil`.** Nothing in this package calls a type's `new/1` — every struct is built
  literally, as everywhere in this family — so the `@enforce_keys` check never runs on venue
  data and each guard has to be written out by hand. These were not.

  * `get_deposit_address/4` built a `DepositAddress` with `address: body["address"]`. An
    address is the entire content of that call, and a `nil` there is not a weaker answer: it
    is one a caller can present to a person as somewhere to send funds.
  * `list_approved_addresses/2` built an `ApprovedAddress` with `address: row["address"]`. An
    allowlist entry with no address is the one shape that type must not take — a caller
    checking whether a withdrawal destination is approved would be comparing against nothing.
  * `get_staking_history/2`, `stake/4` and `unstake/4` built a `StakingTransaction` with
    `id`, `asset` and `amount` all unguarded. `asset` had the sharper version:
    `String.upcase(row["currency"] || "")` answered `""` for an absent currency, which passes
    every `nil` check a consumer might write while naming no asset at all — the same
    substitution this module already records for `to_string(nil)` on `order_id`.

  And a fallback clause hand-built exactly the struct those guards exist to prevent —
  `id: nil, type: :other, asset: "", amount: nil` — for any row that was not a map. That is
  not a degraded record, it is a placeholder wearing the shape of one; it answers
  `{:error, :unexpected_response_shape}` now.

  An unreadable row refuses the whole page rather than being dropped from it, the rule
  `to_fills/2` in this same module already states: a list with an entry silently missing
  reconciles to a smaller number and looks complete.

## [0.2.37] - 2026-09-14

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.2.36] - 2026-09-14

### Fixed

- **A venue timestamp outside the epoch range raised out of the decoder, and zero quietly
  became 1970.** The time helpers used `DateTime.from_unix!/2`, which handles neither case.

  **Out of range RAISES.** A venue moving a field from seconds to milliseconds, or from
  milliseconds to microseconds, is ordinary drift — and the value it sends is `invalid Unix
  time`, thrown out of the read rather than returned by it, where the function's own contract
  already offers `{:error, :missing_venue_timestamp}`.

  **Zero and negative do NOT raise.** They become 1970 and earlier, which is worse, because
  the result is a perfectly valid `DateTime` a caller cannot tell from the venue's own
  instant — and `0` is a common venue sentinel for "unknown". This package had already ruled
  that out in as many words for level timestamps ("an unreadable level timestamp does not
  become the epoch"); the rule now holds wherever an epoch is converted.

  Both answer `{:error, :missing_venue_timestamp}`. Tests cover each, and there were none for
  either path before.

- **A fill timestamp that merely started with digits was read as those digits.**
  `Private`'s `epoch_ms/1` took `{integer, _rest}` from `Integer.parse/1`, so `"2026-09-14"`
  became `~U[1970-01-01 00:00:02.026Z]` and `"1787936147.5"` became `~U[1970-01-21
  16:38:56.147Z]`. Both are real `DateTime`s, which is the whole problem — a caller cannot
  tell one from the venue's own instant, and 1970 is not obviously wrong to code that only
  checks for `nil`.

  It defeated the guard written to stop exactly this. `required_time/1` refuses with
  `{:unparseable_venue_timestamp, value}` when `epoch_ms/1` answers `nil`, and for those
  inputs it never did — so a `Fill`, an execution record a consumer reconciles against,
  carried a 1970 stamp instead of the read being refused.

  `Rest` had already been fixed for the identical defect on bar times, with a test saying "a
  bar opened 1 January 1970, sorted to the front of the series, every price in it real — the
  family's named failure exactly". `Private` was never swept. It is now, and the matching
  tests are in place.

## [0.2.35] - 2026-09-13

### Changed

- **`get_top_of_book/2` and `get_trades/2` were never called through the facade.**
  `gemini_delegation_test.exs` exists to prove "that calling the facade actually reaches the
  code the declaration describes", and these two market-data reads were not among the ones it
  reached — every assertion about them went straight to `Rest`.

  Both thread `with_limiter/1` exactly as the covered reads do, so a delegate wired to the
  wrong `Rest` function compiles, type-checks, and then answers with a different type
  entirely. Both wrong-delegate swaps were performed on purpose and both now fail.

  No delegation was wrong. Found by reading which lines of `DpExchange.Gemini` the suite
  never executes, with the `def ... \\ []` head artifact filtered out.

  `quantization/1` remains uncovered and is the same case as `dp_exchange_coinbase`'s: the
  contract callback takes no options, so it passes `with_limiter([])` and cannot be handed a
  plug. Testing it means a live call, which tier 1 forbids, or a new facade arity, which
  `usage-rules/adapter.md` reserves for a deliberate Core change.

  Coverage 91.55% to 91.68%.

## [0.2.34] - 2026-09-13

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.2.33] - 2026-09-13

_No consumer-facing changes. Internal or packaging work only — recorded so every published version has a heading, because an absent one cannot be told apart from one the release pipeline dropped._

## [0.2.32] - 2026-09-13

### Fixed

- **`get_order_book/2` returned the venue's row order, and carried `{nil, _}` levels.** The
  REST arm of the fix `WsDecode.to_order_book/3` got in 0.2.29 — fixing the streamed book and
  leaving this one is the "fix applied where it was found rather than where it applies" this
  family keeps paying for: same package, same type, a different module.

  `Core.Types.OrderBook` makes the ordering part of the contract — *"a caller reading
  `hd(bids)` as the best bid is reading it correctly"* — and `@type level ::
  {Decimal.t(), Decimal.t()}` has no `nil` in it. A level whose price cannot be read is now
  dropped; one with a readable price and no size keeps a `nil` size, which is a real shape.

- **`usage-rules.md` said `Quote.venue_time` is never `nil` here and called a `nil` branch
  "dead code".** That stopped being true in 0.2.30, when `get_price/2` stopped discarding a
  real traded price over a missing `Date` header — and the documentation did not follow. A
  consumer taking that advice had a latent crash. It now says the opposite, and says that
  nothing is ever substituted into the field.

  `get_order_book/2` is documented as the genuine exception rather than "the same": its
  `venue_time` comes from the per-level timestamps the venue puts on every level, so a book in
  which not one can be read is a response this package is misreading rather than a venue
  declining to state a time. **That refusal is deliberately kept** — the sweep that relaxed
  the header-derived times on three venues reached this function and stopped, and
  `defensive_branches_test.exs`'s "an unreadable level timestamp does not become the epoch"
  carries the incident behind it.

### Changed

- `usage-rules.md` now states the book ordering guarantee, that a streamed delta is
  deliberately unsorted, and that a flat position row is dropped rather than returned with no
  side — the consumer-visible half of 0.2.31, which shipped without it.

## [0.2.31] - 2026-09-13

### Changed

- **A flat position row is dropped rather than reported with no side.** `get_positions/2`
  built a `%Position{side: nil}` for a zero quantity, on the reasoning that "a quantity of
  exactly zero has no side, and guessing one would invent a direction the venue did not
  state". That reasoning is right and is not what changed — `:long` for a flat row would
  still be a direction nobody stated.

  What changed is that the question is moot once the row is not built, and the old answer was
  a value with no meaning in the contract: `Core.Types.Position` enforces `:side` and types it
  `:long | :short` with no `nil` in it, so `side: nil` was reachable only because this decoder
  builds the struct literally and never calls `new/1`.

  `Position.from_signed_quantity/1` states the resolution — *"a zero-quantity position should
  generally not be built at all: a closed position is not an open one"* — and the venue agrees
  with it: the list is called `openPositions`, and a zero row in it is not open.

  Dropping rather than widening the contract is the **opposite** call from the one
  `Core.Types.Trade` got the same day, and the difference is where the `nil` comes from. A
  `nil` trade id is a fact the venue states about a print that really happened; a `nil`
  position side is an artifact of a row that should not exist. Legalising it would also let a
  genuine decode bug arrive looking like "flat".

  **A quantity that could not be READ is still a refusal**, and that distinction is the one
  this must not blur: one is a decode failure, the other a fact about the account. A test now
  holds both halves.

## [0.2.29] - 2026-09-13

### Fixed

- **A streamed order-book snapshot came back in the venue's row order, so `hd(bids)` was not
  the best bid.** `Core.Types.OrderBook` makes this part of the contract in as many words:
  *"The ordering is part of the contract, not a convenience: a caller reading `hd(bids)` as
  the best bid is reading it correctly, and a venue package that returns venue-order without
  re-sorting has broken the contract even though every value in it is true."*

  `WsDecode.to_order_book/3` passed the venue's rows straight through. A consumer pricing
  against the top of the book got whatever row the venue happened to send first — a wrong
  best bid made entirely of real numbers, which is the failure this family exists to refuse.
  `dp_exchange_coinbase` was the only package in the family already sorting; the sort here
  matches its `sorted/2`, including `{:desc, Decimal}` rather than term order, because
  `Decimal` structs do not compare correctly as plain terms.

  **The delta path is deliberately NOT sorted**, and now has a test saying so.
  `Core.Types.OrderBookDelta` requires the opposite of its neighbour — its entries "arrive in
  the venue's own order", and sorting them "would either drop the venue's ordering or invent
  one that was never sent". The two decoders shared one level parser, so a change that sorted
  both would have satisfied every other test in the suite.

- **A book level whose price could not be read was carried as `{nil, _}`.**
  `@type level :: {Decimal.t(), Decimal.t()}` has no `nil` in it, and `hd(bids)` landing on
  one hands a consumer a best bid of `nil`. `dp_exchange_schwab` and `dp_exchange_webull`
  both filter these out of their own book decoders with `not is_nil(price)`; this copy was
  the one that did not. Such a level is now dropped.

  A `nil` **quantity** is still kept: a level stating a price but no size is a real shape
  rather than an unreadable one, and on the delta path an absent or zero quantity is
  load-bearing — it is how the venue says a level ceased to exist.

## [0.2.28] - 2026-09-13

### Fixed

- **`get_price/2` refused a quote when the `Date` header was absent or unreadable.** Same
  defect as the `bookTicker` fix above, on the other transport and in the same module I had
  cited as the correct precedent for it. `get_top_of_book/2` reads the **identical**
  `/v1/pubticker` response through `header_time_or_nil/1` and has always tolerated the
  absence, so two calls against one payload disagreed about whether it was usable.

  `Core.Types.Quote` enforces `[:symbol, :price, :observed_at, :provider]`. An HTTP header
  the venue did not send is not a reason to discard a guarded traded price.

  The guarantee is unchanged: an unstated venue time is `nil`, never this package's clock,
  and `volume.timestamp` — which stamps the 24-hour window rather than the quote — is still
  never reached for. The tests now assert that directly rather than inferring it from an
  `{:error, _}`.

  `Private.get_balances/2` still fails closed, and that is the contract deciding:
  `Core.Types.Balance` lists `:timestamp` in `@enforce_keys` **and** in `@required_non_nil`,
  so a holding this package cannot place in time is genuinely not one it can report.

## [0.2.27] - 2026-09-13

### Fixed

- **A `bookTicker` frame without an event time delivered nothing at all — not the book, and
  not the last trade either.** `WsDecode.to_top_of_book/3` opened with
  `with {:ok, venue_time} <- nanosecond_time(frame["E"])`, so an absent or unreadable `E`
  returned `{:error, :missing_venue_timestamp}`. `Socket` swallowed that silently, and
  because `deliver_last_trade/4` sat inside the success branch, the `c` last-trade `Quote`
  went with it. One absent optional field silenced both kinds the channel carries.

  This was wrong against the contract whatever the venue sends. `Core.Types.TopOfBook`
  enforces `[:symbol, :observed_at, :provider]` and nothing more; its moduledoc says
  `venue_time` "is `nil` where the venue publishes none", and that `observed_at` — always
  present — is "a different, honest fact, and giving it its own field is what keeps it from
  being mistaken for one". Freshness was always stateable; it simply was not stated in the
  venue's own field, which is the one thing nobody was proposing to do.

  The test pinning the old behaviour defended it as "refusing to substitute means dropping
  the frame". Refusing to substitute is right, and this was not that — writing our clock into
  `venue_time` would be the substitution, and emitting `nil` there is its opposite. Two things
  show the rule was a local anomaly rather than a principle: this package's **own REST arm**
  reads the time through `Rest.header_time_or_nil/1` and emits `nil` when the header is
  absent, so the same venue and the same type already answered the opposite way on the other
  transport; and `TopOfBook`'s moduledoc names another venue in this family whose BBO
  publishes no time at all, which the rule would have made unrepresentable.

  How much this cost depends on what the venue actually sends, and this repository's own
  reference is the reason to think it cost everything: the frame captured 2026-08-28 in
  `docs/reference/gemini/demo-environment.md` is `{"s","b","a","c"}` with no `E`, and
  `websocket-api-replacement.md` describes the channel as publishing "best bid, best ask and
  last trade price directly". Every fixture in the test suite supplied an `E`, so nothing
  here could catch it.

  `Trade` and `OrderBookDelta` still require `E`, and that is not an inconsistency: both list
  `:timestamp` in `@enforce_keys` and type it non-nullable, so a print or a diff this package
  cannot place in time is genuinely not one it can report. `TopOfBook` does not enforce it.
  The answers differ because the contracts differ.

## [0.2.26] - 2026-09-12

### Fixed

- **A position row the venue did not attribute to an instrument was reported as a position.**
  `Core.Types.Position` enforces `:symbol` and its `new/1` refuses a `nil` there, but this
  decoder builds the struct literally — as every decoder in this family does — so that check
  never ran and the symbol came through by key. A position naming no instrument cannot be
  sized, closed or reconciled by anyone: it is not a weaker claim about what is held, it is
  not a claim at all, and it sat in a list of real positions looking like one.

  One unattributable row now refuses the whole reply rather than being dropped. A position
  list with an entry silently missing reads as "you hold none of that instrument", which is a
  different and more dangerous claim than "this response could not be read".

- **A reconnect-timing test failed under load while the behaviour was correct.** It asserted
  the attempt-1 path returns in under 500ms, which is stricter than the claim needs — the
  claim is "no backoff was applied", and the smallest backoff is a full second, so any time
  under one proves it. Measured against that boundary now. Same shape as the rate-limiter
  bucket race and `Core.PollingFeed`'s poll-interval waits: a timing assertion that holds
  when the machine is quiet and inverts when it is not.

## [0.2.25] - 2026-09-12

### Fixed

- **The two arms of `Trade` each had the half the other was missing.**

  `Rest.to_trade/2` guarded `price` and `quantity` and built the id with `to_string/1` —
  and `to_string(nil)` is `""`, so a row with no `tid` produced `id: ""`, a value that passes
  every `nil` check a consumer might write while identifying no print at all. `Private.to_fill/2`
  carried the identical substitution and was fixed first; this is the same mistake in the
  sibling decoder, which is why it is worth recording twice.

  `WsDecode.to_trade/2` had the id right — `to_string_or_nil/1`, which keeps an absent id
  detectable — and guarded neither `price` nor `quantity`. Both are enforced by
  `Core.Types.Trade` and both went through bare `decimal/1`, which answers `nil` for an
  absent, empty, unparseable, NaN or Infinity value. A trade reporting an unstated size at an
  unstated price still sits in the tape looking like a print that happened.

  Each file now has both halves, and each behaviour is asserted in the module that already
  had it right so it cannot be lost the next time one is copied from the other.

## [0.2.24] - 2026-09-12

### Fixed

- **A fill could be returned with no order id, no side, no quantity, no price and no time.**
  `to_fill/2` built `%Core.Types.Fill{}` literally and guarded none of them. `Fill`'s `new/1`
  refuses a `nil` in `:order_id`, `:symbol`, `:side`, `:quantity`, `:price` and `:timestamp`,
  but nothing here called `new/1`, so one malformed row produced an execution record that
  reconciles to nothing, inside `{:ok, fills}`.

  **`to_string/1` was the sharpest part.** `to_string(nil)` is `""`, so a row with no
  `order_id` produced `order_id: ""` — a value that passes every `nil` check a consumer might
  write while identifying no order at all. An empty string is not a weaker id; it is a
  different kind of wrong, because `nil` is at least detectable. `trade_id` keeps its `nil`,
  since `Fill` does not enforce it and only one of the two ids may legitimately be absent.

  One unreadable fill now refuses the whole page rather than leaving a gap in it: a trade
  history with an execution silently missing is the one shape a consumer cannot detect,
  because it reconciles to a smaller number and looks complete.

  `fee`, `fee_currency` and `liquidity` stay unguarded — none is enforced, and a venue that

## [0.2.23] - 2026-09-12

### Fixed

- **A candle row could carry a `nil` price, and an unreadable bar time became 1 January
  1970.** `row_to_candle/3` built `%Core.Types.Candle{}` literally and put the four prices
  through bare `decimal/1`, which answers `nil` for an absent, empty, unparseable, NaN or
  Infinity value. `Candle` enforces all four and its `new/1` refuses a `nil` in any of them,
  but nothing here called `new/1` — and `Types.Validate`'s moduledoc uses this exact type as
  its worked example of that gap. `dp_exchange_coinbase` and `dp_exchange_webull` both guard
  all four with `required_decimal/2`; this module already had that helper and the candle
  decoder was the one place not using it.

  **`opened_at` was worse than unguarded — it was substituted.** `to_integer/1` answered `0`
  for a string `Integer.parse/1` could not read, and `0` went straight into
  `DateTime.from_unix!/2`: a bar opened at the Unix epoch, sorted to the front of the series,
  every price in it real. It also raised on a `nil` (no clause) and on an integer outside
  `DateTime`'s range, and accepted `Integer.parse/1`'s leading run, so `"1757000000000-ish"`
  became a timestamp with the rest thrown away. All four are now one refusal.

  A row that is not six elements used to raise `FunctionClauseError` out of the caller's own
  process; it returns `{:error, :unexpected_response_shape}`. One unreadable bar refuses the
  whole series rather than leaving a gap in it — a candle list with a bar silently missing
  reads as "the venue published nothing for that minute", which a consumer treats as a real
  gap in the market rather than as a decode failure.

- **An order book whose level timestamps were all unreadable was dated 1970.** `to_integer/1`
  answered `0`, `book_time/1` takes the maximum, and `0` is a timestamp — so a book where
  nothing could be read got a valid-looking `DateTime` from 1970 rather than the
  `{:error, :missing_venue_timestamp}` that function already returns when no level carries a
  timestamp at all.

  **A test named for this asserted the opposite.** "an unreadable level timestamp does not
  become the epoch" asserted `book.venue_time == DateTime.from_unix!(0)`, with a comment
  defending it: the 1970 date "every staleness check would then reject — loudly, which is the
  point". It is not loud. `DateTime.from_unix!(0)` is a valid `DateTime`, and the argument
  assumes a staleness check this package neither requires nor can see. The test now asserts
  what its name always said, and a second one pins the other half: one unreadable stamp among
  readable ones still dates the book, because only a book where nothing could be read cannot
  be dated.

## [0.2.22] - 2026-09-12

### Changed

- **`usage-rules.md` documents the error shapes this package started returning this week.**
  Several calls that used to answer `{:ok, _}` with a value a consumer could not act on now
  refuse instead, and none of those refusals had reached the document a consuming agent
  actually reads. CLAUDE.md is explicit that `usage-rules.md` "is not optional and it is not
  the README", and shipping the behaviour without it left a consumer to discover the new
  shapes from a crash.

  A consumer matching only `{:ok, _}` needs no change. One that enumerates error reasons now
  has them, each with whether retrying is worth anything — which is the part that decides
  what a caller does next, and the part a bare list of atoms would leave out.

## [0.2.21] - 2026-09-12

### Fixed

- **`mix.lock` moved to `dp_exchange_core` 0.3.10.** It carries two conformance-suite
  consolidations and two test-isolation fixes in Core's own suite; for this package the
  effect is that every fake call the contract suite makes now builds its arguments through
  one builder, so this venue's `endpoint_opts` and `endpoint_symbols` reach all of them
  rather than only the call sites that happened to be wired. `mix.lock` is committed and CI
  honours it, so the pin allowing the newer Core was never the same thing as running it.

## [0.2.20] - 2026-09-12

### Fixed

- **Two conformance assertions were inert here, and are not any more.** Core's assertions 14
  (`get_top_of_book/2` returns a `TopOfBook` with a `DateTime` `observed_at` and no `price`
  field) and 23 (`Quote`/`OrderBook` carry the venue's own time or `nil`, never an unparsed
  stand-in) both called this package's fake with no credential — those endpoints are
  public-SHAPED, so a credential can only travel in `opts`, and nothing put one there. This
  package answered `{:error, {:missing_credentials, _}}` and the assertions' skip-on-refusal
  clause took that for an answer.

  Measured: with a fake deliberately returning `observed_at: nil` — the exact defect
  assertion 14 exists to catch — this package's contract suite passed clean against Core
  0.3.8. Against 0.3.9 it fails, on exactly the endpoints `capabilities/0` declares active.
  Locked forward accordingly; `mix.lock` is committed and CI honours it, so the pin allowing
  the newer Core was never the same thing as running it.

## [0.2.19] - 2026-09-12

### Fixed

- **`mix.lock` moved to `dp_exchange_core` 0.3.8, so assertion 24's refusal check runs
  here.** 0.3.8 stops that assertion accepting a refusal from an endpoint `capabilities/0`
  declares active — the clause that let three packages pass an assertion which never
  executed on them. The pin already allowed the new Core, but `mix.lock` is committed and CI
  runs `mix deps.get`, which honours it: "the pin allows it" and "CI resolves it" are
  different statements and only the second one decides what actually runs.

## [0.2.18] - 2026-09-12

### Fixed

- **A socket that was GONE was reported as one that had been slow.** `send_rpc/3`'s `catch`
  mapped every exit out of `WebSockex.send_frame/2` to `{:error, :send_timeout}`, and those
  are two different facts calling for opposite responses. `:send_timeout` is this package's
  documented "retry the batch" signal (see `Feed`'s `@call_timeout` comment), and it is
  right for a timeout: `:gen.call` giving up waiting does not mean the frame was never
  delivered, and subscribes are idempotent here, so a retry is harmless. Against a `:noproc`
  it is a loop with no exit condition — no number of retries makes a process that does not
  exist accept the batch — while the thing actually needed, a new socket, went unsaid.

  Now `{:error, {:send_exit, reason}}` for anything that is not a timeout, and both branches
  log. `dp_exchange_coinbase.FrameSender` splits these two for the same reason and says so;
  `dp_exchange_webull.Socket.disconnect/2` keeps `{kind, reason}` whole. This copy was the
  only one of the three that flattened them, and the only one that logged nothing — a failed
  send leaving no trace is the silent half-dead feed this family ranks worst.

- **`mix.lock` held `dp_exchange_core` at a version predating assertion 24, so the new
  conformance assertion never ran here.** The pin (`~> 0.3.3`) allows the newer Core, but
  `mix.lock` is committed and CI runs `mix deps.get`, which honours it — so "the pin allows
  it" and "CI resolves it" are different statements, and only the second one matters. Locked
  forward to `0.3.7` and verified by breaking this package's fake on purpose: the suite now
  fails where it previously stayed green.

## [0.2.17] - 2026-09-11

### Fixed

- **The socket reconnected with no delay, forever, against a venue that would not have it
  back.** `handle_disconnect/2` returned `{:reconnect, state}` unconditionally, and
  `websockex` supplies no delay of its own: `on_disconnect/5` in
  `deps/websockex/lib/websockex.ex` calls `open_connection/3` and, on failure, calls itself
  with `attempt + 1` — a synchronous loop with nothing between the turns. Verified in the
  dependency's source, not assumed.

  So any refusal that does not fix itself by being retried sooner — a credential the venue
  has stopped honouring, an IP it has started refusing, a maintenance window, a 503 — became
  a connect storm at full speed for as long as it lasted. CLAUDE.md's testing tiers already
  say what a venue does about traffic like that: "a venue that sees a package polling it on
  a timer will rate-limit or block". A reconnect storm is that, without the timer.

  `dp_exchange_schwab` was the only package in the family with reconnect backoff, and its
  moduledoc had described this exact hazard, in these exact terms, the whole time.

  **The attempt counter was in the argument all along.** This module used to state that it
  "keeps no attempt counter", and declined to emit `Core.Telemetry.link_reconnect_attempt/3`
  rather than invent one — refusing to invent was right, and the premise was wrong.
  `attempt_number` is a documented key of the `connection_status_map` that
  `handle_disconnect/2` already pattern-matches on, incremented by `websockex` for each
  consecutive failed reconnect and reset each time a live session drops. Backoff and
  telemetry now both run on it: attempt 1 still reconnects at once, every attempt after
  doubles from 1s, capped at 30s.

- **The backoff arithmetic crashed during a long storm — the one thing it existed to
  survive.** `min(base * round(:math.pow(2, n)), max)` raises `ArithmeticError` once the
  exponent passes 1023, because the float range ends at ~1.8e308, and clamping the *result*
  does not help when the raise happens while computing the argument to `min/2`. At the
  30-second cap that is roughly 8.5 hours of continuous failure — an ordinary overnight
  outage — and the crash lands inside `handle_disconnect/2`, where it reads as this socket's
  fault rather than the venue's. Now `Bitwise.bsl/2` with the exponent clamped before the
  shift: no ceiling, exact, and every clamped value gives the identical answer since the cap
  is already reached at exponent 5.

## [0.2.16] - 2026-09-11

### Fixed

- **A balance the venue did not attribute to an asset was returned as success.**
  `Core.Types.Balance`'s `new/1` refuses a `nil` in `:currency`, and this decoder never
  called `new/1` — it builds the struct literally, as all five venue packages do, 85 call
  sites between them — so the check never ran and the field came straight out of the venue's
  JSON by key. A renamed or absent key produced `%Balance{currency: nil}`: an amount
  attributable to no asset, inside `{:ok, balances}`, which a consumer cannot size, book or
  reconcile against. It is precisely the renamed-field scenario `Core.Types.Validate`'s
  moduledoc was written for, arriving through the one path that bypassed the constructor
  written to catch it.

  Such a row now refuses the whole reply rather than being emitted or silently dropped —
  dropping it would read as "you hold none of that asset", a different and more dangerous
  claim than "this response could not be read".

  **`:balance` is deliberately not guarded the same way.** `Core.Types.Balance` now states
  that it may honestly be `nil` while `:currency` may not, and the two are not the same kind
  of required: an unknown quantity is still a balance, an unattributable one is not.

## [0.2.15] - 2026-09-11

### Fixed

- **`subscribe_notices/2` could kill the caller for asking during trouble.** It was the one
  public call in `Feed` left on `GenServer.call/2`'s five-second default timeout. Every
  sibling call — `subscribe/3`, `unsubscribe/2`, `update_symbols/2`, `coverage/1` — is given
  `@call_timeout`, which is this package's own statement of how long the feed may
  legitimately take to answer on a busy mailbox.

  A consumer registers for notices at start-up, which is precisely when that mailbox is
  deepest: the transport is coming up, symbols are being resolved, and the handler itself may
  replay a notice to the newly-registered subscriber. A `GenServer.call/3` timeout exits in
  the **caller**, not in the feed — so the channel a host uses to hear that something is
  wrong was the one call that could take the host's calling process down for asking under
  exactly the conditions it exists to report.

  Now uses `@call_timeout` like every other call. The test blocks the feed's own process for
  six seconds — past the old default, nowhere near the new timeout — and asserts both that
  the call succeeds and that it genuinely queued behind the block, so it fails on the
  unfixed code rather than passing for free.

## [0.2.13] - 2026-09-11

### Fixed

- **A `200` this package could not decode became an empty object, and then an empty
  everything.** `decode/1` collapsed any unparseable body to `%{}` on the success path of
  both `Rest` and `Private`. `%{}` is a map, so it passed straight through the readers and
  came out as a well-formed struct with every field `nil`, returned as `{:ok, value}`.

  There was already a test for this on the public path — "a 200 whose body is not JSON at
  all" — and it passed, which is why the defect survived: `get_price/2`'s reader happened to
  reject `%{}` for carrying no ticker fields. The authenticated readers do not reject it.
  `to_order/1` accepted `%{}` and built an order with no id and no status; the balance reader
  built an empty portfolio. Each was returned as success. Two substitutions in sequence,
  where catching either one alone would have been enough.

  The realistic source is not malformed JSON from Gemini. It is a `200` that never reached
  Gemini: an interstitial, a captive portal or a CDN maintenance page, each of which answers
  `200 text/html`. "You hold nothing" and "I could not read the answer" demand opposite
  responses from a caller.

  Success bodies now refuse with `{:error, {:undecodable_response, :gemini}}`. Refusal bodies
  are unchanged — they were already passed raw to `refusal_reason/1`, for the reason recorded
  there: a plain-text `4xx` body is the venue's own words, and routing it through a decoder
  discards them.

- **`"NaN"` and `"Inf"` from a venue became real `Decimal` prices and flowed through
  untouched.** Every numeric field in this package funnels through a `decimal/1` helper whose
  binary clause uses `Decimal.parse/1` and requires the whole string be consumed — the
  family's established idiom, and the fix for a venue sending the literal `"null"` in a price
  field. **That guard is not sufficient on its own.** `"NaN"`, `"Inf"` and `"-Inf"` all parse
  *fully*, and case-insensitively: `"-nan"`, `"inf"` and `"Infinity"` too. Each one arrived as
  a well-formed `Decimal` and was admitted as a price.

  That is worse than the raise the parse replaced, because it fails a long way from the
  cause. Measured:

  - `Decimal.add(nan, 1)` is `NaN` — it poisons a consumer's arithmetic **silently**.
  - `Decimal.compare(nan, _)` **raises** `invalid_operation: operation on NaN` — in the
    consumer's own process, with a message naming `Decimal` rather than the venue that sent
    it, and a stacktrace pointing nowhere near this package.
  - An `Infinity` is quieter still: it never raises and compares greater than everything, so
    it silently wins every "is this the best price" test a consumer makes.

  **Found where it was fixed, not where it applied.** `dp_exchange_webull` hit this and
  guarded both of its own copies; the other four venues guarded **none at all — this one had 4**. Every
  copy in the family now rejects a non-finite value the same way it rejects an unparsable
  one — as absent, which is what a price that is not a number actually is.

  Tested per venue at the decode seam, and the tests were verified against the *unguarded*
  helper first: eight of ten fail without the check. They cover the lowercase and mixed
  spellings too, since a guard matching only the canonical `"NaN"` would let `"inf"` straight
  through.

## [0.2.12] - 2026-09-11

### Added

- **`script/check_doc_sources.sh` now reports the age and provenance of this package's own
  capability claims.** `capabilities/0` carries `measured_at` and `measured_against` because
  CLAUDE.md is explicit — *"Declare what you measured, not what you assume. If it was
  measured, say when and against what."* Both were populated and **nothing read them**: not
  the weekly checker, not a test, not a line of consumer documentation.

  That is the same shape as the `MANUAL` documentation rows before they were aged — a claim
  that quietly gets old while still reading as current. The check reports the age against the
  same `STALE_DAYS` threshold, and reports a missing `measured_against` as its own finding,
  because half the rule is not the rule.

  Reported, never enforced. A stale measurement is not a build failure; it is a venue nobody
  has re-checked, and only a person re-measuring can fix it.

- **`usage-rules.md` tells consumers those fields exist and what to do with them.** They ship
  inside the Hex tarball and are what a consuming agent reads, and none of the five mentioned
  provenance at all. The distinction worth acting on is not the date but
  `measured_against`: a figure measured live against the venue's API and one read off a
  documentation page and never probed are different kinds of claim, and this package's
  declarations contain both.

### Fixed

- **The first version of that check would have reported `MISSING` on every venue, forever.**
  It grepped for `measured_against: "…"` on one line. Every venue in this family states the
  field as a multi-line `<>` concatenation, because the honest answer is a paragraph — which
  documents, which endpoints, measured live or read from a page. A single-line grep matches
  none of them.

  Recorded rather than quietly corrected, because the same mistake was made twice in the same
  hour: the reading that produced the check also concluded `measured_against` was unset
  across the whole family, and came within one commit of replacing five accurate provenance
  statements — including this one's — with a flat "not probed against the live API". For
  `dp_exchange_gemini` that would have been **false**: its statement records timeframes and
  candle windows measured *live* against `api.gemini.com`. A checker that cannot see a value
  is not evidence the value is absent.

  The field is now detected by presence and reported as a `file:line` pointer rather than
  quoted. These statements run to a paragraph each and the clause that matters is rarely the
  first one, so an excerpt in a weekly notice would mislead more than it informs.

## [0.2.11] - 2026-09-11

### Fixed

- **A dead subscriber's pid was never removed, and the fan-out walked it on every message
  for the life of the feed.** `Core.Fanout.resolve/1` skipped a dead subscriber at send
  time, so no *events* accumulated for one — which is what the contract asks for, and it was
  true. What accumulated was the **pid**. Nothing monitored a subscriber or pruned one, so a
  supervised consumer that restarts left its old pid behind on every restart.

  That is linear cost on the hot path: `deliver/4` walks the whole set and calls
  `Process.alive?/1` per entry, per message. Measured in `dp_exchange_core` 0.3.3 —

  | dead pids in set | µs per fan-out |
  |---|---|
  | 0 | 0.095 |
  | 200 | 4.301 |
  | 1000 | 22.842 |

  — roughly **240×** at a thousand accumulated pids, inside the one process every
  subscriber's data flows through.

  Subscribers are now monitored, and a `:DOWN` drops the pid from every set it was in.

  **A registered name is deliberately not pruned.** A pid that has died is gone permanently,
  so removing it is always right. A name is not a process: `subscribe/2` accepts one
  precisely so a consumer can restart under it, and a monitor fires when the *current holder*
  dies. Pruning on that would silently unsubscribe a consumer whose supervisor is about to
  bring it straight back under the same name — data loss with nothing to notice it by, which
  is worse than the leak. A name cannot leak anyway: the set holds one atom however many
  restarts happen.

## [0.2.10] - 2026-09-11

### Added

- **`check_doc_sources.sh` now checks whether its own manifest is COMPLETE.** Everything it
  did before verified the sources that were listed; nothing verified that the list covered
  what this package's `docs/reference/` actually cites. A checker whose coverage nobody
  audits reports "all sources resolve" while saying nothing about the sources it was never
  told about.

  The gap was real: `dp_exchange_gemini` cited 22 distinct URLs and listed 12, leaving two
  genuine vendor documentation pages — the WebSocket streams introduction that
  `websocket-api-replacement.md` names as its source, and one of the four API specifications
  `endpoint-inventory.md` diffs — unchecked by anything.

  Two classes, reported separately, because only one can be judged mechanically:

  **UNLISTED** — cited on a host the manifest already names as documentation. Same vendor,
  same docs site, different page: near-certainly a source that belongs in the manifest.

  **UNKNOWN** — cited on a host the manifest does not name at all. Deliberately **not**
  assumed to be documentation, because most are not: `api.gemini.com`,
  `api.sandbox.webull.com` and `api.schwabapi.com` are venue APIs, and adding one here would
  put a live venue into a **weekly scheduled fetch**. D7 is explicit that a venue seeing a
  package poll it on a timer will rate-limit or block. These are listed for a person to
  classify and never auto-added.

  Non-blocking, like the rest of the script: it prints and does not change the exit code. An
  unlisted page is a gap in evidence, not a broken build.

- **Two vendor documentation sources this package cites were never being checked**, found by
  the coverage check above on its first run: `developer.gemini.com/websocket/introduction` —
  the streams document `websocket-api-replacement.md` names as its source, which is the page
  whose *absence* of the old `marketdata` API was the only notice this venue ever gave that
  it had replaced the API this family's price feed ran on — and
  `specs/openapi/prediction-markets.yaml`, one of the four specification documents
  `endpoint-inventory.md` diffs. The other three were listed; that one was not. Both read,

- **All three of this package's scheduled checkers were run by hand for the first time, and
  they pass.** Every one of them had never executed: they are scheduled weekly for Monday
  and landed on a Tuesday, so no cron had come around. A checker nobody has watched run is a
  checker nobody has proved works — and running these found the manifest-coverage gap above,
  which is not the defect any of them was written to catch.

  No vendor drift: every cited documentation source resolves exactly as recorded, and the
  committed endpoint inventories match the vendors' current indexes.

## [0.2.9] - 2026-09-11

### Changed

- **CI runs `mix test --cover --warnings-as-errors`.** `mix compile --warnings-as-errors`
  already covered `lib/`, but test files are compiled by `mix test`, which had no such flag
  — so a compile warning in a test file was permanent and green. Together the two now mean
  no warning survives anywhere in the build.

  The argument is not tidiness. A handful of permanent warnings is exactly the noise a
  genuinely wrong one hides behind. The gap was found by running
  `script/check_dependency_floor.sh` by hand — a checker scheduled weekly that had never
  once executed, because it landed on a Tuesday and its cron is Monday — and reading what
  scrolled past. `dp_exchange_core` 0.3.2 fixes five such warnings in the shared conformance
  suite, two of which were real defects that made every venue package noisy.

  Verified by injecting an unused function into a test file and confirming the run aborts: a
  gate nobody has watched fail is a gate nobody has proved.

## [0.2.8] - 2026-09-11

### Changed

- **`dp_exchange_core` floor raised to `~> 0.3.1`.** Core 0.3.0 deleted
  `Core.DataProvider` and `Core.FeedBehaviour` — two contracts with zero implementers, one
  of which was a **second, competing definition of the venue interface** carrying every
  shape this family has since fixed (prices as strings, providers as strings, balances with
  no timestamp, a single quote timestamp, `{:error, String.t()}` flattening the
  refusal/error distinction). A venue author who found it first would have built all of
  those, plausibly, and every one would have compiled.

  **No code changes here**: this package referenced neither module. The floor moves because
  a pin of `~> 0.2.8` would not resolve 0.3.x — the pin doing its job, not a problem to
  route around — and because staying behind would leave this package on a Core that still
  ships the contradicting contract.

  Resolved and compiled against before the pin was written, per the rule this file's own
  dependency comment already records: a floor is only correct once it has been *resolved*,
  never once it has been reasoned about.

## [0.2.7] - 2026-09-11

### Added

- **This package now emits the `[:dp_exchange, :link, …]` telemetry the contract has
  documented since it was written.** `Core.Telemetry` said these are the events "every venue
  package emits"; there was not one `:telemetry.execute/3` call anywhere in the family for
  as long as the spec existed. `:telemetry.attach/4` against a name nobody emits **succeeds**
  — so a consumer wired a dashboard to it, got no error, and saw an empty panel, which reads
  as a venue with no traffic rather than as an unimplemented spec.

  `:link, :up` and `:link, :down` on the connection transitions, and `:link, :event` per
  frame with its wire size. The request and rate-limit events come free with
  `dp_exchange_core` 0.2.8, since every venue's REST goes through `Core.HttpClient` and every
  metered call through `Core.DefaultRateLimiter`.

  **The metrics channel is alongside the notice channel, never instead of it.** A
  `Core.Notice` is a condition a consumer must ACT on; telemetry is aggregate and lossy by
  design. A consumer that alarmed on a telemetry gauge would be acting on a channel
  documented as droppable, and one that graphed notices would be graphing something it is
  meant to handle.

  Two details worth stating, because both are places a plausible-looking number would have
  been wrong:

  A frame is counted **whether or not it parses**. The question the event answers is "is the
  venue sending", and a frame this package could not read is still a frame the venue sent —
  counting only what parsed would make a decoder bug here look like a silent venue.

  There is **no `:link, :reconnect_attempt`** from this package. It reconnects immediately
  and keeps no attempt counter, so the only number it could report is `attempt: 1`, every
  time — which renders a reconnect loop as an endless series of first attempts. That is
  worse than no event. `dp_exchange_schwab` tracks `login_failures` and does emit it.

### Changed

- **`dp_exchange_core` floor raised to `~> 0.2.8`**, which is where `Core.Telemetry`'s
  emitter functions live. A venue calling `:telemetry.execute/3` directly would be naming
  events by hand in five places — five chances to write `:link_up` instead of
  `[:dp_exchange, :link, :up]`, with the drift invisible, since a wrong name emits
  successfully and simply never reaches a handler — and would be using a transitive
  dependency it never declared.

## [0.2.6] - 2026-09-11

### Added

- **Back-pressure: a slow subscriber no longer gets an unbounded mailbox.** `Core.Venue`'s
  `subscribe/2` doc promised this from the day the contract was written, and no venue in
  this family implemented any of it — every one fanned out with a bare `send/2` and had
  never looked at a subscriber's mailbox. A consumer that stalled accumulated a mailbox
  until the node died, with no notice, no log line, and `coverage/1` reporting perfect
  health throughout, because the feed genuinely was delivering.

  Past a bound (default 10,000 queued messages, `:max_queue_len` at start) this feed stops
  sending to that subscriber and emits a `:degraded` notice naming it, the queue length and
  the bound — and a second `severity: :info` notice when it catches up. The pair brackets
  exactly the window a consumer has to reconcile from the pull endpoints.

  Implemented in `dp_exchange_core` 0.2.6 as `Core.Fanout`, shared rather than written five
  times. Three properties worth stating, because they are what make dropping acceptable at
  all: another subscriber that is keeping up is unaffected; `coverage/1` does not change,
  because it reports what the *venue* delivered to this package and not what this package
  forwarded; and **notices are never subject to the bound**, since the notice saying a
  subscriber is being dropped must not be the first casualty of that same subscriber being
  dropped.

  See `usage-rules.md`, "A slow subscriber gets dropped, and told".

### Changed

- **`dp_exchange_core` floor raised to `~> 0.2.6`, and this one is hard.** `Feed` calls
  `Core.Fanout.max_queue_len!/2` at `init/1` and `Core.Fanout.deliver/4` on every payload.
  Against a lower Core this package does not misbehave, it fails to compile — which is the
  good outcome.

- **The pid-or-registered-name subscriber resolution moved to `Core.Fanout.resolve/1`.** All
  five venues had written it identically since DpCryptoManagement's issue #15; the data path
  and the notice path now share one definition, so they cannot drift into disagreeing about
  what counts as a reachable subscriber.

## [0.2.5] - 2026-09-10

## [0.2.4] - 2026-09-10

### Fixed

- **`coverage/1` kept answering `:stream` for symbols the dropped connection had been
  delivering.** `Socket.handle_disconnect/2` returns `{:reconnect, state}`, so a transport
  drop leaves the socket *process* alive — no `EXIT` fires, and this feed's only delivery
  reset was keyed on `isolate_crashed_socket/2`, a process death that never happened. So
  between a drop and a successful resubscribe, `coverage/1` reported symbols arriving from
  nowhere; and where a reconnect restored the socket while the venue silently failed to
  restore some symbols, those symbols reported `:stream` indefinitely, on frames observed
  before the disconnect. That is the 325-subscribed/174-delivering incident `coverage/1`
  was written for, reappearing one level down.

  A `:link_down` notice now clears the delivery records the way the crash path already did.
  `wanted` is untouched, the resubscribe timer is untouched, and symbols return as frames
  arrive after the resubscribe — seconds, in a live market. The dip is real and is already
  bracketed by the `:link_down`/`:link_up` pair.

  `dp_exchange_core` 0.2.5 writes the rule into `Core.Venue`'s `coverage/1` doc — observation
  is scoped to the current transport session — and records why it cannot be carried by a
  conformance assertion. All four streaming venues in the family had this wrong in the same
  way and are fixed in the same batch.

- **No published version was attributable to a changelog entry (dp-exchange-core issue
  #32).** Every entry in this repository's `CHANGELOG.md` sat under `## [Unreleased]` — in
  the **published tarball**, since `CHANGELOG.md` ships inside it — so a consumer could not
  tell which version introduced a breaking change, or whether they had already taken one.

  That mapping is load-bearing here rather than cosmetic. This family signals a breaking
  change with a **minor bump**, and those changes are repeatedly a refusal tuple or struct
  gaining a field: invisible to the compiler, and invisible to a test that pins the old
  shape. The reporting consumer's written upgrade procedure is *"read `CHANGELOG.md` for a
  `### Changed — BREAKING` section, then grep for every clause matching the old shape"* —
  which needs version → change. Without it, `### Changed — BREAKING` says *that* the shape
  changed and never whether they already have it.

  They gave two incidents from the same three days, and the difference between them is the
  whole argument: `dp_exchange_gemini` 0.1.42's refusal-shape change was found **after
  shipping**, by reading a fix comment, while `dp_exchange_webull` 0.4.0's was caught
  **before** — because that entry happened to name the version in its prose.

  **Two halves, because fixing only one would have let it recur immediately:**

  - **Going forward**, the release pipeline cuts a `## [x.y.z] - YYYY-MM-DD` heading itself,
    in the publish job and **before `mix hex.publish`** — a heading added after the upload
    would describe a tarball nobody can read.
  - **Retroactively**, the accumulated block now sits under a `## [<version>] and earlier`
    heading. Attributing each of ~1,600 lines to the exact release that carried it is
    archaeology; this restores the one fact a consumer needs from it — that none of it is
    pending — which is what the reporter suggested.

  The issue measured five packages, from their `deps/`. `dp_exchange_schwab` has the same
  defect and is not one of their dependencies, so it could not appear in their table: six
  instances, all fixed here.

## [0.2.3] and earlier - 2026-09-10

**Everything below this line is published.** Entries were accumulated under
`[Unreleased]` from the first release to `0.2.3`, so no reader could tell shipped work
from pending — dp-exchange-core issue #32. Attributing each entry to the exact version
that carried it would be archaeology across hundreds of releases; this heading restores
the one fact a consumer actually needs from it, which is that none of it is pending.

Releases from here on cut their own `## [x.y.z]` heading at publish time, so this is
the last block that will ever need a range.

### Documentation

- **`usage-rules.md` now answers the question a consumer actually has after 0.2.0: when is
  `venue_time` `nil` here?** The migration note said what the fields mean; it did not say
  what this venue does with them, which is the part a caller writes a branch for.

  **Never on a REST `Quote` or `OrderBook`** — a response with no `Date` header fails the
  call outright, so the field is always populated. `nil` appears only on a **streamed**
  partial-depth snapshot, where the vendor's own AsyncAPI requires no event time. The
  moduledocs that still described this as a "quote timestamp" were updated to name the
  field, since after a rename prose pointing at the old name sends a reader looking for
  something that no longer exists.

### Changed — BREAKING

- **`Core.Types.Quote` and `Core.Types.OrderBook` no longer carry `:timestamp`.** They carry
  **`:venue_time`** (the venue's own, `nil` where the venue publishes none) and
  **`:observed_at`** (when this package read it, always present). Requires
  `dp_exchange_core ~> 0.2.1`; this package's own version takes a minor bump to signal it.

  `:timestamp` was documented as the venue's own and "never invented", and two packages in
  this family could not keep that promise, because the frames they decode carry no venue time
  at all. With one field their only options were to lie or drop real data, and they lied.

  **One path in this package was the reason.** `WsDecode.to_order_book/3` — partial-depth
  snapshots — put the local clock in `:timestamp` because the vendor's own AsyncAPI requires
  only `[lastUpdateId, bids, asks]` there, where `BookTicker` requires an `E`. It now reports
  `venue_time: nil`, which is the truth it could not previously express. Every other
  `Quote`/`OrderBook` this package builds has a real venue time and carries it unchanged.

  The full reasoning, the three options weighed and the consumer's own argument for this one
  are in `dp_exchange_core`'s
  `docs/design/closed/2026-09-09_venue-time-and-observed-time.md`, announced and answered as
  dp-exchange-core issue #31. `Trade`, `Fill`, `Balance` and `OrderBookDelta` are unchanged.

### Documentation

- **Three things the consumer learned by using the restored `InvalidNonce` message
  (issue #1), written down so nobody re-learns them.** No code changed; they confirmed the
  package's shape was already right and the gap was in their own host.

  **The diagnosis neither of us predicted.** Their nonces were rising normally — exactly
  epoch seconds — and the venue still said *"has not increased"*. A time-based key validates
  against a ±30 s window, not a previous value; *"has not increased"* is the **incremental**
  validator's sentence. The key was provisioned incremental, the caller was sending the
  `:time_based` default, and that is precisely the mismatch `Auth`'s moduledoc says fails
  loudly on the first request. `usage-rules.md` now names the symptom and the fix, because
  the venue exposes no way to ask how a key was provisioned — the error sentence is the only
  signal, and it now reaches the caller.

  **Raising the mark is a one-way door.** Every accepted nonce becomes the key's stored
  high-water mark, and Gemini compares them as arbitrary-precision integers. Clearing a
  stuck mark by emitting something enormous — a real host used `counter × 1_000` ≈ `1.78e21`
  — works once and permanently sets the mark there. No mode this package offers can ever
  satisfy that key afterwards (`:incremental` tops out near `1.789e12`; even nanoseconds
  reach only ~`1.789e18`, under `2^64`). Rotation is the only remedy, and it is a human
  action.

  **This package cannot walk through that door**, and `Auth`'s moduledoc now records that as
  a property to preserve rather than an accident: `nonce(:incremental)` is
  `max(now_ms, previous + 1)`, anchored to the wall clock and advancing past it by one only
  within a single millisecond — reaching `1e21` would take `1e21` calls. It also records why
  there is deliberately **no runtime guard** against a nonce far ahead of the clock: a guard
  would turn ordinary NTP corrections into a dead feed, which is a worse and much more
  frequent failure than the one it would prevent.

- **A caution for anyone else upgrading past 0.1.42.** The same consumer found that their
  `normalize_error/1` matched a bare refusal atom, so the new `{reason, message}` 2-tuple
  fell through to a passthrough clause and skipped their canonical mapping — silently.
  Nothing raised. If you pattern-match refusal reasons as atoms, add the two-tuple clause
  deliberately rather than discovering it through a mapping that quietly stopped happening.

### Fixed

- **A known refusal dropped the venue's `message`, which for `InvalidNonce` is the whole
  diagnosis (issue #1).** `refusal_reason/1` answered a reason it recognised with a bare
  atom and discarded `body["message"]`, while a reason it did *not* recognise kept the
  venue's words. That asymmetry contradicted the rationale written directly above the
  function — "the venue's wording is the only thing that says what actually happened" — and
  it left a real failure undiagnosable.

  `:invalid_nonce` names the category; the message is the entire diagnosis, because the two
  situations it separates have **opposite remedies**. A stored high-water nonce above what
  we send means send larger ones (a key poisoned near `2^64` needs values above it, since
  Gemini compares nonces as arbitrary-precision integers). A mark that has climbed past
  anything we can emit means rotating the key, which only a person can do. The consumer who
  filed this had **164 log lines** reading `refused: :invalid_nonce` and no way to tell
  which they were looking at.

  A known reason now carries the sentence: `{:refused, {:invalid_nonce, "Nonce '…' has not
  increased since your last call"}}`.

  **Two shapes, deliberately.** `{reason, message}` means the venue named a category *and
  said more*; a bare `reason` means it named a category and stopped. Flattening them would
  either invent a `nil` message for refusals that never had one or throw away the sentence
  that made this worth filing — and it would break `Fake` parity, since the fake builds
  refusals literally and must stay shape-identical to the real venue (assertion 9). Every
  message-less refusal matches exactly as it did; only callers that were being under-informed
  need a new clause. `{:unknown_reason, word}` is unchanged.

  The property, in the filer's words: **a known reason is never less informative than an
  unknown one.**

### Documentation

- **A read time sits in a field the contract documents as the venue's own, and it is now
  labelled where it happens.** `Core.Types.Quote` says `:timestamp` is "the venue's own…
  never invented: a quote whose freshness we cannot state is a quote we must not return."
  This package's decoder does not keep that rule on the path noted at the code, because the
  venue publishes no time for those frames and the struct has a single `:timestamp` — unlike
  `Core.Types.TopOfBook`, which carries `:venue_time` and `:observed_at` separately and can
  therefore say "the venue did not date this".

  **No behaviour changed.** The gap is in the shared contract, not only here, and closing it
  means altering a published type that a live consumer decodes at every call site — 19 lib
  files and 27 test files across six repositories. That is a written-plan decision by this
  project's own rules, so it is
  `dp_exchange_core`'s `docs/design/2026-09-09_venue-time-and-observed-time.md`, with three
  options costed. What changed here is that a reader of the code is now told, rather than
  finding out by trusting the type's documentation.

### Added

- **`script/check_endpoint_inventory.sh`** — diffs this venue's committed endpoint
  inventory against Gemini's own **machine-readable specifications** (OpenAPI for REST and
  prediction markets, AsyncAPI for the socket) and reports anything that appeared or
  vanished. Weekly and non-blocking, via `.github/workflows/inventory-check.yml`.

  This is the deeper half of an idea `dp_exchange_core`'s vendor-change design doc already
  settled: across five vendors a *changelog* diff caught nothing, and an **index diff** was
  the only mechanism that ever fired — on this venue, which withdrew the entire WebSocket
  market-data API this family's price feed ran on and announced it by nothing but its
  absence. `check_doc_sources.sh` watches whether cited pages still resolve; this compares
  what the vendor says it serves. **Gemini is the venue where that is possible at all**,
  because it publishes specifications rather than only prose.

  It is a **spec** diff, not a content diff, and that distinction is why it is not noise: an
  operation list is structured and every entry means something, where the rendered pages
  around it carry build hashes and rotating banners.

### Fixed

- **The vendor stopped publishing the `settlementsAccount` WebSocket channel, and the
  checker caught it on its first run.** It was in Gemini's AsyncAPI on 2026-08-31 and is
  absent as of 2026-09-09, with no changelog entry — this venue's documented habit, and now
  the **third** time a *positive* claim about it has gone stale (the withdrawn socket URL,
  the seven candle widths that became nine, and now this).

  **No consumer-facing claim broke**: nothing in `lib/` subscribes to it and
  `capabilities/0` declares `streamable: [:quotes, :top_of_book]`, which does not rest on
  it. The address stays in `WsChannels`, **labelled rather than deleted** — removing it
  would assert "this venue has no settlements channel", and nobody here has established
  that. The channel is private, so probing it needs a credential this repository must never
  hold, and this venue has diverged from its own documentation in *both* directions before.
  **Absent from the spec is not the same fact as absent from the venue.**

  REST (75 operations) and prediction markets (31) were re-diffed in the same pass and are
  unchanged, so the inventory-derived negative claims in
  `docs/reference/gemini/negative-claims.md` still hold. That file now carries the new
  instance and its audit date.

### Fixed

- **Reads now carry `@call_timeout` explicitly, exactly as writes already did.**
  `coverage/1`, `coverage_by_kind/1`, `status/1` and `wanted/1` took `GenServer.call/2`'s
  implicit **five seconds** while every write named a generous one, and that asymmetry is
  what turned a bounded delay into a dead caller in dp-exchange-core issue #28: `coverage/1`
  is the call a consumer's health check makes, so any moment the Feed was legitimately busy
  for longer than five seconds turned a health check into an **exit** — and into a dead
  consumer process, when the read happened inside the consumer's own `handle_call/3`. The
  blocking is fixed at its sources rather than papered over here; this is the second line of
  defence. A read that has to queue behind something should wait for it, not die of it.

### Documentation

- **`Credentials`' moduledoc now says that the redaction wrap lives in `child_spec/1`, and
  that bypassing `child_spec/1` bypasses it.** Requested by the consumer who verified the
  dp-exchange-core #29 fix and then went looking for their canary in their own supervisor's
  state — and found it. Their supervision code builds the child spec itself
  (`start: {__MODULE__, :start_feed, [module, opts, pairs]}`) for a legitimate reason: a
  `Core.PollingFeed`-shaped facade defaults `subscriber` to `self()`, which resolves to the
  *supervisor* when `start_link/1` is called from `init/1`, so a different delivery target
  can only be set at `start_link` time. On that path `child_spec/1` never runs, their
  supervisor stores the raw map, and OTP renders the live key on the next crash exactly as
  before. **Upgrading does not fix it, because nothing from this package is on that path.**

  No code change: `wrap/1` and `wrap_opt/1` were already public, which was all that path
  needed. What was missing was anyone saying so — the natural assumption, "upgraded,
  therefore redacted", is wrong there, and assertion 22 cannot see it because it asks about
  `child_spec/1`'s own rendering. `dp_exchange_core`'s `usage-rules/auth.md` carries the
  full version, including the reshaping case that bit them: a host mapping its own key
  names into a venue's and returning a bare map re-introduces the leak in its own code,
  downstream of anything a package can reach.

### Fixed

- **Credentials were written to the log in cleartext by any crash — dp-exchange-core issue
  #29.** A supervisor stores the `{module, :start_link, [opts]}` MFA its child spec names,
  and OTP writes that argument list through `inspect/1` into the `Start Call:` line of the
  report it logs on **any** child termination. `:credentials` arrived as a plain map, so
  every crash printed the live secret in full. It needs no unusual conditions, it lands in
  ordinary application logs — the artifact most likely to be shipped to an aggregator or
  attached to a bug report — and it defeats credential hygiene upstream of it: a consumer
  can hold the key encrypted at rest and still have it written out in the clear. The
  reporting consumer found live keys this way and nearly pasted them into a GitHub issue
  while reporting a different bug.

  `child_spec/1` now wraps `:credentials` with `DpExchange.Gemini.Credentials.wrap_opt/1`, and
  **the placement is the fix**: wrapping in `start_link/1` or `init/1` does nothing,
  because by then the supervisor above has already captured the raw list. This venue had **no** credentials struct at all, so `DpExchange.Gemini.Credentials` is new — one struct covering both the `:api_key` pair and the `:oauth` access token, because `Kernel.struct/2` ignores keys it does not declare and splitting them would mean inferring a scheme from an untagged map. Redacting the
  value rather than setting the `:sensitive` process flag is deliberate — that flag
  suppresses the whole report, including the stack trace that made the unrelated bug
  diagnosable. This keeps the report and removes only the secret. `dp_exchange_core`'s
  conformance suite gains **assertion 22** for exactly this, so it cannot come back here or
  arrive in a new venue.

### Documentation

- **`Rest.get_order_book/2`'s `depth` default of `50` had no citation — the value was
  correct but unlabelled.** Found by a family-wide sweep for the
  `@pairs_per_socket`/`@shard_spacing_ms` defect class (`dp_exchange_coinbase`): a venue
  fact sitting where a cited one belongs. Gemini's own market-data reference
  (`developer.gemini.com/rest/market-data`, read 2026-09-08) states `limit_bids` and
  `limit_asks` both "Default is 50" — now `docs/reference/gemini/order-book.md`, quoted
  verbatim, and cited from the function's own `@doc` and an inline comment. No value
  changed.

### Added

- **`script/check_doc_sources.sh` and `docs/reference/gemini/doc-sources.tsv`** — a weekly,
  non-blocking check that every vendor documentation page this package cites still resolves
  the way it did when a person read it. It records status and redirect destination and does
  **not** follow redirects or diff content: a permanent redirect is itself the change notice
  (this family lost a streaming API to one, announced by nothing else), while content
  diffing a rendered docs site would be red every week for reasons that are never the reason
  we care about. Built after auditing what would have caught each way five vendors'
  documentation turned out to be wrong — across that whole sample a *changelog* diff caught
  nothing, and an *index* diff was the only mechanism that ever fired. It earned itself
  immediately: on its first run in `dp_exchange_webull` it caught a cited page that 404s, and
  pulling that thread found a rate ceiling five times too permissive against that venue's own
  per-endpoint table. Scheduled Mondays 09:20 UTC via
  `.github/workflows/doc-sources-check.yml`, never on push, never in the publish chain.
  Documentation sites only — never a venue API, which tier 2's never-on-a-schedule rule
  still forbids.

  Twelve pages are tracked here, and two are watched **because they are wrong rather than
  despite it**: `docs.gemini.com/rest-api/`, whose `301` to a different host was the entire
  notice given that Gemini replaced the WebSocket market-data API this family's price feed
  ran on; and the candles page, which lists three `time_frame` values the live API rejects
  and contradicts itself on a fourth. A change to either is news.

- **`1w` and `1M` (the venue's own `1mo`) candle widths.** Re-verifying
  `docs/reference/gemini/candles.md` against the live venue on 2026-09-08 found the
  `/v2/candles` endpoint's own self-describing 400 body had grown from seven accepted
  widths to nine since the 2026-08-28 capture this package shipped with — `1w` and `1mo`
  both now answer `200` with real bars (240 weekly, 115 monthly, measured). Consumers
  reading `historical_timeframes` (via `capabilities/0`) or calling
  `get_historical_prices/4` with `"1w"` or `"1M"` now reach real venue data where they
  previously received `{:error, {:unsupported_timeframe, …}}`. Neither width gets the
  pre-flight `{:error, {:range_unavailable, …}}` the other seven do — see
  `DpExchange.Gemini.Rest`'s moduledoc for why, and what a caller sees instead (a real,
  filtered, possibly-empty result rather than a named refusal).

### Fixed

- **`dp_exchange_core` was pinned to `~> 0.1.48`, but `WsDecode.to_order_book_delta/2`
  calls `Types.OrderBookDelta.new/1`, which Core has only defined since `0.1.53`.**
  `OrderBookDelta.new/1` is a plain function call, not a struct literal, so a resolution
  below 0.1.53 compiles with a warning rather than an error and only raises
  `UndefinedFunctionError` the first time a `depth`/`depthFast` frame decodes — the same
  failure shape already found and fixed in `websockex`'s `~> 0.4` pin across this family
  (`dp_exchange_webull` 0.2.20). `~> 0.1.48` passed every test here because CI always
  resolves the newest allowed Core (0.1.68, per `mix.lock`); a consumer whose own
  dependency graph forced 0.1.48–0.1.52 would not. Raised to `~> 0.1.53`. Found in a
  family-wide audit of declared-vs-actual dependency floors.

  A prior commit ("Move to dp_exchange_core 0.1.68") bumped only `mix.lock`'s resolved
  version, not this floor — it correctly noted `no_venue_contact` and the
  `market_status/1` exemption did not apply here, but the `mix.exs` constraint itself
  was never audited against what this package's own code already required.

  A new test in `ws_channels_test.exs` asserts the resolved Core defines
  `Types.OrderBookDelta.new/1`, so a future loosening of this pin without a matching
  code change fails here first, not only for a consumer.

- **This corrects a mislabel introduced by the "`Fake` was not equivalent to the real
  path…" entry below: `{:error, {:unsupported_auth_scheme, nil}}` for genuinely absent
  credentials was the wrong label, even though moving that case out of `:refused` was
  correct.** That entry fixed a real defect — `Fake` answering the venue's own permanent
  `:refused` for a credential that never left this package — but the replacement label
  claimed the wrong thing: `nil` here is not a SCHEME the venue rejected, it is the
  absence of one, because nothing credential-shaped was supplied and no `:auth_scheme`
  was named. `Auth.headers/5`'s catch-all could not tell "you asked for an unsupported
  scheme" apart from "you asked for nothing at all", so both fell through to the same
  `:unsupported_auth_scheme` tuple. A caller keying off the label — as
  `dp_crypto_management` does — read this as "Gemini does not support this
  authentication method" when the true condition was "no credential was given to sign
  with", the same shape every other venue in this family reports as
  `{:missing_credentials, venue}`.

  `Auth.headers/5` now answers `{:error, {:missing_credentials, :gemini}}` when `scheme`
  is `nil`, before falling through to the catch-all — `:unsupported_auth_scheme` is now
  reserved for a scheme actually named (a caller's own `:auth_scheme`, since
  auto-detection never produces one this module does not implement) and for `:ambiguous`
  (both header families present), which really is a scheme this module declines to
  resolve. `Fake`'s `authenticated_venue_faithful/2` mirrors the same split, so the fake
  still matches the real path exactly rather than re-diverging. Every test pinned to the
  old `{:unsupported_auth_scheme, nil}` shape (`auth_test.exs`, `fake_parity_test.exs`,
  `fake_test.exs`, `fake_injection_test.exs`, `private_test.exs`, `clearing_test.exs`,
  `edge_cases_test.exs`, `gemini_delegation_test.exs`) now asserts
  `{:missing_credentials, :gemini}` instead.

- **The socket's own crash took the whole `Feed` down with it, silently discarding every
  subscription this feed had ever been given.** `ensure_socket/1` calls `Socket.
  start_link/1` from inside `Feed`'s own callback, which links the socket to `Feed` the
  way `start_link` always does. `Feed` never called `Process.flag(:trap_exit, true)`, so
  a socket that exited abnormally — an exception inside a WebSockex callback, or
  anything that killed the socket pid directly — sent an untrappable `EXIT` signal along
  that link and crashed `Feed` too. `DpExchange.Gemini.Supervisor` then restarted `Feed`
  from the *static* `opts` it was given at tree-start, which never carry a consumer's
  later `subscribe/3` calls: a single socket crash cost every symbol this feed was ever
  asked for. Found by a 2026-09-07 supervision audit — proven by linking a real process
  into a running `Feed` the way `ensure_socket/1` does and killing it with
  `Process.exit(pid, :kill)` (not `:normal`, which a non-trapping process ignores),
  which crashed `Feed` before this fix and does not after.

  `Feed` now traps exits. A crashed socket clears `state.socket` and resets
  `delivering_by_kind` (this venue has one socket carrying both streamable kinds, so a
  crash costs both), reports a `:link_down` `Core.Notice`, and immediately calls the same
  `resubscribe/1` the periodic timer already uses — reconnecting and resending `wanted`
  right away rather than waiting out the next 60-second tick. The periodic resubscribe
  itself also gained a matching fix: previously it did nothing at all when `state.socket`
  was `nil`, even with symbols still `wanted` — now it dials a fresh socket first when
  that happens, which is what actually lets a crashed connection recover if the immediate
  reconnect above did not succeed on the first try.

- **A refused subscription reported `:coverage_change` instead of `:refusal`.** A non-200
  subscribe acknowledgement is the venue's own word about a subscription it received and
  declined — `Core.Notice`'s own moduledoc defines `:refusal` as "a symbol the venue will
  not carry", exactly this case, and `dp_exchange_webull`'s `Feed` already reports the
  identical condition (`INVALID_SYMBOL`) as `:refusal`. `:coverage_change` is the generic,
  unexplained resubscribe-failure shape this venue does not have here. Found by a
  cross-package audit comparing notice-kind usage for equivalent conditions across all
  five venues.

- **`child_spec/1` did not declare `type: :supervisor`, so OTP defaulted it to `:worker`**
  — which also defaults `:shutdown` to `5_000`ms instead of `:infinity`. A consumer
  terminating this child gave the whole nested tree (socket, rate limiter, and everything
  under them) only five seconds to shut down gracefully before `:kill`, rather than
  letting it unwind on its own terms. Invisible to any single-package review, and found
  only by diffing `child_spec/1` across all five venue packages against each other;
  `dp_exchange_schwab` was the only one that already declared it.

### Added

- **`coverage_by_kind/1` implemented — `dp_exchange_core` 0.1.48's optional callback.**
  `coverage/1` answers one boolean per symbol regardless of which of this venue's two
  streamable kinds produced it, which is the same collapse that hid Coinbase's
  `level2`/`ticker` split behind a truthful `:stream` (DpCryptoManagement's issue #22).
  Gemini's `@bookTicker` stream carries both `:quotes` and `:top_of_book` on one wire, but
  the two remain independent facts: a frame always yields a `Core.Types.TopOfBook` when it
  parses, and yields an accompanying `Core.Types.Quote` only when that same frame also
  carries a last-traded price — so a symbol can quote continuously while never once
  trading, and `coverage/1` alone cannot tell that apart from full health.

  `Feed` now derives kind strictly from the delivered struct's own type — never from a
  channel name or the `wanted` subscription set — and `coverage/1`'s own map is derived
  from the same per-kind state, so the two cannot drift apart by construction. `Fake`
  reports `:quotes` honestly (the only kind its in-memory `subscribe/2` ever pushes) and
  `:top_of_book` as a declared-but-empty key, matching the real adapter's key set without
  claiming delivery it does not simulate. Verified against this venue's actual delivery
  mechanics: a symbol delivering only a top-of-book update is realistic and is tested; the
  reverse (`:quotes` with no `:top_of_book`) does not occur through the real socket, since
  a `Quote` is only ever built alongside a `TopOfBook` from the same frame.

- **`Fake` wired to `Core.FakeInjection` — DpCryptoManagement's issue #14.** Every
  function with a real success path (not an unconditional `Venue.not_supported()`) now
  checks a queued or always-set outcome first: `get_price/2`, `get_top_of_book/2`,
  `get_order_book/2`, `get_trades/2`, `quantization/1`, `get_funding/2` and
  `get_contract_stats/2` support per-symbol targeting; the remaining 34 functions with
  real logic — balances, orders, staking, conversion, transfers, withdrawal, custody and
  account management among them — support whole-call injection. `authenticated/1` also
  honours `FakeInjection.credentials_bypassed?/1`, letting a wiring-only test skip the
  venue-faithful `{:refused, :missing_credentials}` default without changing it for
  anyone who doesn't opt in. `subscribe/2`, `unsubscribe/2` and `update_symbols/2` are
  deliberately not wired — each takes a symbol list in one call, which whole-call
  injection cannot express partial failure for. Follows the reference implementation
  shipped in `dp_exchange_robinhood`.

- **`DpExchange.Gemini.live?/1`** — whether the environment `opts` resolves to moves real
  money, resolved through the same precedence every call here uses. Meant as a check a
  caller makes of itself before a money-moving call: `live?(environment: :sandbox)` is
  `false`; `live?([])` is `true`, since `:production` is the default. Surfaces
  `DpExchange.Gemini.Environment.live?/1`, which existed already but had no caller
  anywhere in this package's own `lib/` — found by `Core.AdapterContract`'s "16. internal
  wiring" assertion, checked against a local `dp_exchange_core` checkout ahead of its next
  release (this package's own dependency pin stays at `~> 0.1.48` for this change). This
  is the case that assertion's own moduledoc calls out as legitimate public surface the
  facade never offered, not dead code.

### Removed

- **`WsChannels`'s `all/0`, removed.** Returned every channel name the venue's
  AsyncAPI document defines; nothing in this package's own `lib/` ever called it —
  `address/2` and `per_symbol/0` both read the underlying `@channels` attribute directly,
  and the conformance suite this package's tests do not run against itself. Found by
  `Core.AdapterContract`'s "16. internal wiring" assertion. **Breaking** for anyone who
  called it directly; it was never reachable through the facade. `WsChannelsTest` now
  checks the same twenty-two-channel-catalogue facts through `requires_credential?/1`,
  which every known channel answers and no test-only accessor was needed for.

### Fixed

- **`capabilities/0` declared `has_staking: false` and `supports_margin: false` while six
  staking endpoints and three margin endpoints were already `:experimental` in the SAME
  declaration's endpoint map** — a declaration contradicting itself, found in the
  2026-09-06 documentation-accuracy sweep. **This is a behaviour change for a consumer
  routing on either flag**: `has_staking` and `supports_margin` are now `true`, and
  `max_leverage` is `Decimal.new("5")`, the venue's own published ceiling. The endpoints
  genuinely work: `get_staking_rates/1` — the one public endpoint in this set — was
  reprobed live against `api.gemini.com` and returned real provider rates; the other five
  staking endpoints and all three margin endpoints are authenticated and this repo holds
  no credentials to probe them with, so their inclusion rests on Gemini's own OpenAPI
  paths and response shapes, not a live call, and `capabilities/0`'s `measured_against`
  says so explicitly rather than implying otherwise. Gemini gates both features by account
  eligibility (Eligible Contract Participant status for margin, jurisdiction for staking
  assets) the same way it gates order placement by KYC tier — an account entitlement, not
  a statement that the venue or this package lacks the feature, so it does not belong in
  this declaration. See `usage-rules.md`'s new section for the full account-eligibility
  caveat.

- **`Fake` was not equivalent to the real path on several classes of refusal — the "less
  capable is allowed, differently capable is not" rule was broken, not just the one
  reported instance.** Found and fixed in the 2026-09-06 real/fake parity sweep, with
  pinned tests in the new `fake_parity_test.exs` so none of these can drift back silently:

    * `get_historical_prices/4`'s `{:error, {:range_unavailable, tf, …}}` omitted
      `requested:`, which `Rest.get_historical_prices/4` always carries — a consumer's
      tier-1 test asserting the documented shape passed here and would have failed
      against the real venue.
    * **The credential gate answered `{:refused, :missing_credentials}` for every missing
      or malformed credential, everywhere in `Fake` — around three dozen functions.** The
      real path (`Auth.headers/5`, called from `Private.post/4`) answers `{:error,
      {:unsupported_auth_scheme, nil}}` with no credentials at all and no scheme named,
      `{:error, {:missing_credentials, scheme}}` when a scheme is known but its fields are
      incomplete, and `{:error, {:unsupported_auth_scheme, :ambiguous}}` when both header
      families are present — never `:refused`, which the real adapter reserves for the
      venue's own 401/403 body. `authenticated/2` now mirrors `Auth.headers/5`'s exact
      decision tree, including a caller-named `auth_scheme` opt overriding
      auto-detection, and every call site threads `opts` through to it.
    * **Every "symbol not carried" refusal used the same invented `:not_listed` atom**,
      which appears nowhere in the real vocabulary. Each now matches the specific
      endpoint behind it: `:invalid_symbol` for `get_order_book/2`, `quantization/1` and
      `place_order/3` (Gemini's JSON `InvalidSymbol` reason, live-confirmed for
      `quantization/1`); `{:unknown_reason, text}` for `get_price/2`, `get_top_of_book/2`
      and `get_historical_prices/4` (measured live, plain-text 4xx bodies, not JSON).
    * **`get_trades/2` never refused an unlisted symbol at all** — more capable than
      `Rest.get_trades/2`, the forbidden direction. It now refuses, measured live against
      `GET /v1/trades/{symbol}`.
    * **`place_order/3` validated `order_type` and `time_in_force` independently**, so it
      accepted combinations the venue's own "at most one execution option" rule refuses —
      `order_type: :post_only, time_in_force: :fok`, or any option on a `:stop_limit`
      order. `Private.order_wire/2` is now a shared, exposed (`@doc false`) function both
      `Private.place_order/3` and `Fake.place_order/3` validate against, the same pattern
      `Rest.refusal_reason/1` already uses for the refusal vocabulary shared between
      `Rest` and `Private` — one implementation rather than two copies that can drift.

- **A differential depth frame (`@depth`/`@depthFast`) was delivered as the raw, undecoded
  venue JSON — `{:depth_update, message}` — instead of a value in the contract's own
  shape.** `WsDecode.depth_changes/1` decodes exactly this frame into `{price, quantity}`
  levels and has done since the channel was added, but `Socket`'s `depthUpdate` handler
  never called it: it forwarded the raw map straight to subscribers. `Core.
  AdapterContract`'s new "16. internal wiring" assertion — checked against a local
  `dp_exchange_core` checkout ahead of its next release, since this package's own
  dependency pin stays at `~> 0.1.48` for this change — is what found the disconnect:
  `depth_changes/1` had no caller anywhere in this package's own `lib/`. This channel is
  not requested by default (`Feed` only ever asks for `@bookTicker`), so no consumer using
  this package as documented was affected today, but
  the handler was live and reachable the moment anything called `Socket.subscribe/3` with
  `:depth` or `:depth_fast` directly, and would have handed that caller unparsed strings
  under an undocumented tuple shape rather than `Decimal` values under a contract type.
  Now decoded through a new `WsDecode.to_order_book_delta/2`, built on `depth_changes/1`,
  into `dp_exchange_core`'s `Core.Types.OrderBookDelta` — a type added to Core specifically
  so a venue streaming deltas has a non-accumulated shape to hand back, after
  `dp_exchange_coinbase`'s `Socket` was found rebuilding a full book in-process for exactly
  this reason (~22,800 bid levels for one symbol, measured on a consumer's live node).

- **`Socket`'s `bookTicker` handler duplicated `WsDecode.to_top_of_book/3`'s construction
  of `Core.Types.TopOfBook` inline**, rather than calling the decoder — a second
  implementation of the same decode, free to drift from the one `WsDecode`'s own tests
  actually exercise. Found the same way as the depth defect above: `to_top_of_book/3` had
  no caller in `lib/`, despite being fully written, documented and tested in isolation.
  Now called directly; no behavioural change, since both implementations decoded the same
  fields the same way.

- **A per-account channel given a non-empty symbol list subscribed to nothing, silently,
  and reported success.** `WsChannels.address/2` already refuses this shape —
  `{:error, {:channel_takes_no_symbol, channel}}` — but `Socket.streams/2`'s
  comprehension silently drops any address that fails to build, so `Socket.subscribe(pid,
  ["BTC-USD"], :orders_account)` built zero frames and `send_rpc/3`'s `[]` clause answered
  plain `:ok`. `WsChannels.per_symbol/0` had a matching defect: written, documented, and
  never called from anywhere in `lib/`. `subscribe/3` and `unsubscribe/3` now check
  `per_symbol/0` before reaching `streams/2` at all, answering
  `{:error, {:channel_takes_no_symbol, channel}}` up front. A channel `WsChannels.
  requires_credential?/1` marks private is refused the same way, with `{:error,
  {:credential_required, channel}}` — this socket never authenticates a connection, so a
  private channel could previously only ever fail at the venue, one round trip later, and
  `requires_credential?/1` had exactly the same "no caller in `lib/`" defect as
  `per_symbol/0`. Neither of these channel shapes is reachable through the public facade
  today (`Feed` only ever requests `:book_ticker`), so no consumer was affected.

- **`Environment.validate!/1` carried its own literal `[:production, :sandbox]` guard — a
  second, hand-copied statement of exactly what `Environment.known/0` already declares.**
  `known/0` had no caller in `lib/` and could have drifted from the guard silently if
  either were updated alone; `validate!/1` now checks membership in `known()` instead, so
  there is one place this package's set of recognised environments is written down.

- **`SymbolFormat.to_canonical_symbol/1` and `to_exchange_symbol/1` read the `@mapping`
  module attribute directly, bypassing `mapping/0`** — the same accessor `quotes/0` and
  `capabilities/0`'s `supported_quotes` already read through. No behavioural change
  (`mapping/0` returns the same attribute), but `mapping/0` had no caller in `lib/` before
  this — its own moduledoc's claim that it exists "so the conformance suite can drive
  `CanonicalPair` with it" was the whole reason, and a test is not a caller `Core.
  AdapterContract`'s "16. internal wiring" assertion counts.

- **A 404 on a symbol-scoped market-data GET was reported as a retryable error, not the
  permanent refusal it is.** Measured live 2026-09-06: `GET /v1/pubticker/{symbol}` and
  `GET /v1/fundingamount/{symbol}` both answer 404 for a symbol the venue does not carry
  — `/v1/pubticker` names the condition in plain text (`'X' does not have available data
  yet`) — while every other status this module's `get_with_headers/2` did not recognise
  fell to the generic `{:error, {:exchange_error, …}}` clause. That clause is the shape
  this family reserves for a failure worth retrying; a permanently unlisted symbol read
  as one forever. 404 now takes the same `{:refused, reason}` path as 400 on every
  symbol-scoped read (`get_price/2`, `get_top_of_book/2`, `get_historical_prices/4`,
  `get_order_book/2`, `get_trades/2`, `get_funding/2`, `next_funding_timestamp/2`,
  `get_contract_stats/2`, `quantization/1`).

- **A refusal body that was not JSON collapsed to a bare `{:refused, :refused}`, discarding
  the venue's only stated reason.** Measured live 2026-09-06: `/v2/candles/{symbol}/{width}`'s
  400 body is plain text (`"Supplied value 'X' is not a valid symbol"`), not the
  `{"reason": …}` shape every other refusal in this package carries. `Rest.refusal/1` and
  `Private.refusal/1` both pre-decoded the body through the same helper their 2xx success
  path uses, whose fallback for unparseable JSON is `%{}` — losing the text before
  `Rest.refusal_reason/1` ever saw it, even though that function's own moduledoc states the
  opposite intent ("a reason NOT in that set keeps the venue's own words as data"). Both now
  pass the raw body to `refusal_reason/1`, which decodes it itself and keeps the text as
  `{:unknown_reason, text}` when it is not JSON; a genuinely empty body still degrades to
  the plain `:refused` atom, since there is nothing in it worth keeping.

- **`get_trade_history/2`'s `:since` and `:limit` reached the venue as `to_string/1` output
  instead of the venue's own units.** Every other filtered read in `Private` (`get_orders/2`
  with `history: true`, `get_transactions/2`, `list_custody_fees/2`, `list_accounts/2`, the
  staking history/reward reads) converts a `since:` `DateTime` to Unix milliseconds before
  it goes on the wire — `/v1/mytrades`'s own request examples confirm the unit
  (`timestamp: 1591084414000`). `get_trade_history/2` alone reached `maybe_put/3` instead,
  which stringifies whatever it is handed: a `DateTime` became `"2026-08-28 17:00:01Z"` on
  the wire, a shape the venue's `timestamp` field does not parse, so the filter silently
  narrowed nothing rather than erroring or filtering correctly. `:limit` had the matching
  defect for `limit_trades`, sent as `"100"` instead of the documented integer `100`. No
  test in this package's suite ever passed a `DateTime` to `get_trade_history/2`'s `:since`,
  which is how this shipped unnoticed. Now uses `put_present/3` and `timestamp_param/1`,
  matching `get_orders/2`'s `history_params/1`.

- **`get_positions/2` carried a position's `symbol` in whatever case the venue's response
  happened to use, instead of the canonical uppercase form every other reader in this
  package produces.** The venue's own `/v1/positions` example sends `"btcgusdperp"`
  (lowercase, the same case `/v1/symbols` uses); `to_position/2` passed `row["symbol"]`
  straight onto the struct unchanged, so a real position arrived as `symbol: "btcgusdperp"`
  beside `to_order/1`'s uppercase form for the identical family of endpoints. Every test
  fixture in this package wrote `"BTCGUSDPERP"` by hand and none of them ever asserted on
  `position.symbol`, so the venue's actual casing was never exercised. Now reads the symbol
  through `SymbolFormat.to_canonical_symbol/1`, the same conversion `to_order/1` already
  applies — a perpetual takes the `:nomatch` path through `CanonicalPair.to_canonical/2`
  and comes back uppercased and unsplit, matching `Fake`'s `"BTCGUSDPERP"`.

- **The periodic resubscribe's own failure path was silent — the same shape of defect the
  resubscribe timer itself was built to close (G5, above).** `resubscribe/1`'s `{:error,
  reason}` branch reached only a `Logger.warning`; `grep -n "Notice.new(" lib/dp_exchange/gemini/feed.ex`
  matched nothing in this file before this fix. A consumer whose reconnect kept failing to
  resubscribe — a venue outage, a stale socket the venue silently stopped honouring — had
  no facade-level way to learn it, the same "recovered from a quiet chart, or not at all"
  gap G5 exists to close for the reconnect itself.

  The discovery route is DpCryptoManagement's issue #21, the poll-feed sibling case:
  `dp_exchange_core`'s `Core.PollingFeed` answered nothing for hours while its own
  "delivered NOTHING" log line sat ungrepped, and its fix established the
  `notice_state: :ok | :dead` latch this package now borrows — a `Core.Notice` fires on
  the transition INTO failure and a recovery notice fires on the transition back OUT,
  never once per tick for as long as an outage lasts. `dp_exchange_coinbase`'s `Feed`
  established `:coverage_change` as the kind for this family's sibling shape — a channel
  subscribe that exhausted its retries without ever becoming delivery — but its own notice
  there is one-shot, with no recovery counterpart, because that retry chain either
  succeeds silently or is left for the next unconditional cycle. This module's resubscribe
  runs forever on a fixed timer rather than a bounded retry chain, so the stricter,
  `PollingFeed`-shaped latch applies: a new `resubscribe_notice_state` field tracks the
  last attempt's outcome, a `:warning` notice fires once on the first failure after a
  success (or after boot), and an `:info` recovery notice fires once on the first success
  after a failure. The `Logger.warning` is unchanged and still fires on every failing
  tick — only a consumer-visible `Notice` is new, and it is deliberately quieter than the
  log beside it. A dead socket or an empty `wanted` set (nothing attempted) touches neither
  the log nor the latch, matching the pre-fix behaviour for that branch exactly.

- **`:rate_limit_blocking` was unreachable on every REST call this package makes —
  family-wide gap, DpCryptoManagement's issue #23.** `Core.HttpClient.check_rate_limits/1`
  reads this option to choose `acquire/3` (wait for capacity) over fail-fast `check/3`,
  and its own error message on a self-inflicted throttle tells a caller to set it — but no
  caller could, on this venue: `Rest.request_opts/1` and `Private.request_opts/1` both
  stripped it from their forwarded-options allowlist before it ever reached
  `Core.HttpClient`. The same defect (`dp_exchange_webull`'s issue #23,
  `dp_exchange_robinhood`'s issue #16) audited across the rest of the family; this venue
  was one of four still carrying it.

  Both allowlists now forward `:rate_limit_blocking`, proven with a recording rate limiter
  that records which of `acquire/3` / `check/3` was actually called — not merely that the
  keyword survives the allowlist. **Not defaulted anywhere in this package**, unlike
  `dp_exchange_webull`'s `Feed` and `dp_exchange_robinhood`'s `Feed`: this venue's own
  periodic resubscribe (`DpExchange.Gemini.Feed`'s unconditional 60s re-issue) sends
  WebSocket frames, not HTTP, so there is no rate-limited background replay here to
  justify choosing a default on a caller's behalf. A caller that wants blocking opts in
  explicitly.

- **Decoding a venue refusal could exhaust the VM's atom table and kill the whole BEAM —
  family-wide defect sweep, G7.** `refusal/1` in both `Rest` and `Private` built its result
  with `String.to_atom(Macro.underscore(reason))`, where `reason` comes straight out of
  Gemini's own JSON error body. Atoms are **never garbage collected** and the table is
  finite (default ~1,048,576): a venue emitting unbounded distinct reasons — through error
  variety, a changed error format, anything this package does not control — mints a
  permanent atom every time and eventually takes down the entire node. These packages run
  *inside* a consumer's application, so that is the consumer's whole system, not just this
  venue.

  `mix sobelow` had been reporting it as `DOS.StringToAtom` all along, and it was waved
  through twice in one day as a "pre-existing, unrelated, low-confidence warning". It was
  none of those three.

  Fixed by writing the recognised refusal vocabulary down at compile time
  (`@refusal_reasons`) and mapping against it, so an atom can only ever come from a fixed
  set — the same discipline `Core.FakeInjection` already adopted deliberately for this
  exact class. Every reason callers already match on keeps its existing atom, unchanged.
  An **unrecognised** reason now returns `{:unknown_reason, reason}`, keeping the venue's
  own wording rather than being flattened to a bare `:refused`: the list is deliberately
  not exhaustive (Gemini adds reasons without notice), so it has to degrade legibly rather
  than silently. The duplicate copy in `Private` now delegates to the one implementation —
  it had to be found and fixed twice, and could as easily have been fixed in only one.

  Regression test asserts `:erlang.system_info(:atom_count)` is unchanged across fifty
  novel reasons, because the old return value looked perfectly reasonable the entire time
  the bug was live.

  `@refusal_reasons` itself was reviewed once more before landing: it had picked up three
  plausible-sounding entries (`RateLimit`, `EndpointNotFound`, `InsufficientFunds`) with no
  vendor documentation and no live measurement behind any of them, while missing four codes
  Gemini's own error table actually documents (`MissingApikeyHeader`, `MissingPayloadHeader`,
  `MissingSignatureHeader`, `AmbiguousAuthentication`). The guessed three were removed and
  the documented four added — every entry in the map now traces to either
  `docs/reference/gemini/rate-limits-and-auth.md` or a live measurement recorded elsewhere
  in this module's own docs, nothing asserted from how a reason *sounds*.

- **`get_staking_rates/1` had `asset` and `provider_id` swapped, and read a field that does
  not exist — family-wide defect sweep, G1+G2.** Re-verified live 2026-09-05:
  `GET https://api.gemini.com/v1/staking/rates` returns
  `{"<provider-uuid>": {"ETH": {...}, "SOL": {...}}}` — the outer key is a **provider
  UUID**, the inner key is the **asset**. This package assumed the reverse, so every
  `StakingRate` it built carried an upcased UUID as `:asset` and a real asset symbol as
  `:provider_id`. Gemini's own OpenAPI names the nesting the same way — `StakingRateResponse`
  nests a `StakingRateProvider` under "Provider UUID Keys", which itself nests "Currency
  Symbol Keys" — so the swap was checkable without a live call and wasn't: the test fixture
  was keyed the same wrong way the code assumed, which is exactly why it passed. The same
  live payload also showed `:deposit_limit_usd` reading `depositLimitUsd`, a field the venue
  does not send — the real field is `depositUsdLimit`, and every row's cap was silently
  `nil`. Both fixed together; the fixture is rewritten to the captured shape rather than to
  either assumption.

- **`networks_for_asset/2` was documented "Public" and could not succeed for any consumer;
  `list_networks/2`'s network direction `POST`ed to a route the venue only serves as
  `GET` — family-wide defect sweep, G3+G4.** Re-verified live 2026-09-05:
  `GET /v2/network/BTC` with no credentials returns `401 MissingSecurityHeaders`, and the
  vendor's OpenAPI requires `apiKeyAuth`, `signatureAuth` and `payloadAuth` on it — `Rest`
  never aliases `Auth` and sends no credentials anywhere, by design, so this direction was
  dead from the day it shipped. Independently, `list_networks(nil, network: …)` sent
  `POST /v2/networks/{network}/assets`; the vendor documents that route as `GET`
  (`operationId: getAssetsForNetwork`) — there is no POST form. Together the two bugs meant
  **both directions of network discovery were dead**, on the one call whose own docstring
  warns that a wrong network produces an address on a chain this venue does not credit.
  Both now go through `Private.list_networks/2`'s `signed_get/3` — the asset direction moved
  out of `Rest` entirely, since it was never really public and `Rest` has no way to sign a
  request; the network direction now asks `GET` instead of `POST`.

- **No resubscribe after a WebSocket reconnect — a silent coverage collapse with no
  error — family-wide defect sweep, G5.** WebSockex reconnects a dropped socket on its
  own; `Socket.handle_connect/2` only emitted a `:link_up` notice, and `Socket`'s own state
  (`%{subscriber:, request_id:}`) carried no memory of what had been subscribed — there was
  nothing to resend even if it tried. `Feed`'s `wanted` `MapSet` was written on every
  `subscribe/3` and read by nothing (confirmed by grep). The sequence a consumer actually
  saw was `:link_down` then `:link_up` — which reads as "recovered" — followed by silence
  until someone noticed a quiet chart. Same incident class the sibling
  `dp_exchange_coinbase` package already carries a fix for; adapted here rather than
  reinvented. `Feed` now re-issues its `wanted` set on a 60-second timer, unconditionally —
  not gated on detecting a reconnect, because a reconnect this process never learns about
  (a supervisor restart of `Socket`, for instance) is indistinguishable from one it does.

  Also fixed alongside it: `ensure_socket/1` calls `Socket.start_link/1` synchronously
  inside `handle_call`, and `Feed`/`SandboxFeed` are named, shared processes — the whole
  blocking window that connect can take is borne by every other consumer's `subscribe/3`,
  `unsubscribe/2` and `coverage/1` queued behind it. The connect was never actually
  unbounded, which was the first, wrong diagnosis of this: `Socket.start_link/1` passed no
  opts to `WebSockex.start_link/4` at all, so it silently inherited `websockex`'s own
  general-purpose defaults — measured from the vendored dependency,
  `socket_connect_timeout: 6_000`ms and `socket_recv_timeout: 5_000`ms
  (`deps/websockex/lib/websockex/conn.ex:10-11`) — rather than choosing them. 6s + 5s of
  connect, plus one `send_frame` for the subscribe that follows (up to 5s), is 16s against
  `Feed`'s own 15s `@call_timeout`: already over budget before any other overhead in that
  call. `Socket.start_link/1` now sets `:socket_connect_timeout` (3s) and
  `:socket_recv_timeout` (2s) explicitly, chosen against that same budget — 3s + 2s + 5s is
  10s, leaving 5s of headroom — and both remain overridable through `opts`, threaded from
  `Feed.start_link/1` through to `Socket.start_link/1` alongside `:url` and `:environment`.

- **`Feed.fan_out/2` crashed on a subscriber registered by name — DpCryptoManagement's
  issue #15, same defect found on the sibling `dp_exchange_coinbase` package.**
  `subscribe/2`'s `to:` option accepts any value, and `fan_out/2` called
  `Process.alive?/1` on it directly — which only accepts a pid and raises on anything
  else. A consumer registering itself under a name (ordinary OTP practice) and handing
  that name to `to:` crash-looped the whole `Feed` GenServer on every delivery. Fixed by
  resolving a subscriber (pid or name) to a pid first, treating an unregistered name the
  same as a dead pid: silently skipped, never a crash.

- **`Decimal.new/1` raised on a malformed venue field, and it was reproducible in
  production.** `dp_crypto_management` filed the same defect against `dp_exchange_webull`
  (issue #3); auditing every copy of the pattern in this package found it live and
  triggerable here too. A 347-symbol subscribe against production `wss://ws.gemini.com` —
  this package's own venue socket, at the scale a real consumer runs — crashed the
  connection within seconds on a `bookTicker` frame carrying `""` for a bid.

  Every `decimal/1` helper (`rest.ex`, `socket.ex`, `private.ex`) now parses with
  `Decimal.parse/1`, requiring the whole string be consumed, matching the idiom
  `ws_decode.ex` already used. Re-ran the same 347-symbol live subscribe after the fix:
  **347 of 347 delivered, zero crashes, in 20 seconds.**

- **A second, quieter defect the first fix would otherwise have introduced**: the lenient
  parse turning a malformed price into `nil` instead of raising would have let a `Quote`
  with `price: nil` reach a subscriber — `@enforce_keys` does not check that a value is
  non-nil, only that the key was given. `get_price/2`, `get_trades/2`, `get_fx_rate/3` and
  the socket's own last-trade delivery now refuse the record instead
  (`{:error, {:invalid_decimal, field, value}}`), rather than silently delivering a Quote,
  Trade or FxRate with a fabricated-looking `nil` in a field the type promises is real.

### Documentation

- **`usage-rules.md` twice told a consuming agent that every authenticated endpoint here
  returns `{:error, :not_supported}`** — "Balances, orders, fees, transfers and trade
  history are yours to implement against your own auth" and, in "What this package does
  not do", "the host authenticates, so balances, orders, fees, transfers and trade
  history all return `{:error, :not_supported}`." Both were false the day they were
  written: `Private` (~2,400 lines) implements all of them, and `capabilities/0` has
  declared `get_balances/2`, `get_orders/2`, `place_order/3`, `get_fees/2`,
  `get_transfers/2`, `get_trade_history/2`, `get_staking_balances/1` and the rest of the
  account surface `:experimental` since 2026-08-28 — verified again here with
  `mix run -e` against the live module, not read off the source. The document
  contradicted itself in the same breath: its own sections on `stake/3`, `unstake/3` and
  clearing orders correctly walk through using that same authenticated surface. The
  detailed how-to-use sections were right; the two blanket "not_supported" claims were
  wrong, and are now corrected to say what this package actually does — signs a request
  you hand it credentials and a scheme for, obtains and stores neither. Left unfixed,
  a consuming agent reading this would have concluded Gemini has no authenticated surface
  and rebuilt an already-implemented API against its own auth layer, the inverse of the
  Robinhood defect. Family-wide defect sweep, G6.

  Also found and fixed in the same pass: `usage-rules.md` still said
  `supported_instrument_types: [:spot]` under "Perpetuals are excluded", stale since
  perpetuals landed above in this same file — `capabilities/0` has declared
  `[:spot, :perp]` since 2026-09-01. Corrected to name the perpetuals endpoints instead of
  a capability list the venue section had already outgrown.

- **The `:unsupported` list is now split.** `venue_does_not_serve/0` names the 22 endpoints
  that are Gemini's own absence — options, watchlists, replace/preview, position closing —
  each with the source and date behind it; three stay under `@not_ported` because they are
  the venue's surface and this package's backlog.
- **`README.md` states what the contract covers** — 62 of 87 callbacks `:experimental`, the
  best-covered venue in the family.
- **`docs/reference/gemini/endpoint-inventory.md`'s counts refreshed.** It read "18%" until
  this release; the vendor-side page counts had not moved, this package's coverage had.

### Documentation

- **Every negative this package makes is audited** —
  `docs/reference/gemini/negative-claims.md`, thirteen claims with the source and date
  consulted for each. All hold, including the two that are the venue's own words: no market
  orders ("they provide you with no price protection") and no plain stops.

  **This venue is where the family learned the rule's other half.** Every other package
  learned to check negatives; Gemini is where a *documented, positive* claim — a socket URL
  the vendor still published — turned out to be false. A claim about a venue is only as
  current as the last time someone looked, whichever way it points.

  The audit also records a divergence worth keeping: Gemini's own error table lists
  `MissingApikeyHeader` at **400**, and the live environment returns **401**
  `MissingSecurityHeaders` (measured 2026-08-28).

- **`supported_instrument_types` gains `:perp`.** The venue's perpetuals surface was always
  there; the package's claim of `[:spot]` was a statement about the package that had stopped
  being true.

- **`usage-rules.md` gains everything this release added** — the sign convention on a short,
  the three staking numbers and which two survive, clearing's confirm-restates-everything
  rule, the shortname that is not the name you sent, the refresh token that rotates, and why
  the spreadsheet reports come back as bytes.

- **`AGENTS.md` gains a pointer** to this package's own `usage-rules.md`.

### Changed

- **Core dependency moves to `~> 0.1.36`**, and `place_orders/3` is declared **absent with
  the reason**: this venue places one order per request. A batch is one request the venue
  accepts or rejects as a unit, and a caller placing several here calls `place_order/3`
  several times and reconciles the outcomes itself.

### Added

- **Account administration and the OAuth token lifecycle** — `create_account/1`,
  `rename_account/3`, `list_accounts/1`, `get_roles/1`, `refresh_access_token/3` and
  `revoke_access_token/1`.

  **The name you send is not the name you address by.** `/v1/account/create` takes a display
  name and answers with a kebab-cased *shortname*, and that shortname is what every other
  endpoint's `account` parameter takes. A caller that kept what it sent would address the
  wrong subaccount, or nothing.

  **`rename_account` touches two different things.** `opts[:name]` is the display name;
  `opts[:shortname]` is the string other endpoints address by, and changing it changes how
  the account is reached. Neither given is `{:error, :nothing_to_rename}` rather than a call
  that changes nothing and reports success.

  **`list_accounts/1` caps at 500 and does not paginate** — the venue's `limit_accounts` is
  both maximum and default, and a larger group comes back truncated with nothing to say it
  was. There is no cursor to follow, so it is stated rather than worked around.

  **`get_roles/1` answers with three booleans, not one role**, because `Fund Manager` and
  `Trader` combine and `Auditor` combines with nothing.

  **`refresh_access_token/3` is credential use, not consent.** The browser redirect that
  obtains the first code belongs to the host; refreshing a token the host already holds is
  the same category as Schwab's `Auth.refresh/2`. It posts a **form** to
  `exchange.gemini.com/auth/token` — a different host from every other endpoint, and the same
  URL the host's initial exchange posts to, separated only by `grant_type`. That is the
  concrete case for why the package/host split cannot be read off a path.

  **The response rotates the refresh token**: a new one comes back and the old stops working,
  so a caller that stores only the access token has a session that ends at the next refresh.

  `revoke_access_token/1` **requires an OAuth token** and refuses an API key — an
  API-key-signed call there would revoke nothing and come back shaped like success.

- **Clearing, all eight endpoints**: `create_clearing_order/2`,
  `create_broker_clearing_order/2`, `get_clearing_order/2`, `cancel_clearing_order/2`,
  `confirm_clearing_order/3`, `list_clearing_orders/1`, `list_clearing_brokers/1` and
  `list_clearing_trades/1`.

  **A clearing order is not an order on the book.** It is one half of a trade agreed with a
  named counterparty and it does nothing until that counterparty confirms. `is_confirmed` on
  the response is the field that matters — a caller reading a successful create as a fill
  holds a position it does not have.

  **`confirm_clearing_order/3` re-states every term and this package fills none of them in.**
  The venue re-asks for the symbol, amount, price and side alongside the clearing id;
  reading them back from the order being confirmed would confirm whatever the venue had,
  which is the one thing re-stating them exists to prevent. The `side` there is the
  confirming party's own — the opposite of the creator's.

  **The broker form names both counterparties, and `side` belongs to the source.** Passing
  the two the wrong way round produces a valid order in which each side trades the direction
  the other meant, so both ids are required and refused by name when missing. `expires_in_hrs`
  is required here and optional on the bilateral form — the venue's own asymmetry.

  **Three listings, three row shapes, and none of them merged.** A bilateral order names one
  counterparty and a `side`; a broker order names a source and a target and a `source_side`;
  a trade comes back camelCase under `results` where the orders come back snake_case under
  `orders`. The venue's own keys are kept in each, because one normalised shape would match
  none of the three.

  `list_clearing_trades/1`'s `since_nanos` is **nanoseconds** — the one Gemini timestamp that
  is not milliseconds.

- **Perpetuals and margin, twelve endpoints.** `get_positions/1`, `get_funding/2`,
  `get_contract_stats/2` and `next_funding_timestamp/2`; `get_account_margin/1`,
  `list_funding_payments/1` and the three funding reports; and the spot-margin trio
  `get_margin_account/1`, `get_margin_rates/1` and `preview_margin_order/2`.

  **Gemini sends a negative quantity for a short**, and `Types.Position` refuses to carry
  one: `:quantity` is a positive size and `:side` says which way. A sign convention is a fact
  about one venue's JSON, not about the market, and passing it through hands a caller a
  position that is exactly backwards while every number in it stays plausible.
  `notional_value` **keeps** its sign, because that one is a value rather than a magnitude
  with a direction beside it.

  **Settled funding and estimated funding stay in different fields.** A real response carries
  `-1.50991` beside `-2.10595` — 40% apart — which is how wrong a caller reading "the
  funding" would be. The sign is carried through unchanged: it means direction between longs
  and shorts, and normalising it would assert a convention Gemini did not state.

  **Mark, index and last trade are three prices and none is the other.** A position can be
  liquidated at a mark the market never printed, which is why `get_contract_stats/2` carries
  mark and index separately and neither is `get_price/2`.

  **`get_positions/1` publishes no liquidation price, and `nil` there does not mean safe** —
  `get_account_margin/1` carries `estimated_liquidation_price` for the account.

  **A private GET signs the full path including its query string.** Gemini's report
  endpoints put the query in the signed `request` field; signing the bare path yields a valid
  signature over the wrong string, which the venue reports as a credential problem rather
  than a parameter one. One string is built and used in both places.

  **The spreadsheet reports return the venue's bytes, unparsed.** This package ships no
  spreadsheet reader and will not grow one: a parsed cell is a number this package chose from
  a layout the venue can change without notice. `fromDate` and `toDate` must be given
  together or not at all — the venue makes each mandatory if the other is present, and one
  alone comes back bounded by `numRows`, which is a real report over the wrong window.

  **`preview_margin_order/2` enforces the venue's sizing rule up front**: `totalSpend` for a
  market buy, `amount` for everything else, and a price for a limit order. Sending the wrong
  one previews a different order than the caller described.

  **Margin rates arrive three ways per currency** — hourly, daily and annual — and all three
  travel. Taking the hourly rate for the annual one is an error of four orders of magnitude
  that still looks like a rate.

  `supported_instrument_types` gains `:perp`. The venue's perpetuals surface was always
  there; the package's claim of `[:spot]` was a statement about the package that had stopped
  being true.

- **Custodial staking, all six endpoints**: `get_staking_rates/1` (public,
  `GET /v1/staking/rates`), `get_staking_balances/1`, `get_staking_rewards/1`,
  `get_staking_history/1`, `stake/3` and `unstake/3`.

  **The rate's unit is the whole risk.** Gemini publishes three numbers for one position —
  `rate` in basis points, `ratePct` as a percentage and `apyPct` annualised. The first two
  differ by a factor of a hundred and the third by compounding. `Types.StakingRate` carries
  percentages only, both named: basis points are converted on the way in, and **`:apy_pct`
  is never derived from `:rate_pct`** — that needs a compounding frequency the venue did not
  state.

  **A staked position is three amounts and stays three.** The real shape is `balance: 10`,
  `available: 0`, `availableForWithdrawal: 10` — redeemable in full, tradable not at all. A
  state the venue does not report is `nil`, never zero. **Zero-balance rows are kept**: the
  host adapter this replaces dropped them, which makes "no position reported" and "no
  position" the same answer.

  **An unstake returns before it completes.** `:amount`, `:amount_paid_so_far` and
  `:amount_remaining` all travel, because a redemption unbonds on the chain's schedule and
  the three differ for most of its life. `nil` on the last two is "not reported", not
  "complete".

  **`opts[:provider_id]` is required on both writes and is not defaulted.** The same asset
  stakes with several providers at different rates; picking one here would stake or redeem
  at a rate the caller never chose. Missing it is `{:error, :missing_provider_id}` before a
  request is made.

  A transaction type this package does not know maps to `:other`, with the venue's own word
  kept in `:venue_type` — a normalisation that loses the original cannot be audited when it
  turns out to be wrong.

- **Notional balances and custody fees**, closing this venue's fund-management surface:
  `get_notional_balances/3` (`/v1/notionalbalances/{currency}`) and `list_custody_fees/2`
  (`/v1/custodyaccountfees`).

  **A notional balance is not a balance in another unit.** The `amount` is Gemini's ledger;
  the `amountNotional` beside it is Gemini's *valuation* of that quantity, at a rate it
  chose and does not publish here. Rows are returned as the venue sends them so the two
  numbers cannot be read as one. Reconcile a position with `get_balances/2`.

  **A custody fee is a balance reduction with no trade behind it**, which is the gap a
  consumer reconciling against fills alone cannot otherwise account for. An empty list means
  nothing was charged in the window asked for — never that the venue does not charge.

  `get_payment_method/3` is declared **absent**: `/v1/payments/methods` returns the whole
  set and there is no path taking a method identifier. Filtering the listing here would
  answer with a snapshot while looking like a read, which is the distinction that callback
  exists to draw.

- **The rest of money movement: payment methods, internal transfers, the allowlist writes
  and the transaction ledger.** `list_payment_methods/2`, `add_payment_method/2`,
  `transfer_internal/4`, `request_approved_address/4`, `remove_approved_address/3` and
  `get_transactions/2`.

  **`add_payment_method/2` has two endpoints because the details differ by country** —
  `/v1/payments/addbank` and `/v1/payments/addbank/cad`. A country this venue has no
  endpoint for is refused rather than sent to the wrong one, where the fields would be read
  as the other country's and the account registered wrong.

  **`transfer_internal/4` sends no address and no network** — nothing leaves the venue.
  Both ends are required: a transfer with one missing is not a transfer, and defaulting
  either would move funds between accounts the caller did not name.

  **`request_approved_address/4` returns the venue's `pending-time`.** A successful response
  is not permission to withdraw; the entry sits under a time lock and a withdrawal to it
  before the lock lifts is refused.

  `get_transactions/2` returns every kind the venue records — fees and adjustments alongside
  fills and deposits.

- **Money movement: `get_deposit_address/3`, `list_approved_addresses/1`,
  `estimate_withdrawal_fee/4` and `withdraw/5`.** All four were `:unsupported`. This is the
  group where a defect moves funds and the one that can never be tested against the live
  venue here, so the rules matter more than the code.

  **`withdraw/5` always sends an idempotency key.** The venue accepts `clientTransferId` and
  treats it as optional; this does not. A withdrawal request that times out has an unknown
  outcome — the funds may already be moving — and without a key the safe-looking response,
  a retry, **sends the money again**. `opts[:client_transfer_id]` lets a caller supply its
  own so a retry across a process restart is still the same request.

  **The memo requirement is documented and not guessed.** The vendor says a memo is
  *"required for certain networks that use memos (e.g., Solana, XRP, Cosmos)"* and publishes
  no machine-readable list, so this package does not invent one. `opts[:memo_required]` is a
  **caller's assertion**: passing it with no memo is refused here, where nothing has moved,
  rather than at the venue after the transfer is accepted.

  **A withdrawal comes back `:pending` unless the venue says otherwise.** The venue
  accepting one is not the chain confirming it, and a status this package does not recognise
  is pending rather than completed — a withdrawal the venue has not described has not
  arrived.

  **An approved address can be on the list and still unusable.** The venue reports
  `pending-time` for one inside its time lock and publishes no activation time, so
  `ApprovedAddress.usable?/2` answers `nil` — unknown, not "ready". A status the venue
  invents later maps to `:pending`, because treating an unknown status as usable is the
  direction that loses money.

  **A deposit address's `memo_required` is `nil`, not `false`.** This endpoint does not say,
  and `false` would be a claim that no memo is needed — which on Solana or XRP loses the
  deposit.

  The fee estimate carries the destination, because fees differ by address on some networks
  and an estimate for one does not hold for another.

- **`list_networks/2` and `list_fee_promos/1`.**

  **`list_networks/2` is the call that has to happen before `get_deposit_address/3`.** That
  endpoint takes a network and a wrong one produces an address on a chain this venue does
  not credit — funds sent there are gone.

  Two directions, two endpoints, **and they are not symmetric**: `GET /v2/network/{token}`
  is public, while `/v2/networks/{network}/assets` needs the Fund Manager or Auditor role
  and returns *"only the assets where your account has deposit and withdraw access
  enabled"*. **Its answer is scoped to the credential**, so an empty result means this
  account cannot move anything on that network — not that the network carries nothing. A
  caller reading it as a description of the network would draw the wrong conclusion from a
  true response.

  Rows stay the venue's own: its network names are its own, and translating them would
  invent a vocabulary it does not accept back.

  **`list_fee_promos/1` is not `get_fees/2`.** That is the schedule applying to this
  credential; this is the public list of symbols where the venue charges something else, and
  a caller computing cost from the schedule alone is wrong for exactly these symbols. An
  empty list means no promotions are running, which is a real state.

- **`get_historical_prices/4` routes perpetuals to `/v2/derivatives/candles`, which serves
  `1m` and nothing else.**

  **Sending a perpetual to the spot path is the failure this prevents, and it does not
  error.** The symbol is well-formed and the spot endpoint answers, so a caller asking for
  5m bars on `BTCGUSDPERP` would get bars back with no way to tell they were not the
  instrument it asked about.

  A width the derivatives endpoint does not serve is `{:unsupported_timeframe, width}`:
  falling back to the spot path would answer about a different instrument, and falling back
  to `1m` would relabel someone else's bars. Routing is on `SymbolFormat.perpetual?/1`,
  measured against the venue's own catalogue rather than guessed from the name.

- **`get_fx_rate/3` — `/v2/fxrate/{pair}/{timestamp}`.**

  **This is not a rate the venue trades at.** The vendor: *"Gemini does not offer foreign
  exchange services. This endpoint is for historical reference only."* The number comes
  from a third party the venue names under `provider`, which this package carries as
  `Types.FxRate`'s **`:source`** — `:provider` stays `:gemini`, the venue relaying it.
  Collapsing the two would make a relayed BCB rate indistinguishable from one Gemini
  computed itself.

  **Fourteen pairs are served and a pair outside them is refused before the request**,
  because the venue's 404 for an unsupported pair reads the same as one for a bad timestamp
  — a caller sent there cannot tell which it got wrong.

  The venue's own `asOf` wins over the instant asked for: it may answer for a nearby moment,
  and its word is what happened. Requires the Auditor role, which the vendor states.

- **The socket delivers the whole channel surface, not just `bookTicker`.** `subscribe/3`
  and `unsubscribe/3` take a channel and build the address through `WsChannels` — **the
  interval is part of the address** for the `…Fast` and `…Snapshot` channels, and a
  hand-assembled `"{symbol}@depthFast"` subscribes to nothing and produces silence rather
  than an error. A per-account channel takes `[]` for symbols and yields one address.

  **A `@trade` frame's side is inverted from `m`**, which the socket delegates to
  `WsDecode.to_trade/2` rather than repeating — doing it in both places would undo it.

  **A depth diff is delivered as a diff, not as an `OrderBook`.** Handing a subscriber the
  changed levels under a type that means "the whole book" is the substitution this family
  refuses. **A sequence gap emits a `:degraded` notice**, because the vendor's rule is
  discard-and-resubscribe and a consumer that keeps applying holds a book that is silently
  wrong from that frame onward with every price in it real. A partial-depth *snapshot* does
  become an `OrderBook`, carrying `lastUpdateId` as the sequence.

  **The new clauses are ordered before `bookTicker`'s**, which is load-bearing: a depth diff
  carries `s`, `b` and `a` too, so the older clause matched it and tried to read an array of
  levels as a price.

- **The WebSocket surface: all twenty-two channels, their addresses, and decoders for the
  market-data frames.** From the vendor's **AsyncAPI document**, read 2026-09-01 — not the
  rendered Stream Matrix, which shows eleven families and **omits ten of these channels**:
  the whole `requestForQuote` family, `connection`, both `…Snapshot` channels and the four
  `…Fast` depth variants.

  **Three rules in that document produce a plausible wrong answer if missed, and each is now
  guarded by a test.**

  **`m` is "whether the buyer is the maker" — the opposite of the REST tape's `type`.** The
  same venue reports the trade side two different ways on two transports: `/v1/trades`
  gives the *taker's* side directly, while `@trade` gives the maker flag. `m: true` means
  the buyer was resting and the **seller** aggressed. Carrying it through as a buy would
  invert every trade on the socket while agreeing with the REST field name, which is exactly
  how such a bug survives review.

  **Timestamps are nanoseconds.** `E` is documented as nanoseconds and the vendor notes the
  values exceed JavaScript's safe integer range. Read as milliseconds an event lands about
  fifty thousand years out; read as seconds it still looks like a date, which is worse.

  **`depth` and `depthFast` are differential, and `U..u` is the only way to know none were
  missed.** The vendor: *"if a frame's `U` skips ahead of the last applied `u`, discard the
  book and resubscribe to resync."* `depth_gap?/2` is that check, and a frame with no `U` is
  treated as a gap because continuing would apply it blind. **A quantity of zero deletes the
  level** rather than setting it to zero, so `depth_changes/1` returns it rather than
  filtering — filtering would drop the deletion and leave a level nobody quotes standing.

  Addresses are built rather than guessed: **the interval is part of the address**
  (`{symbol}@depth@100ms`, `balances@account@1s`), a per-symbol channel with no symbol is an
  error, and a per-account channel given one is too — `orders@account` with a symbol
  appended is not a channel the venue has, and subscribing to it produces silence rather
  than a refusal.

- **`get_trades/2` — the public tape**, `/v1/trades/{symbol}`. Not `get_trade_history/2`,
  which is the credential's own fills.

  **`type` is the taker's side**, and the venue says so explicitly: *"`buy` means that an
  ask was removed from the book by an incoming buy order"*. That is the opposite of the
  resting order's side, and a package reading it the other way inverts every entry on the
  tape while every number stays real.

  **Broken trades are excluded unless `opts[:include_broken]` asks for them.** A busted
  print did not stand, and its price in a series becomes a phantom high or low in every
  range and volatility figure built on it. The venue's own `include_breaks` is sent as well
  as the filter being applied here — asking the venue is cheaper than filtering a page.

  `opts[:since]` goes as the venue's `timestamp` in milliseconds and `since_tid` is passed
  through alongside it: the venue states `since_tid` wins, and **that precedence is left to
  the venue** rather than resolved here.

- **`quote_conversion/4`, `commit_conversion/2` and `convert/4` — the Instant pair and the
  wrap endpoint.**

  `/v1/instant/quote` then `/v1/instant/execute` is the two-step form: the venue states a
  price, a quantity, a fee and a `maxAgeMs`, and nothing moves until the commit.
  `/v1/wrap/{symbol}` is `convert/4`, the one-step form — no rate is held and the caller
  learns the price from the result.

  **The expiry is anchored to the venue's own `Date` header, not the local clock.** A
  window computed against a drifted client expires at the wrong moment, and a conversion
  committed a second late fills at a rate the caller was never shown.

  **The direction refuses more often than you would expect, and that is deliberate.** The
  venue takes a symbol and a side, not a from/to pair, and `totalSpend` is `CCY2` on a buy
  and `CCY1` on a sell. Deriving that needs to know which asset is the quote side — and
  **this venue quotes in crypto as well as fiat**, so for `USD -> BTC` both are quote
  currencies, both orientations parse, and only the catalogue says which pair exists. It
  returns `{:ambiguous_conversion, from, to}` rather than picking one; choosing wrongly
  spends the wrong asset, which is a real loss and not a wrong-looking number. Pass
  `opts[:symbol]` and `opts[:side]`.

  `commit_conversion/2` needs the terms the venue quoted against, not the id alone — the
  execute call takes symbol, side, quantity and price, and a missing one is an error rather
  than a value invented here.

  `get_conversion/2` stays unsupported: the venue quotes and executes and does not answer
  "what became of quote N". A caller that lost a quote re-quotes.

- **`get_trade_volume/2` — `/v1/tradevolume`.** One row per symbol per day with the maker
  and taker breakdown, under the venue's own field names. Not `get_trade_history/2` summed:
  this venue requires a symbol on every fills request, so reproducing it is one request per
  symbol per period and the answer would still be this package's arithmetic against the
  venue's ledger.

- **`cancel_all_orders/2`, covering both of the venue's bulk cancels.**

      :session  ->  POST /v1/order/cancel/session
      :account  ->  POST /v1/order/cancel/all

  **`opts[:scope]` is required and there is no default.** The account scope reaches orders
  no API key placed — the venue says so explicitly, including ones a person entered through
  its web interface — so choosing it for a caller who meant the session would cancel work
  nobody asked about, and choosing the session for a caller who meant the account would
  leave orders running. Gemini's own documentation recommends the session scope; that is
  guidance for the caller, not licence to pick here.

  Returns `%{cancelled: [id], rejected: [id]}`, ids as strings like every other order id in
  this package. **A non-empty `rejected` is not a failed call** — the venue answered, and
  some of those orders were already gone.

- **`get_orders/2` reaches `/v1/orders/history`.** Resting and closed orders are two
  endpoints, not one with a filter, and only the resting half was implemented. `history:
  true` asks for the other; a caller who does not say gets the resting ones, the set that
  can still change. `symbol:`, `limit:` and `since:` are passed through in the venue's own
  names, and **no default page size is substituted** — one chosen here would silently
  become the caller's answer.

### Fixed
- **BREAKING: `get_historical_prices/4` returns `Core.Types.Candle` with `:opened_at`.** It
  returned bare maps keyed on `:timestamp`, a name that does not say which end of the
  interval it is. A caller reading it as the close is off by exactly one interval, in a
  value that looks entirely reasonable. The fake carried the same shape.

- **The `@unsupported` note claimed `preview_order/3` "has no endpoint at all".** Gemini
  publishes `POST /v1/margin/order/preview` — a *margin impact* preview returning pre- and
  post-order risk statistics. That is not what `preview_order/3` asks, which is what the
  order would cost, so it is still not implemented as one; answering the cost question with
  margin statistics is exactly the nearby substitute this family refuses. But the endpoint
  is real, it is a real capability, and the note now says so instead of denying it.

### Changed
- **`get_transfers/2` calls `/v2/transfers`** (D6). The v1 path is absent from Gemini's
  published OpenAPI document, and v2's own description states *"The v1 transfers endpoint is
  being retired."* The three parameters are unchanged, so this is a path change only.

### Added
- `ArchivedSocketsTest` — fails the build if any code path speaks one of Gemini's four
  archived WebSocket APIs, or points a socket at `api.gemini.com` rather than
  `ws.gemini.com`. This is the venue where that failure already happened once.

### Added
- First release. Market data, order book, catalogue, quantization and streaming behind
  `DpExchange.Core.Venue`. Every authenticated endpoint is declared `:unsupported`:
  signing is implemented and tested, but nothing here has run against real credentials,
  and declaring it `:experimental` would claim more than that deserves.
- Streaming speaks **`wss://ws.gemini.com`**, the API Gemini's current documentation
  describes — *not* the `api.gemini.com/v2/marketdata` endpoint the prior adapter uses.
  Both answer today; only one is documented. See
  `docs/reference/gemini/websocket-api-replacement.md`.
- Repo scaffold from the DpExchange standard; extraction pinned to the host's
  `553fa787` with its working-tree state recorded, since the Gemini subtree was dirty
  at extraction time.

### Measured against the live venue, 2026-08-28

Recorded with the evidence, because each contradicts something written down and "fixed
the timeframes" with no evidence is not worth reading.

- **The candle timeframe enum in Gemini's own documentation is wrong three ways out of
  seven.** The page lists `1h`, `6h` and `1d`; the API rejects all three, and its 400 body
  names the real set: `[1m, 5m, 15m, 30m, 1hr, 6hr, 1day]`. The page also contradicts
  itself — prose says `1day`, its enum block says `1d`, and only the prose is right.
- **The candle window is fixed and `start`/`end`/`limit` are ignored.** Seven widths, 1440
  one-minute bars down to 364 daily ones, reproducing the prior adapter's independent
  2026-08-06 measurement exactly on all seven. Ranges are filtered client-side, and one
  reaching before the window is `{:error, {:range_unavailable, …}}` rather than a short
  answer that reads as a complete one.
- **No rate-limit headers exist.** Only `date`, `x-request-id` and
  `x-envoy-upstream-service-time`. `get_rate_limit_status/2` is `:unsupported` rather than
  a constant that never moves.
- **No ticker publishes a quote timestamp.** `/v1/pubticker`'s only timestamp stamps its
  24-hour volume window; `/v2/ticker` has none. Quotes carry the venue's HTTP `Date`
  header, and a response without one is `{:error, :missing_venue_timestamp}` — never the
  local clock.
- **The venue publishes its burst depth**, which no other venue in this family does, so
  all three GCRA parameters are declared rather than guessed: 120/min public, 600/min
  private, burst 5.
- **Gemini now offers two nonce modes and they need differently-shaped values** — seconds
  for time-based, monotonic for incremental — so the mode is a caller option rather than
  something this package can paper over.

### The demo environment, and the boundary it does not move

- **`environment: :sandbox` points both transports at Gemini's demo exchange** —
  `api.sandbox.gemini.com` and `ws.sandbox.gemini.com`. Verified live: 391 symbols, the
  same REST shapes as production, and a WebSocket that acks and streams `bookTicker`
  frames field-for-field like production. `:production` is the default and an unrecognised
  value **raises** rather than falling back, because the failure is asymmetric — meaning
  demo and getting production sends a real order to a real exchange.
- **A third documentation defect, found the same way as the first two.** Gemini's
  market-data page names `exchange.sandbox.gemini.com` as the sandbox base URL. That is
  the website: `/v1/symbols` there returns **404 and an HTML page**, while `api.sandbox`
  returns 391 symbols. The get-started page is right and the market-data page is wrong.
- **The demo book is frequently crossed** — a captured frame carried bid `68169.88`
  against ask `64886.32`. Not corrected, reordered or filtered: the venue said it, and
  inventing a plausible book on top of an implausible one is the substitution this family
  refuses. Recorded so a consumer computing spreads against demo data knows why they go
  negative.
- **Production and demo run side by side with nothing named.** The supervisor, feed and
  limiter derive default names from the environment, so a consumer trading live while
  testing strategies against demo starts two trees and neither collides. Per-process
  selection through `Core.Config` covers the finer case — one strategy runner on demo
  while the trading path beside it stays on production.
  Two bugs were found by taking that case seriously rather than assuming it worked:
  a **name collision** that made the arrangement impossible, and — the dangerous one —
  a **shared rate-limit bucket**, where a call carrying `environment: :sandbox` but no
  `:limiter` metered against the *production* budget. Demo strategy testing would have
  spent the budget live trading depends on, surfacing as a 429 on a real order at an
  arbitrary later moment with nothing pointing back at the cause.

- **`Auth` no longer decides which authentication is in use, and never did handle it.**
  The scheme is now named by the caller — `Auth.headers(:api_key | :oauth, …)` — and an
  unknown scheme or mismatched credentials are refused rather than guessed at or
  partially signed. This package **signs**; the host **authenticates** and chooses which
  kind. Gemini offers an API key pair and a full OAuth 2.0 authorization-code flow with
  app registration, PKCE and 24-hour token refresh; the second needs a browser, a
  redirect URI and somewhere safe to keep a refresh token, none of which a venue package
  has. Guessing is also actively harmful: the venue returns `AmbiguousAuthentication`
  (400) when V1 key headers and OAuth headers arrive together.
- **`.env.sample` carries no venue credential**, because there is nothing here for one to
  do. An unused credential in a public repo is a liability with no upside.

### Found in `dp_exchange_core` while writing this, and fixed there in `0.1.8`

- `Capabilities` ceilings had nowhere to carry a **burst depth**, so a venue that publishes
  one had to hardcode it beside the declaration it was supposed to configure.
- `HttpClient` flattened a 4xx into a message string, leaving `{:refused, reason}`
  reachable only by string-matching. `raw_status: true` returns the response intact.
- `HttpClient.request/5`'s spec advertised a rate-limit return shape it never produces.
