# Product Notes

This product is a personal household tool for controlling a Trydan V2C wallbox from Portugal electricity prices. It is optimized for two trusted users, quick price readability, and low-maintenance operation rather than scale.

## First Version Scope

- Show the household-modeled non-IVA **Displayed Price** chart.
- Do not show raw OMIE prices in user-facing price views.
- In v1, let the household configure only the TAR value used by each Tariff Profile; the other Displayed Price formula components use backend defaults.
- Let the household set the **Price Threshold** directly from the chart.
- Use one global household Price Threshold in v1; do not support time-varying thresholds.
- Allow charging while the current **Displayed Price** is at or below the **Price Threshold**.
- Treat equality with the Price Threshold as allowed charging.
- Negative Displayed Prices are always allowed under Threshold Charging because they are below the minimum selectable threshold.
- Show contiguous **Charging Windows** with readable durations.
- Show the active **Session Cost** when there is an active **Charging Session**; otherwise show the latest **Session Cost**.
- Show Session Cost as unavailable when Delivered Energy cannot be read from the Wallbox.
- Show actual charging from the Wallbox Trydan ChargeState, not from Charging Permission.
- Show the Resolved Control Action and Desired Charging Permission when applicable.
- When the Wallbox is unavailable, show Desired Charging Permission only with clear unconfirmed enforcement status.
- During Hold State, show that no wallbox permission command is being issued rather than showing Desired Charging Permission.
- Show charging history, current calendar-month cost, and previous calendar-month cost.
- Keep v1 wallbox-level only; do not add vehicle identity, per-car settings, or per-car history.
- Avoid savings claims or comparison-to-baseline metrics in v1; show actual modeled costs and totals only.
- Do not expose carbon intensity, renewable mix, or greener-charging concepts in v1.
- Provide **Charge Now Mode** for 24 hours where any price is acceptable.
- Allow **Charge Now Mode** even when the current **Displayed Price** is unavailable.
- Allow **Charge Now Mode** to be cancelled before its 24-hour expiry.
- When Charge Now Mode is active, the UI should offer deactivation only, not reactivation or timer extension.
- After Charge Now Mode expires naturally, show it as inactive without a persistent expired state.
- Preserve household settings across controller restarts, with time-limited modes re-evaluated against their original expiry times.
- Provide an **Unknown Price Policy** setting with Hold State, allow charging, and disallow charging choices.
- Keep goal-based optimization out of v1. Later optimization may target a battery percentage or departure time.

## App Shape

- The interface is phone-first.
- The Android app packages the shared interface; it does not load the interface live from the controller.
- The same shared interface is also available as a local browser UI served by the controller.
- Avoid sidebars and drawer-first navigation.
- Top-level navigation uses a bottom pane/tab bar and may also support horizontal swiping.

## Top-Level Pages

**Charging**:
The default page. It contains the main price chart, the draggable threshold ruler, visible charging windows, active/latest session cost, resolved control action, desired charging permission when applicable, actual charging state, wallbox availability, controller connection status, and Charge Now Mode.

**History**:
Session list, active/latest session details, current calendar-month cost, previous calendar-month cost, and historical charging totals.

**Settings**:
Controller address, controller credentials, tariff profiles, unknown price policy, optional push sync status, and other household settings.
The household can maintain multiple effective-dated Tariff Profiles.
In v1, Tariff Profiles expose only the TAR value to the household.
Effective From Date is unique across Tariff Profiles; editing values for an existing date updates that profile.
Tariff Profile changes can recalculate retained historical Displayed Prices and Session Costs from the profile's Effective From Date onward.
Deleting a Tariff Profile recalculates affected retained values from the next applicable earlier profile, or makes them unavailable if none applies.
If no Tariff Profile applies, Displayed Price is unavailable; raw OMIE prices are not shown as the fallback Displayed Price.

There should not be a separate top-level "Prices" page. Price viewing and threshold editing are part of the main charging experience because the threshold is adjusted regularly.

## Price Chart

- The chart defaults to the current day.
- Chart days use Portugal local time.
- Do not provide a timezone setting; Portugal local time is fixed for this product.
- The chart uses 15-minute **Price Slots** as the source data.
- The default chart scale is 0 to 30 cents per kWh.
- The chart rescales dynamically only when the visible Displayed Price minimum or maximum goes outside the 0 to 30 cents per kWh range.
- Dynamic chart rescaling uses only the currently visible chart range.
- The default chart may group or summarize slots for readability, but zoomed or detailed views should preserve 15-minute detail.
- A horizontal threshold ruler overlays the chart and can be dragged up or down to change the **Price Threshold**.
- In v1, the Price Threshold is selectable only within the default 0 to 30 cents per kWh boundaries.
- Contiguous sections under the threshold should be visually grouped and labeled with duration.
- Threshold practicality copy should be descriptive only, such as showing the next window or total remaining window duration, not warning or recommendation copy.
- Tomorrow's prices should be visible once the controller has them.
- If current-day prices are unavailable, the chart should show "Unavailable data" rather than substituting an older day.
- Historical price chart browsing covers rolling recent history, currently 31 days.

## Away Mode

- Away from home, the app is read-only.
- Away mode allows no write operations.
- Away mode shows cached data and any optional price-only push updates that have arrived.
- Cached wallbox, session, cost, and control data should be shown without per-field freshness labels.
- The app should always show whether it is currently connected to the Raspberry Pi controller.
- Away mode must not allow threshold changes, Charge Now Mode, tariff edits, or any other control change.
- Historical data that is already cached should remain browsable.
- If current-day price data is missing from the cache, the default chart should show "Unavailable data."
