# Architecture Notes

These notes capture implementation-shaping decisions that are too concrete for `CONTEXT.md` and too broad to leave only in code. Durable architectural trade-offs are recorded separately in ADRs:

- [ADR 0001: Local Controller With Optional Read-Only Push](./adr/0001-local-controller-with-optional-read-only-push.md)
- [ADR 0002: Shared Web UI Packaged With Capacitor](./adr/0002-shared-web-ui-packaged-with-capacitor.md)

## System Components

**Charging Controller**:
Runs on the home Raspberry Pi Zero 2 W, owns charging decisions, talks to the Trydan V2C wallbox on the local network, fetches OMIE prices, calculates Displayed Prices, stores history, and serves the local API/UI.

**Shared Web UI**:
The phone-first web interface used by both the local browser UI and the packaged Android app.

**Android Shell**:
Packages the Shared Web UI through a native wrapper such as Capacitor. It provides Android-only capabilities such as receiving FCM data messages, storing app settings, and maintaining a local cache.

**Local Browser UI**:
The same Shared Web UI served by the Charging Controller for browser access on the home network.

## Local-First Control

- Charging authority lives in the Charging Controller, not in the Android app.
- The charging loop must continue when phones are away, sleeping, offline, or closed.
- The Android app is a client for viewing data and changing household settings.
- Control changes require direct authenticated controller reachability.
- No cloud service may be required for charging control or home-network app use.

## Pricing

- The Charging Controller owns all Displayed Price calculation.
- The Android app renders Displayed Prices received from the controller and does not apply OMIE or tariff calculations itself.
- The Android app does not fetch OMIE prices directly.
- User-facing price surfaces expose Displayed Prices only, not raw OMIE prices.
- Displayed Price is expressed in cents per kWh and can be negative.
- Displayed Price is calculated in EUR/kWh as `(OMIE + k + CS + CR) * (1 + FP) + TAR + IEC`, then converted to cents/kWh for UI and threshold comparison.
- V1 default model values are `k = 0.009 EUR/kWh`, `FP = 15%`, `CR = 0.0176 EUR/kWh`, `CS = 0.001 EUR/kWh`, and `IEC = 0.001 EUR/kWh`.
- TAR is the only household-configurable Displayed Price formula input in v1.
- Non-household-configurable formula values may live in backend code or local backend configuration.
- Optimization is based on Displayed Price only; the system does not use carbon intensity, renewable mix, or greener-charging signals in v1.
- Price Slots are 15-minute source data.
- OMIE source data is 15-minute data and maps directly to Price Slots.
- Price Slot, chart day, calendar month, and session-cost allocation boundaries use Europe/Lisbon civil time, including daylight saving time transitions.
- Europe/Lisbon is fixed for this product and should not be configurable.
- Manual Tariff Profiles include an Effective From Date and TAR value.
- Multiple Tariff Profiles can exist over time; each Price Slot uses the profile with the latest Effective From Date on or before the slot's Europe/Lisbon date.
- Effective From Date is unique across Tariff Profiles.
- Tariff Profile changes recalculate retained historical Displayed Prices on or after their Effective From Date.
- Backdated Tariff Profile changes recalculate affected Session Costs in place.
- Deleting a Tariff Profile recalculates affected Displayed Prices and Session Costs from the next applicable earlier profile, or leaves them unavailable if none applies.
- If no Tariff Profile applies to a Price Slot, Displayed Price is unavailable; raw OMIE prices are not used as a fallback Displayed Price.
- IVA is excluded entirely from Displayed Price and Session Cost.

## Price Fetching

- The controller should fetch tomorrow's prices every day at 15:00 Europe/Lisbon local time.
- If tomorrow's prices are not obtained at the scheduled fetch, the controller retries hourly until they are available.
- Tomorrow prices should be stored before they become current-day prices.
- Current-day prices are usable when current-day Price Slots are present.
- Partial current-day price data is not modeled in v1; the current day is treated as available or unavailable.
- Once current-day Price Slots are present, v1 does not apply an additional stale-data timeout.
- At date rollover, if the new current day has no Price Slots, the controller treats the current Displayed Price as unavailable and applies the Unknown Price Policy.

## Charging Control

