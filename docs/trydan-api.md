# Trydan V2C HTTP API

This is the local HTTP API reference for the Trydan V2C wallbox, based on the API sheet for firmware version `2.1.16` and later.

All documented calls are HTTP `GET` requests to the wallbox on the local network.

## Base URL

Use the wallbox IP address as the host:

```text
http://<trydan-ip>
```

The API sheet shows examples with `XXX.XXX.XXX.XXX` as the placeholder address.

## Endpoints

| Purpose | Request |
| --- | --- |
| Read real-time data | `GET http://<trydan-ip>/RealTimeData` |
| Read one keyword value | `GET http://<trydan-ip>/read/<KeyWord>` |
| Write data | `GET http://<trydan-ip>/write/<KeyWord>=<Value>` |

Write requests put the keyword and value in the URL path, not in a JSON body or query string.

Example write requests:

```text
GET http://<trydan-ip>/write/Locked=1
GET http://<trydan-ip>/write/Intensity=16
GET http://<trydan-ip>/write/Dynamic=0
```

## Value Conventions

- Keyword names are case-sensitive and should be sent exactly as documented.
- `Write enabled` means the keyword may be sent through `/write/<KeyWord>=<Value>`.
- `N` in `Write enabled` means read-only.
- `Y` in `Write enabled` means writable.
- `N/S` is the source API's yes/no unit label: `N` means no (`Nao` / `No`) and `S` means yes (`Sim` / `Si`).
- Some `N/S` fields are represented by numeric status or mode codes in the HTTP payload. In those cases, use the numeric values listed in the field description.
- In `/RealTimeData`, numeric values are JSON numbers. `ID`, `SSID`, and `IP` are JSON strings.
- In `/read/<KeyWord>`, the response is the raw scalar value for that keyword.

No authentication, request headers, write acknowledgement shape, or error response format is defined in the provided API sheet.

## Real-Time Data Response

`GET /RealTimeData` returns a JSON object with wallbox state, charging telemetry, configuration values, and Wi-Fi metadata.

Example response shape:

```json
{
  "ID": "XXXXXX",
  "ChargeState": 0,
  "ChargePower": 0.00,
  "VoltageInstallation": 0,
  "ChargeEnergy": 0.00,
  "SlaveError": 0,
  "ChargeTime": 0,
  "HousePower": 0,
  "FVPower": 0.00,
  "Paused": 0,
  "Locked": 0,
  "Timer": 0,
  "Intensity": 6,
  "Dynamic": 0,
  "MinIntensity": 6,
  "MaxIntensity": 32,
  "PauseDynamic": 0,
  "DynamicPowerMode": 1,
  "ContractedPower": 4700,
  "SSID": "ssid",
  "IP": "0.0.0.0",
  "SignalStatus": 3
}
```

The keyword table in the API sheet includes `ChargeMode`, `LightLED`, and `LogoLED`, but those fields are not present in the sample `/RealTimeData` payload. This is intentional behavior by the API designers, these values can only be read directly through the /read endpoint.

## Single Keyword Read Response

`GET /read/<KeyWord>` returns the direct value for that keyword. The response is not wrapped in JSON and does not include a field name.

Example:

```text
GET http://<trydan-ip>/read/ChargeEnergy
```

Example response body:

```text
17.2345
```

Treat the response body as a raw scalar value and parse it according to the keyword's documented unit and value map.

## Keyword Reference

