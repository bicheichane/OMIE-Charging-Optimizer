# OMIE Charging Optimizer

This context describes a local home EV charging optimizer for Portugal. It exists to decide when charging is allowed from household-modeled electricity prices, while keeping charging sessions and costs understandable.

## Language

**Charging Controller**:
The local authority that decides whether the wallbox may charge at a given moment.
_Avoid_: Backend, server, app automation

**Wallbox**:
The home charger that physically enables or blocks EV charging.
_Avoid_: Charger app, EVSE when speaking to non-technical users

**Displayed Price**:
The non-IVA electricity price in cents per kWh shown in charts and used for charging decisions, after applying all fees the household chooses to model.
_Avoid_: OMIE price, raw market price, final bill price

**Displayed Price Formula**:
The non-IVA calculation that turns the OMIE slot price and modeled components into a **Displayed Price**: `(OMIE + k + CS + CR) * (1 + FP) + TAR + IEC`, calculated in EUR/kWh and shown in cents/kWh.
_Avoid_: Billing formula, IVA-inclusive price

**Tariff Profile**:
The household-maintained effective-dated **Configured TAR** value used to calculate **Displayed Prices**.
_Avoid_: Official tariff feed, billing contract

**Configured TAR**:
The household-maintained TAR value in EUR/kWh used by a **Tariff Profile**.
_Avoid_: Full tariff contract, all price formula components

**Effective From Date**:
The local date from which a **Tariff Profile** applies.
_Avoid_: Created date, updated date

**Price Slot**:
A 15-minute period with one **Displayed Price**.
_Avoid_: Hour, bucket

**Current-Day Price Availability**:
Whether the **Charging Controller** has **Price Slots** for the current day in **Portugal Local Time**.
_Avoid_: Data quality score, stale-price check

**Portugal Local Time**:
Europe/Lisbon civil time, used for day, month, **Price Slot**, and session-cost allocation boundaries.
_Avoid_: UTC day, device timezone

**Price Threshold**:
The maximum **Displayed Price** at which charging is allowed.
_Avoid_: OMIE threshold, tariff threshold

**Threshold Charging**:
The charging mode where the **Wallbox** may charge only while the current **Displayed Price** is at or below the **Price Threshold**.
_Avoid_: Smart charging, optimized charging

**Charge Now Mode**:
A temporary 24-hour mode where any **Displayed Price** is acceptable for charging.
_Avoid_: Manual override, panic button

**Charging Permission**:
Whether the **Wallbox** is allowed to deliver energy if a car requests charging.
_Avoid_: Charging session, car plugged in

**Resolved Control Action**:
The current control result resolved by the **Charging Controller**: allow charging, block charging, or send no wallbox permission command.
_Avoid_: Wallbox state, actual charging state

**Desired Charging Permission**:
The **Charging Permission** the **Charging Controller** currently believes should be applied to the **Wallbox** when the resolved control action is allow or block.
_Avoid_: Wallbox state, actual charging state

**Confirmed Enforcement**:
Whether the **Charging Controller** can currently confirm that an allow or block **Resolved Control Action** can be applied by the **Wallbox**.
_Avoid_: Desired charging permission, actual charging state

**Actual Charging State**:
The **Wallbox**-reported charging state, based on Trydan `ChargeState`.
_Avoid_: Charging Permission, Charging Window

**Charging Window**:
A contiguous period during which every **Price Slot** is at or below the **Price Threshold**.
_Avoid_: Cheap period, green zone

**Charging Session**:
A period of actual EV energy delivery reported or inferred from the **Wallbox**.
_Avoid_: Charging Window, allowed period

**Session Grace Period**:
The maximum interruption after which resumed energy delivery still belongs to the same **Charging Session**.
_Avoid_: Timeout, debounce

**Delivered Energy**:
The kWh actually delivered during a **Charging Session**, preferably measured from the **Wallbox**.
_Avoid_: Allowed energy, estimated energy

**Wallbox Availability**:
Whether the **Charging Controller** can currently communicate with the **Wallbox**.
_Avoid_: Car plugged in, internet availability

**Session Cost**:
The current non-IVA cost estimate attributed to a **Charging Session** using the **Displayed Price** model.
_Avoid_: Bill cost, wallbox cost if it excludes tariffs