- Threshold Charging resolves an allow or block control action from the current Displayed Price and Price Threshold.
- Price Threshold is one global household setting in v1.
- Threshold comparison is inclusive: Displayed Price less than or equal to Price Threshold allows charging.
- Negative Displayed Prices are always allowed under Threshold Charging because the minimum selectable Price Threshold is 0 cents per kWh.
- Charge Now Mode ignores Displayed Price and Price Threshold for 24 hours, then returns to Threshold Charging using the current threshold.
- Charge Now Mode can start while the current Displayed Price is unavailable; if prices are still unavailable when it expires, the configured Unknown Price Policy applies.
- Charge Now Mode can be cancelled before expiry; cancellation immediately returns to Threshold Charging and re-evaluates the current control action.
- Charge Now Mode cannot be activated again while already active; the only active-state action is deactivation.
- After natural expiry, Charge Now Mode becomes inactive without preserving an expired state.
- Household settings survive controller restart.
- On startup, the controller reloads household settings, re-evaluates any time-limited modes against their original expiry times, resolves the current control action, then immediately applies it if it requires a wallbox command.
- Startup control resolution should happen immediately after re-evaluation rather than waiting for the next periodic control loop tick.
- Unknown Price Policy is a tri-state setting: Hold State, allow charging, or disallow charging while the current Displayed Price is unavailable.
- The default Unknown Price Policy is Hold State.
- Hold State sends no allow or block command to the wallbox because of the unavailable price.
- During Hold State, expose the resolved control action as no wallbox permission command rather than Desired Charging Permission.
- Hold State has no stale-data timeout; it remains in effect until price data becomes usable again or the household changes control state.
- Household control changes during Hold State should use the normal control paths rather than a separate force-allow or force-block mode.
- The controller API should expose Resolved Control Action, Desired Charging Permission when the resolved action is allow or block, Confirmed Enforcement, Wallbox Availability, and Actual Charging State.
- V1 does not need to expose Last Command Sent as a separate product state.
- Actual Charging State comes from Trydan ChargeState: `0` not connected, `1` connected and not charging, `2` connected and charging, `4` system failure or leak detected, `5` control pilot or ground failure, and `6` ventilation required.
- Household Presence is not part of charging eligibility.
- The controller should health-check wallbox availability roughly once per minute.
- When the wallbox is unavailable, the controller still resolves the current control action from current settings and decision inputs.
- When the wallbox changes from unavailable to available, the controller applies the current control action if it requires a wallbox command.
- When the wallbox is unavailable, the UI shows it as offline and may show Desired Charging Permission only with unconfirmed enforcement status.

## Sessions And Costs

- Delivered Energy should come from wallbox-reported energy when available.
- Session Cost is based on Delivered Energy allocated across the relevant Price Slots.
- Charging sessions are wallbox-level records; v1 does not store vehicle identity or per-car attribution.
- If the controller cannot read Delivered Energy from the wallbox, Session Cost is unavailable; do not estimate cost from Charging Permission duration.
- A Charging Session continues across interruptions shorter than the 10-minute Session Grace Period.
- Permission duration must not be treated as delivered energy.
- The controller should poll wallbox telemetry roughly once per minute for UI freshness and session detection.
- Wallbox telemetry should include Trydan ChargeState, ChargePower, and ChargeEnergy when available.
- ChargePower can support current draw freshness in the UI, but cost assessment should use ChargeEnergy deltas.
- The first ChargeEnergy reading after startup or reconnect is a baseline and does not create a cost delta.
- If ChargeEnergy decreases or resets, treat the next reading as a new baseline.
- A ChargeEnergy delta read at a 15-minute boundary belongs to the Price Slot that just ended.
- If a polling gap prevents reliable allocation across Price Slots, the affected Session Cost portion is unavailable rather than invented from Charging Permission duration.
- Monthly Charging Totals use calendar months.
- The system does not calculate savings against hypothetical charging baselines in v1.

## Retention And Cache

- The controller retains rolling one-year history for Price Slots and charging history.
- The app caches the last controller snapshot it received.
- Historical price chart browsing in the app covers rolling 31-day recent history.
- Away mode uses cached controller data plus optional price-only push updates.
- Cached wallbox, session, cost, and control data do not need per-field freshness labels.
- The app should show whether it is currently connected to the Raspberry Pi controller.
- Away mode allows no write operations.
- If the app lacks current-day prices, it must show "Unavailable data" rather than defaulting to an older day.

## Authentication And Reachability

- All controller access requires the same shared household credentials.
- The controller should read the basic-auth username and password from local environment configuration.
- The Android app stores the controller address and credentials from settings.
- The Local Browser UI uses the same controller credentials as the Android app.
- The controller address is configured manually; there is no v1 auto-discovery.
- Controller reachability means the app can authenticate to the configured controller address.
- Wi-Fi SSID, phone location, and household presence are not control-availability signals.
- There are no user profiles. Household settings are shared.
- Settings updates from multiple app installs use last-write-wins.

## Optional FCM Push Sync

- FCM is optional. Local-first operation must work without it.
- Push sync is read-only and must never perform control changes.
- Push sync carries Displayed Price data only.
- Push sync must not carry wallbox availability, charging state, charging sessions, session costs, or monthly totals.
- Push updates are silent by default and should not show phone notifications.
- Push Price Payloads should include current-day and tomorrow prices when compact enough.
- If testing shows current-day plus tomorrow prices are too large, Push Price Payloads should include tomorrow prices only.
- App installs register or update push tokens only through authenticated controller requests.
- A simple implementation can send the current FCM token as part of normal authenticated app requests, for example in a request header.