| Keyword | Write enabled | Unit | Description |
| --- | --- | --- | --- |
| `ChargeState` | `N` | `N/S` | Charge point state. See [ChargeState Values](#chargestate-values). |
| `ChargePower` | `N` | `W` | Current charging power. |
| `VoltageInstallation` | `Y` | `V` | Installation voltage. |
| `ChargeEnergy` | `N` | `kWh` | Current charging session energy. |
| `ChargeMode` | `Y` | `N/S` | Charging mode. See [ChargeMode Values](#chargemode-values). |
| `SlaveError` | `N` | `N/S` | Communication state for the wallbox's external household power meter. See [Slave And HousePower](#slave-and-housepower) and [SlaveError Values](#slaveerror-values). |
| `ChargeTime` | `N` | `s` | Current charging session time. |
| `HousePower` | `N` | `W` | House power consumption reported by the wallbox from its external household power meter. |
| `FVPower` | `N` | `W` | Photovoltaic power generation. |
| `Paused` | `Y` | `N/S` | Pause state of the current charging session. |
| `Locked` | `Y` | `N/S` | Charge point disabling state. `0` means enabled; `1` means disabled. |
| `Timer` | `Y` | `N/S` | Charge point timer state. `1` means timer on; `0` means timer off. |
| `Intensity` | `Y` | `A` | Intensity offered by the charge point. |
| `Dynamic` | `Y` | `N/S` | Dynamic intensity modulation state. `0` means disabled; `1` means enabled. |
| `MinIntensity` | `Y` | `A` | Minimum intensity limit offered by the charge point. |
| `MaxIntensity` | `Y` | `A` | Maximum intensity limit offered by the charge point. |
| `PauseDynamic` | `Y` | `N/S` | Dynamic control modulation pause state. `0` means modulating; `1` means not modulating. |
| `LightLED` | `Y` | `%` | LED intensity percentage from `0` to `100`. |
| `LogoLED` | `Y` | `%` | Logo LED intensity percentage from `0` to `100`. |
| `DynamicPowerMode` | `Y` | `N/S` | Dynamic power mode. See [DynamicPowerMode Values](#dynamicpowermode-values). |
| `ContractedPower` | `Y` | `W` | Contracted power in watts. |

## Response-Only Metadata

These fields appear in the sample `/RealTimeData` response but are not listed in the write/read keyword table from the API sheet.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | string | Wallbox identifier. |
| `SSID` | string | Wi-Fi SSID. |
| `IP` | string | Wallbox IP address. |
| `SignalStatus` | number | Wi-Fi signal status code. The provided API sheet shows `3` in the example response but does not define the code map. |

## ChargeState Values

`ChargeState` is read-only and should be used as the wallbox-reported actual charging state.

| Value | State | Meaning |
| --- | --- | --- |
| `0` | State A | Waiting EV. |
| `1` | State B | Car connected. |
| `2` | State C | Car charging. |
| `4` | State F | System failure or leak detected. |
| `5` | State E | Control pilot state E error or ground failure. |
| `6` | State D | Ventilation required. |

The API sheet does not list a value `3`.

## ChargeMode Values

`ChargeMode` is writable.

| Value | Meaning |
| --- | --- |
| `0` | Monophasic. |
| `1` | Threephasic. |
| `2` | Mixed. |

## Slave And HousePower

In this installation, `SlaveError` refers to the wallbox's access to the external household power meter installed at the main breaker panel. The wallbox uses that meter to know the current whole-house power draw.

`HousePower` is the house power value obtained by the wallbox through that external metering path. If `SlaveError` reports a communication, reading, wrong IP, missing slave, no response, or clamp-related problem, treat `HousePower` as unavailable or unreliable rather than as a trustworthy `0 W` reading.

## SlaveError Values

`SlaveError` is read-only.

| Value | Meaning |
| --- | --- |
| `00` | No error. |
| `01` | Communication. |
| `02` | Reading. |
| `03` | Slave. |
| `04` | Waiting Wi-Fi. |
| `05` | Waiting communication. |
| `06` | Wrong IP. |
| `07` | Slave not found. |
| `08` | Wrong slave. |
| `09` | No response. |
| `10` | Clamp not connected. |

The sample JSON encodes this field as a number, so leading zeros may not be preserved in parsed responses.

## DynamicPowerMode Values

`DynamicPowerMode` is writable.

| Value | Meaning |
| --- | --- |
| `0` | Timed Power enabled. |
| `1` | Timed Power disabled. |
| `2` | Timed Power disabled and Exclusive Mode set. |
| `3` | Timed Power disabled and Min Power Mode set. |
| `4` | Timed Power disabled and Grid+FV mode set. |
| `5` | Timed Power disabled and Stop Mode set. |

## Writable Fields

The following fields may be written through `GET /write/<KeyWord>=<Value>`:

| Keyword | Unit | Value notes |
| --- | --- | --- |
| `VoltageInstallation` | `V` | Installation voltage. |
| `ChargeMode` | `N/S` | `0` monophasic, `1` threephasic, `2` mixed. |
| `Paused` | `N/S` | Pause state of current charging session. |
| `Locked` | `N/S` | `0` enabled, `1` disabled. |
| `Timer` | `N/S` | `1` timer on, `0` timer off. |
| `Intensity` | `A` | Offered current. |
| `Dynamic` | `N/S` | `0` disabled, `1` enabled. |
| `MinIntensity` | `A` | Minimum offered current limit. |
| `MaxIntensity` | `A` | Maximum offered current limit. |
| `PauseDynamic` | `N/S` | `0` modulating, `1` not modulating. |
| `LightLED` | `%` | `0` to `100`. |
| `LogoLED` | `%` | `0` to `100`. |
| `DynamicPowerMode` | `N/S` | `0` to `5`; see [DynamicPowerMode Values](#dynamicpowermode-values). |
| `ContractedPower` | `W` | Contracted power in watts. |

## Read-Only Fields

The following fields are telemetry or status values and should not be written:

| Keyword | Unit | Description |
| --- | --- | --- |
| `ChargeState` | `N/S` | Charge point state. |
| `ChargePower` | `W` | Current charging power. |
| `ChargeEnergy` | `kWh` | Current charging session energy. |
| `SlaveError` | `N/S` | Communication state for the wallbox's external household power meter. |
| `ChargeTime` | `s` | Current charging session time. |
| `HousePower` | `W` | House power consumption reported by the wallbox from its external household power meter. |
| `FVPower` | `W` | Photovoltaic power generation. |