**Monthly Charging Total**:
The sum of **Session Costs** for a month.
_Avoid_: Energy bill, supplier invoice

**Calendar Month**:
A month from the first day through the last day in **Portugal Local Time**.
_Avoid_: Billing period, invoice cycle

**Unknown Price Policy**:
The setting that defines what the **Charging Controller** does when the current **Displayed Price** is unavailable.
_Avoid_: Error handling, fallback mode

**Hold State**:
The **Unknown Price Policy** where the **Charging Controller** sends no charging permission command to the **Wallbox** while the current **Displayed Price** is unavailable.
_Avoid_: Fail open, fail closed, do nothing

**Allow Charging On Unknown Price**:
The **Unknown Price Policy** where the **Charging Controller** allows charging while the current **Displayed Price** is unavailable.
_Avoid_: Charge Now Mode, fail open

**Disallow Charging On Unknown Price**:
The **Unknown Price Policy** where the **Charging Controller** blocks charging while the current **Displayed Price** is unavailable.
_Avoid_: Fail closed, wallbox offline

**Household Presence**:
Whether household members' phones appear to be at home.
_Avoid_: Car presence, charging eligibility

**Away Mode**:
The read-only app behavior when the household is not connected to the **Charging Controller**.
_Avoid_: Remote control mode, offline charging mode

**Household Setting**:
A household-controlled configuration or mode that should survive a **Charging Controller** restart.
_Avoid_: Live wallbox state, cached app data

## Relationships

- The **Charging Controller** controls exactly one **Wallbox**.
- **Price Slots** are the source of truth for price decisions.
- OMIE source data is treated as 15-minute data and maps directly to **Price Slots**.
- **Price Slots** are interpreted in **Portugal Local Time**.
- **Portugal Local Time** is fixed for this product and is not a household setting.
- The household can maintain multiple **Tariff Profiles** over time.
- A **Price Slot** uses the **Tariff Profile** with the latest **Effective From Date** on or before that slot's **Portugal Local Time** date.
- **Effective From Date** is unique across **Tariff Profiles**; changing tariff values for an existing date edits that **Tariff Profile**.
- In v1, **Configured TAR** is the only household-configurable input to the **Displayed Price Formula**.
- In v1, `k = 0.009 EUR/kWh`, `FP = 15%`, `CR = 0.0176 EUR/kWh`, `CS = 0.001 EUR/kWh`, and `IEC = 0.001 EUR/kWh` are default non-household-configurable model values.
- The **Displayed Price Formula** is calculated in EUR/kWh and converted to cents/kWh for **Displayed Price** views and threshold comparison.
- Updating a **Tariff Profile** can recalculate historical **Displayed Prices** on or after its **Effective From Date**.
- Updating a **Tariff Profile** can recalculate **Session Costs** for charging sessions on or after its **Effective From Date**.
- Deleting a **Tariff Profile** recalculates affected **Displayed Prices** and **Session Costs** using the next applicable earlier **Tariff Profile**.
- If no earlier **Tariff Profile** applies, affected **Displayed Prices** and **Session Costs** are unavailable.
- If no **Tariff Profile** applies to the current **Price Slot**, the current **Displayed Price** is unavailable and the **Unknown Price Policy** applies.
- Raw OMIE prices are not used as a fallback **Displayed Price**.
- User-facing price views show **Displayed Price** only, not raw OMIE prices.
- **Displayed Price** can be negative, though this should be rare after modeled fees are applied.
- The current day has **Current-Day Price Availability** when the **Charging Controller** has current-day **Price Slots**.
- If current-day **Price Slots** are missing, the current **Displayed Price** is unavailable and the app should show "Unavailable data" rather than substituting an older day.
- Partial current-day price data is not modeled in v1; the current day is treated as available or unavailable.
- Once current-day **Price Slots** are available, v1 does not apply an additional stale-data timeout to those prices.
- **Price Threshold** is one global household setting in v1.
- The **Price Threshold** is compared against the same **Displayed Price** shown in the app.
- **Price Threshold** comparison is inclusive: charging is allowed when **Displayed Price** is exactly equal to the **Price Threshold**.
- Because the minimum selectable **Price Threshold** is 0 cents per kWh, negative **Displayed Prices** are always allowed under **Threshold Charging**.
- **Threshold Charging** changes **Charging Permission**; it does not prove that a **Charging Session** exists.
- **Threshold Charging** does not guarantee a target battery level or a minimum amount of charge.
- Charging is modeled at **Wallbox** level only; v1 does not identify vehicles or split sessions by car.
- **Charge Now Mode** ignores **Displayed Price** and the **Price Threshold** for 24 hours, then **Threshold Charging** resumes with the current **Price Threshold**.
- **Charge Now Mode** can be started even when the current **Displayed Price** is unavailable.
- **Charge Now Mode** is a toggle: when inactive it can be activated, and when active it can only be deactivated.
- Activating **Charge Now Mode** while it is already active is not allowed and does not extend its expiry.
- **Charge Now Mode** can be cancelled before its 24-hour expiry.
- Cancelling **Charge Now Mode** immediately returns to **Threshold Charging** and re-evaluates the current control action.
- After natural expiry, **Charge Now Mode** is shown as inactive; there is no persistent expired state.
- If the current **Displayed Price** is still unavailable when **Charge Now Mode** expires, the configured **Unknown Price Policy** applies.
- **Threshold Charging** resolves to an allow or block **Resolved Control Action**.
- **Hold State** resolves to sending no wallbox permission command, not to an allow or block **Desired Charging Permission**.
- **Desired Charging Permission** exists only when the **Resolved Control Action** is allow or block.
- **Confirmed Enforcement** requires **Wallbox Availability**; when the **Wallbox** is unavailable, enforcement is unconfirmed.
- **Actual Charging State** comes from Trydan `ChargeState`: `0` not connected, `1` connected and not charging, `2` connected and charging, `4` system failure or leak detected, `5` control pilot or ground failure, and `6` ventilation required.
- **Household Settings** survive a **Charging Controller** restart.
- After restart, the **Charging Controller** reloads **Household Settings** and re-evaluates any time-limited modes against their original expiry times.
- After startup re-evaluation, the **Charging Controller** immediately applies the resulting control action when it requires a **Wallbox** command.
- A **Charging Window** should expose its duration so the household can quickly judge whether the threshold is practical.
- **Charging Window** information is descriptive only; it does not warn, score, or recommend whether the **Price Threshold** is practical.
- A **Charging Session** is costed from energy actually delivered, not from the duration of **Charging Permission**.
- A charging interruption shorter than the **Session Grace Period** continues the previous **Charging Session**.
- The **Session Grace Period** is 10 minutes.
- **Session Cost** is calculated from **Delivered Energy** allocated across the relevant **Price Slots**.
- **Delivered Energy** is calculated from Wallbox `ChargeEnergy` deltas after an initial baseline reading exists.
- A `ChargeEnergy` delta read at a 15-minute boundary belongs to the **Price Slot** that just ended.
- **Session Cost** allocation uses **Portugal Local Time** boundaries.
- If the **Charging Controller** cannot read **Delivered Energy** from the **Wallbox**, **Session Cost** is unavailable rather than estimated from **Charging Permission**.
- Historical **Session Costs** are recalculated in place when the underlying **Tariff Profile** changes.
- A **Monthly Charging Total** uses **Calendar Months**, not supplier billing periods.
- Day and month boundaries use **Portugal Local Time**, including daylight saving time transitions.
- The product shows actual modeled costs and totals, not savings claims against hypothetical charging baselines.
- The product optimizes against **Displayed Price**, not carbon intensity, renewable mix, or greener-charging signals.
- **Unknown Price Policy** has three choices: **Hold State**, **Allow Charging On Unknown Price**, and **Disallow Charging On Unknown Price**.
- **Hold State** is the default **Unknown Price Policy**: the **Charging Controller** sends no allow or block command to the **Wallbox** because of the unavailable price.
- During **Hold State**, the UI should show that no wallbox permission command is being issued, not a **Desired Charging Permission**.
- **Hold State** has no stale-data timeout; it continues for as long as the current **Displayed Price** is unavailable.
- Household control changes made during **Hold State** are normal control changes, not a separate manual override state.
- **Household Presence** does not affect whether charging is allowed.
- In **Away Mode**, cached values are shown as cached data without per-field freshness labels.
- The app should show whether it is currently connected to the **Charging Controller**.
- **Away Mode** allows no write operations.
- When the **Wallbox** is unavailable, the **Charging Controller** still resolves the current control action.
- When the **Wallbox** is unavailable, the UI may show **Desired Charging Permission**, but must make enforcement status unconfirmed.
- The **Wallbox** remains on the local network; charging control does not require internet access once the current decision inputs are known.

## Example Dialogue

> **Dev:** "If the Android app is closed overnight, should charging still follow the configured price threshold?"
> **Domain expert:** "Yes. The Charging Controller is the authority."
>
> **Dev:** "Should the threshold compare against raw OMIE prices or the price after tariffs and fees?"
> **Domain expert:** "Against the same Displayed Price shown in the chart, excluding IVA."
>
> **Dev:** "What formula creates the Displayed Price?"
> **Domain expert:** "Use `(OMIE + k + CS + CR) * (1 + FP) + TAR + IEC`, calculated in EUR/kWh and displayed in cents/kWh."
>
> **Dev:** "Should tariffs be fetched automatically from official sources?"
> **Domain expert:** "No. I will maintain the Tariff Profile manually, and it should backdate affected session costs from its Effective From Date."
>
> **Dev:** "Should the household configure every price formula component?"
> **Domain expert:** "No. In v1 the UI only needs TAR. The other formula values can use backend defaults."
>
> **Dev:** "When a backdated tariff changes a previous charging session's cost, should the old value be preserved?"
> **Domain expert:** "No. Session Cost is a mutable current estimate, not an audit record."
>
> **Dev:** "Should changing a Tariff Profile recalculate historical price charts?"
> **Domain expert:** "Yes, but only for Displayed Prices on or after the Tariff Profile's Effective From Date."
>
> **Dev:** "Is there only one Tariff Profile, or can the household keep multiple effective-dated profiles?"
> **Domain expert:** "Multiple. Each Price Slot uses the latest Tariff Profile whose Effective From Date is on or before that slot's Portugal local date."
>
> **Dev:** "Can two Tariff Profiles have the same Effective From Date?"
> **Domain expert:** "No. Effective From Date is unique; changing values for that date edits the existing Tariff Profile."
>
> **Dev:** "Can the household delete a Tariff Profile that affects retained history?"
> **Domain expert:** "Yes. Affected Displayed Prices and Session Costs recalculate from the next earlier Tariff Profile, or become unavailable if none applies."
>
> **Dev:** "If no Tariff Profile applies, should the controller fall back to raw OMIE prices?"
> **Domain expert:** "No. Displayed Price is unavailable, and Unknown Price Policy applies."
>
> **Dev:** "Should the app show raw OMIE prices alongside Displayed Prices?"
> **Domain expert:** "No. User-facing price views show Displayed Price only."
>
> **Dev:** "Can Displayed Price be negative?"
> **Domain expert:** "Yes. It should behave normally under the threshold rule, though negative Displayed Prices should be rare after modeled fees."
>
> **Dev:** "Should an off-screen outlier price rescale the chart?"
> **Domain expert:** "No. Dynamic chart rescaling uses only the currently visible chart range."
>
> **Dev:** "Should OMIE prices be treated as hourly data expanded into four slots?"
> **Domain expert:** "No. OMIE data is 15-minute data now, and Price Slots should use it directly."
>
> **Dev:** "If today's prices are missing, should the app show an older day or a partial fallback?"
> **Domain expert:** "No. It should show \"Unavailable data\" for the current day."
>
> **Dev:** "Can the household set different Price Thresholds for different days or times?"
> **Domain expert:** "No. Price Threshold is one global household setting in v1."
>
> **Dev:** "Can the household drag the Price Threshold beyond the visible chart scale?"
> **Domain expert:** "No. In v1, Price Threshold is selectable only within the default 0 to 30 cents per kWh boundaries."
>
> **Dev:** "If Displayed Price exactly equals the Price Threshold, is charging allowed?"
> **Domain expert:** "Yes. The Price Threshold comparison is inclusive."
>
> **Dev:** "If Displayed Price is negative, is charging always allowed under Threshold Charging?"
> **Domain expert:** "Yes. Negative Displayed Prices are below the minimum selectable Price Threshold."
>
> **Dev:** "Does Charge Now Mode care whether the price is negative, above the chart range, or unavailable?"
> **Domain expert:** "No. Charge Now Mode ignores Displayed Price and Price Threshold."
>
> **Dev:** "Can the household cancel Charge Now Mode before 24 hours?"
> **Domain expert:** "Yes. Cancelling Charge Now Mode immediately returns to Threshold Charging and re-evaluates control."
>
> **Dev:** "Can activating Charge Now Mode again while it is active extend the 24-hour timer?"
> **Domain expert:** "No. While active, Charge Now Mode can only be deactivated."
>
> **Dev:** "After Charge Now Mode expires naturally, should the UI keep showing an expired state?"
> **Domain expert:** "No. It should just show Charge Now Mode as inactive."
>
> **Dev:** "If only one hour is below the Price Threshold, should the system charge more anyway because the car might need it?"
> **Domain expert:** "No. With Threshold Charging I will raise the threshold myself when I need more charging."
>
> **Dev:** "Should the system know which vehicle is plugged into the Wallbox?"
> **Domain expert:** "No. Charging is modeled at Wallbox level only."
>
> **Dev:** "Is raising the Price Threshold a manual override?"
> **Domain expert:** "No. That is normal configuration. Charge Now Mode is the temporary 24-hour 'any price is fair game' behavior."
>
> **Dev:** "If the wallbox is allowed to charge for three cheap hours but the car is unplugged, should that count as a session?"
> **Domain expert:** "No. Permission is not a Charging Session. Costs should come from actual charging."
>
> **Dev:** "Should a session cost assume full-rate charging for every allowed minute?"
> **Domain expert:** "No. Use Delivered Energy from the wallbox when available, then allocate that energy across the relevant Price Slots."
>
> **Dev:** "If the controller cannot reach the Wallbox during a network issue, should it estimate delivered energy from the allowed window?"
> **Domain expert:** "No. If Delivered Energy cannot be read, Session Cost is unavailable."
>
> **Dev:** "If charging pauses for four minutes and resumes, is that a new Charging Session?"
> **Domain expert:** "No. Resumed charging within the 10-minute Session Grace Period continues the previous session."
>
> **Dev:** "Does this month's cost follow the electricity invoice period?"
> **Domain expert:** "No. Monthly Charging Totals use Calendar Months."
>
> **Dev:** "Should chart days, month totals, and session cost allocation use UTC boundaries?"
> **Domain expert:** "No. They use Portugal Local Time, including daylight saving time transitions."
>
> **Dev:** "Should the household be able to change the timezone?"
> **Domain expert:** "No. Portugal Local Time is fixed for this product."
>
> **Dev:** "Is Hold State the only behavior for missing prices?"
> **Domain expert:** "No. Unknown Price Policy is a household setting with Hold State, Allow Charging On Unknown Price, and Disallow Charging On Unknown Price."
>
> **Dev:** "Does Hold State mean reapplying the last known wallbox permission?"
> **Domain expert:** "No. It means the Charging Controller sends no wallbox permission command while the current price is unavailable."
>
> **Dev:** "During Hold State, should the UI show the controller's desired allow or block decision?"
> **Domain expert:** "No. It should show that no wallbox permission command is being issued."
>
> **Dev:** "Should the UI expose the last wallbox command sent as a separate product state?"
> **Domain expert:** "No. Use Resolved Control Action, Desired Charging Permission when applicable, Confirmed Enforcement, Wallbox Availability, and Actual Charging State."
>
> **Dev:** "Should the app show how much money the optimizer saved?"
> **Domain expert:** "No. It should show actual modeled costs and totals, not savings claims against a hypothetical baseline."
>
> **Dev:** "Should the optimizer prefer greener electricity periods?"
> **Domain expert:** "No. Optimization is based on Displayed Price, not carbon intensity or renewable mix."
>
> **Dev:** "Should the controller stop charging when both household phones are away from home?"
> **Domain expert:** "No. Household Presence is not a charging rule."
>
> **Dev:** "If the Wallbox is unreachable, should the Charging Controller stop deciding what permission should apply?"
> **Domain expert:** "No. It should still resolve the current control action and apply it when the Wallbox becomes reachable if that action requires a command."
>
> **Dev:** "If the Wallbox is unreachable, should the UI hide the controller's desired decision?"
> **Domain expert:** "No. It may show Desired Charging Permission, but enforcement must be shown as unconfirmed."
>
> **Dev:** "How should the product know whether the car is actually charging?"
> **Domain expert:** "Use the Wallbox Trydan ChargeState. ChargeState 2 means connected and charging."
>
> **Dev:** "If the app receives fresh price push updates while away, should cached wallbox and session data look live too?"
> **Domain expert:** "Just show cached data and whether the app is currently connected to the Charging Controller. Do not add per-field freshness labels."
>
> **Dev:** "If a ChargeEnergy delta is read exactly at a 15-minute boundary, which price slot gets it?"
> **Domain expert:** "Assign it to the Price Slot that just ended."
>
> **Dev:** "Should Charge Now Mode have a special away-from-home exception?"
> **Domain expert:** "No. Away Mode allows no write operations at all."
>
> **Dev:** "If the Charging Controller restarts during Charge Now Mode, should Charge Now get a fresh 24 hours?"
> **Domain expert:** "No. Household Settings survive restart, but time-limited modes are re-evaluated against their original expiry times."
>
> **Dev:** "After a restart, should the Charging Controller wait for the next loop tick before changing the Wallbox?"
> **Domain expert:** "No. It should immediately apply the Desired Charging Permission after startup re-evaluation."

## Flagged Ambiguities

- "backend" could mean a cloud-hosted service or a local home service - resolved: charging authority belongs to the local **Charging Controller**, not a cloud service.
- "price" could mean raw OMIE market price, final bill price, or the household's modeled non-IVA price - resolved: charting and automation both use **Displayed Price**.
- "displayed price formula" could mean an unspecified supplier bill calculation - resolved: v1 uses `(OMIE + k + CS + CR) * (1 + FP) + TAR + IEC`, excluding IVA.
- "tariff profile fields" could include every formula component - resolved: v1 exposes only **Configured TAR** to the household.
- "tariff update" could mean automatic official data ingestion or household-maintained settings - resolved: the household manually edits **Tariff Profiles**.
- "tariff profile" could mean one editable current profile or effective-dated profiles over time - resolved: the household can maintain multiple effective-dated **Tariff Profiles**.
- "effective from date" could allow duplicate **Tariff Profiles** - resolved: **Effective From Date** is unique across **Tariff Profiles**.
- "deleting a tariff profile" could preserve old calculated values - resolved: deletion recalculates affected values from the next applicable earlier **Tariff Profile**, or makes them unavailable if none applies.
- "raw OMIE fallback" could provide prices without a **Tariff Profile** - resolved: no applicable **Tariff Profile** means **Displayed Price** is unavailable.
- "raw OMIE visibility" could expose implementation input prices to the household - resolved: user-facing price views show **Displayed Price** only.
- "negative price" could mean raw OMIE only or invalid **Displayed Price** - resolved: **Displayed Price** can technically be negative and behaves normally under the threshold rule.
- "OMIE interval" could mean hourly prices expanded into 15-minute slots - resolved: OMIE data is 15-minute data and maps directly to **Price Slots**.
- "current-day price availability" could require stale timers or partial-day handling - resolved: v1 treats current-day prices as available or unavailable, with no extra stale-data timeout.
- "price threshold" could vary by time or schedule - resolved: **Price Threshold** is one global household setting in v1.
- "price threshold range" could follow dynamic chart rescaling - resolved: in v1, **Price Threshold** is selectable only within the default 0 to 30 cents per kWh boundaries.
- "price threshold comparison" could be exclusive - resolved: **Price Threshold** comparison is inclusive.
- "negative displayed price" could need a special mode - resolved: negative **Displayed Prices** are always allowed under **Threshold Charging**.
- "historical displayed price" could preserve old tariff calculations or reflect the current tariff model - resolved: retained historical **Displayed Prices** can be recalculated from the **Tariff Profile** **Effective From Date** onward.
- "optimize charging" could mean simple threshold control or goal-based scheduling - resolved: first version uses **Threshold Charging**; goal-based scheduling is a later feature.
- "charging history" could be split by vehicle - resolved: v1 is **Wallbox**-level only and does not identify vehicles.
- "override" could mean changing the threshold or temporarily ignoring it - resolved: changing the **Price Threshold** is normal configuration; **Charge Now Mode** temporarily ignores it.
- "charge now" could require a current **Displayed Price** - resolved: **Charge Now Mode** can start while the current **Displayed Price** is unavailable.
- "charge now" could be impossible to stop early - resolved: **Charge Now Mode** can be cancelled before expiry.
- "charge now" could be reactivated while active to extend its timer - resolved: active **Charge Now Mode** can only be deactivated.
- "charge now expiry" could require a persistent expired UI state - resolved: after expiry, **Charge Now Mode** is shown as inactive.
- "hourly prices" could mean the authoritative data model - resolved: OMIE data is 15-minute data, and **Price Slots** are authoritative.
- "local time" could mean device timezone or Portugal civil time - resolved: day, month, **Price Slot**, and session allocation boundaries use **Portugal Local Time**.
- "timezone" could be a household setting - resolved: **Portugal Local Time** is fixed for this product.
- "do nothing" for missing prices could mean ignore the error, reapply a previous decision, or leave the wallbox untouched - resolved: **Hold State** sends no wallbox permission command while the current price is unavailable.
- "unknown price policy" could mean fixed behavior or a household setting - resolved: **Unknown Price Policy** is a tri-state household setting.
- "home" could mean household members are present or the car is available - resolved: **Household Presence** is not used for charging eligibility.
- "away" could mean remote control or a freshness-managed view - resolved: **Away Mode** is read-only, shows cached data without per-field freshness labels, and exposes current controller connection status.
- "away mode write" could allow specific control exceptions - resolved: **Away Mode** allows no write operations.
- "wallbox unavailable" could stop controller decisions - resolved: the **Charging Controller** still resolves the current control action while the **Wallbox** is unavailable.
- "desired permission" could imply confirmed wallbox enforcement - resolved: if the **Wallbox** is unavailable, enforcement is unconfirmed.
- "charging" could mean allowing the wallbox to charge or the car actually receiving energy - resolved: **Charging Permission** and **Charging Session** are distinct.
- "session cost" could be based on allowed time or actual energy delivery - resolved: **Session Cost** uses **Delivered Energy**.
- "unreadable wallbox" could justify estimating cost from allowed time - resolved: missing **Delivered Energy** makes **Session Cost** unavailable.
- "historical session cost" could mean an immutable original value or the best current estimate - resolved: **Session Cost** is recalculated in place.
- "savings" could imply a hypothetical charging baseline - resolved: v1 avoids savings claims and shows actual modeled costs only.
- "optimization" could include carbon intensity or renewable mix - resolved: optimization is based on **Displayed Price** only.
- "session end" could mean the first instant energy delivery stops or the end of a short pause - resolved: the **Session Grace Period** is 10 minutes.
- "month" could mean calendar month or supplier billing period - resolved: **Monthly Charging Total** uses **Calendar Months**.
- "threshold practicality" could mean warning the household or simply describing available windows - resolved: **Charging Window** information is descriptive only.
- "hold state" could include a stale-data timeout after prolonged missing prices - resolved: **Hold State** has no stale-data timeout.
- "hold state" could be renamed to a longer behavior-descriptive term - resolved: keep **Hold State** as the canonical term, with its behavior defined precisely.
- "hold state" could still display a desired allow or block decision - resolved: **Hold State** displays that no wallbox permission command is being issued.
- "override" during **Hold State** could imply a separate force-allow or force-block mode - resolved: use normal household control changes instead.
- "last command sent" could be a user-facing control state - resolved: v1 does not need it; use **Resolved Control Action**, **Desired Charging Permission**, **Confirmed Enforcement**, **Wallbox Availability**, and **Actual Charging State**.
- "actual charging" could be inferred from permission or windows - resolved: use Trydan `ChargeState`, with `2` meaning connected and charging.
- "charge energy boundary" could assign a delta to the slot starting at the read time - resolved: a boundary delta belongs to the **Price Slot** that just ended.
- "cached data freshness" could require per-field stale labels - resolved: show cached data as cached data and expose current **Charging Controller** connection status.
- "restart" could reset settings or extend timed modes - resolved: **Household Settings** survive restart, and time-limited modes keep their original expiry times.
- "startup" could wait for a periodic control tick before applying control - resolved: startup immediately applies the re-evaluated control action when it requires a **Wallbox** command.
