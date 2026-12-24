# G-50A / GB-50A XML Protocol Reference

Unofficial reverse-engineered reference for the centralized-controller XML protocol used by Mitsubishi Electric's G-50A / GB-50A (and close relatives — G-50, G-50B, G-50BA). All findings come from disassembling the controller's own Java applets, `g50.jar` and `g50pub.jar`, served directly by the controller at `/g50.jar` and `/g50pub.jar`.

The same protocol is also spoken by the newer **AE-200 / EW-50** family (verified on **EW-50E** firmware 7.70). Newer firmware emits a few additional attributes (e.g. `SubModel` on `MnetGroupRecord`) but envelope, command verbs, and the runtime `<Mnet>` schema are unchanged.

> **Status**: in-progress. The runtime control subset (sections 2–4) is confirmed working against a live controller. Group registration and authenticated maintenance operations (sections 5–6) are reconstructed from class fields and have not all been verified end-to-end.

## 1. Transport

- HTTP/1.0, `POST /servlet/MIMEReceiveServlet`
- `Content-Type: text/xml`, `Content-Length` set
- Body is a single `<Packet>` envelope, UTF-8
- No HTTP-level authentication (`Authorization`, cookies, `WWW-Authenticate` are all absent in `g50/core/HttpClientNml`). Authentication happens *inside* the XML envelope — see §6.
- Single endpoint constant: `HttpClient.DEFAULT_URL = "/servlet/MIMEReceiveServlet"` (`g50/core/HttpClient`).

## 2. Envelope

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Packet>
  <Command>getRequest</Command>           <!-- or setRequest -->
  <!-- optional: UserAuth, Client/Server, Display, Delivery, DestinationManager, LonDevice, ViewManager -->
  <DatabaseManager>
    <!-- subsystem queries / mutations -->
  </DatabaseManager>
</Packet>
```

Top-level vocabulary (`g50/core/G50XmlTb`):

| Element | Purpose |
|---|---|
| `Packet` | Envelope root |
| `Command` | Text content: `getRequest` or `setRequest` |
| `Client`, `Server` | Optional endpoint identifiers |
| `Database`, `DatabaseManager` | Container for record-style subsystems |
| `Delivery`, `DestinationManager`, `DestinationDomain`, `DestinationCategory`, `SourceDomain`, `SourceManager` | Routing in multi-controller setups (TG-2000A) |
| `Display`, `LonDevice`, `ViewManager` | Misc |
| `UserAuth` | Authentication tokens for the request (see §6) |

Error responses use `<Command>getErrorResponse</Command>` (or `setErrorResponse`) with `<ERROR Point="..." Code="..." Message="..."/>`. Multiple `<ERROR>` elements can appear in one response.

Observed error codes:

| Code | Message | Trigger |
|---|---|---|
| `0001` | `Unknown Object` | Element not supported by this firmware (e.g. `<ConnectionInfo/>`) |
| `0101` | `Unknown Attribute` | Attribute placed on the wrong element (e.g. `Group` on `<ScheduleControl>` itself rather than on its child list elements). |
| `0102` | `Insufficiency Attribute` | A required attribute is missing (e.g. `Pattern` omitted on a `<WPatternList>` query). |
| `0201` | `Invalid Value` | Attribute value failed per-field validation. `Point` is reported as `<AttributeName>[<your value>]`. Other attributes in the same request may have applied successfully — always `getRequest` to confirm. |

## 3. DatabaseManager subsystems

`g50/apl/ControlGroup` exposes the following list types under `<DatabaseManager><ControlGroup>...</ControlGroup></DatabaseManager>`, each with both read (`getRequest`) and write (`setRequest`) support:

| Element | Record element | Purpose |
|---|---|---|
| `MnetGroupList` | `MnetGroupRecord` | Logical groups (HomeKit "rooms"): one group = one or more M-NET units treated together |
| `MnetList` | `MnetRecord` | Per-group display names |
| `AreaList` | `AreaRecord` | Areas/zones |
| `AreaGroupList` | `AreaGroupRecord` | Group-to-area assignment |
| `McList` | `McRecord` | Maintenance Controllers (MC / MC-p / MC-t) |
| `McNameList` | `McNameRecord` | MC display names |
| `InterlockList` | `InterlockRecord` | Cross-unit interlocks |
| `DdcInfoList` | `DdcInfoRecord` | Direct Digital Controllers (DIDO/AI/PI extension units) |
| `ViewInfoList` | `ViewInfoRecord` | Floor-plan view info |

Direct M-NET runtime control lives one level up, directly under `<DatabaseManager>`:

| Element | Class | Purpose |
|---|---|---|
| `Mnet` | `g50/apl/Mnet` | Per-group runtime state (Drive, Mode, SetTemp, ...) — see §4 |

Other top-level subsystems (each handled by its own `g50/apl/*` class — `Alarm`, `Clock`, `SummerTime`, `EnergyControl`, `FunctionControl`, `LANRouter`, `Measure`, `ScheduleControl`, `SystemData`, `UserAuth`, ...). These follow the same `getData`/`setData` pattern but are not documented here yet.

## 4. Runtime control: the `<Mnet>` element

Used by both `getRequest` (read state) and `setRequest` (write commands) against an already-registered group. **No authentication required** — `getRequest` and `setRequest` Drive/Mode/Temp work anonymously against the controller (confirmed in this plugin, see [lib/mnet_client.js](../lib/mnet_client.js)).

### 4.1 Read all state for a group

```xml
<Packet>
  <Command>getRequest</Command>
  <DatabaseManager>
    <Mnet Group="1" Bulk="*"/>
  </DatabaseManager>
</Packet>
```

The response carries `<Mnet Group="1" Bulk="..."/>` with an opaque, hex-encoded payload. Decoding is implemented in `g50/apl/MnetGroupBulk` (and parsed locally in [lib/mnet_parser.js](../lib/mnet_parser.js)). The bulk's logical fields are enumerated in `g50/apl/MnetGroupTb`:

```
Drive, DriveItem, Mode, ModeItem, ModeStatus, SetTemp, SetTempItem, FanSpeed,
AirDirection, AirAutoSW, AirDirectionSW, AirStageSW, AutoMax, AutoMin, AutoModeSW,
BypassSW, ControlValue, CoolMax, CoolMin, DryModeSW, EnergyControl, ErrorSign,
FanAutoSW, FanModeSW, FanSpeedSW, FilterItem, FilterSign, GroupNameLcd,
HeatMax, HeatMin, HeatRecoverySW, IcKind, InletTemp, LcAutoSW, MaxSaveValue,
MidTempSW, Model, RemoCon, Schedule, SwingSW, TempDetail, TempLimit,
TempLimitCool, TempLimitHeat, TurnOff, Ventilation, VentilationSW
```

`*SW` fields are capability flags (whether the unit supports a feature), not state.

### 4.2 Write runtime state

Each attribute in the table below can be written individually or **combined into a single `<Mnet>` element**; both forms are accepted (verified). Multiple `<Mnet>` elements for different groups can also be packed into one `setRequest`.

```xml
<!-- one attribute at a time (what the current plugin code does — needlessly chatty) -->
<Mnet Group="N" Drive="ON"/>
<Mnet Group="N" Mode="HEAT"/>
<Mnet Group="N" SetTemp="22.0"/>

<!-- combined: same effect, one round-trip -->
<Mnet Group="N" Drive="ON" Mode="HEAT" SetTemp="22.0" FanSpeed="LOW" AirDirection="SWING"/>

<!-- multiple groups in one Packet -->
<DatabaseManager>
  <Mnet Group="2" Drive="ON" Mode="HEAT" SetTemp="25"/>
  <Mnet Group="3" Drive="ON" Mode="HEAT" SetTemp="25"/>
</DatabaseManager>
```

Attribute set:

| Attribute | Values |
|---|---|
| `Drive` | `ON` / `OFF` / `TESTRUN` |
| `Mode` | see §4.3 |
| `SetTemp` | decimal degrees in the controller's `TempUnit` (C or F) |
| `FanSpeed` | see §4.3 |
| `AirDirection` | see §4.3 |

### 4.3 Enum values (`g50/apl/MnetGroupValTb`)

**Drive**: `ON`, `OFF`, `TESTRUN`

**Mode** (full set the firmware knows about):

```
AUTO, COOL, HEAT, DRY, FAN, AUTOCOOL, AUTOHEAT, LC_AUTO,
BYPASS, BAHP, HEATRECOVERY, DEFLOST, OUTCOOL, PANECOOL, PANEHEAT, VENTILATE
```

The everyday user-settable subset is `AUTO`, `COOL`, `HEAT`, `DRY`, `FAN`. `AUTOCOOL`/`AUTOHEAT` are reported by the unit when in AUTO mode and currently cooling/heating. The rest describe special equipment states (defrost, bypass, heat-recovery cycles, ventilation-only units).

**FanSpeed**: `AUTO`, `LOW`, `MID1`, `MID2`, `HIGH`
**FanSpeed capability** (`FanSpeedSW`): `NONE`, `2STAGES`, `3STAGES`, `4STAGES`

**AirDirection**: `AUTO`, `SWING`, `HORIZONTAL`, `VERTICAL`, `MID0`, `MID1`, `MID2`
**AirStage capability** (`AirStageSW`): `4STAGES`, `5STAGES`

**Model** codes (`g50/apl/MnetGroupValTb` MODEL_*):

```
NONE, NOUSE, TMP, QQ,
IC,  OC,  OCi,        ← indoor unit / outdoor unit / (OCi unidentified)
AN,  BC, BS,
CDC, CR,  DC, DDC,
FU, GR, GW, IDC, IU,
KA, KIC, LC, MA,
MC, MCp, MCt, ME,
OS, RC, SC, SR, ST, TR, TU, VDC, AIC
```

**Authoritative meanings**, from the MainteToolNet manual (WT03939X75) §8 *Explanation of
Terminology* — these are the tool's *Attribute* codes and they line up with this enum:

| Code | Meaning | | Code | Meaning |
|---|---|---|---|---|
| `IC` | Indoor unit | | `SC` | System controller |
| `OC` | **Outdoor unit** (heat source unit) | | `TR` | Central controller |
| **`OS`** | **Outdoor Sub Unit** — the slave outdoor unit | | `RC` | Remote controller |
| `BC` / `BS` | BC controller | | `GR` | Group remote controller |
| `LC` | Lossnay | | `AN` | Multi panel controller |
| `FU` | Fresh master | | `MA` | M-NET converter for K-control |
| `MC` | Measuring controller | | `KA` | K-control converter for M-NET |
| `IU` | ICE-Y sub controller | | | |

The manual also lists codes this enum does not carry (`CG` control gateway, `VR` VAV remote, `MB`
parallel interface, `AR`/`FR` air-handling and fan-coil remotes, `SE` remote sensor, `HB`/`HS` hybrid
VRF branch controllers, `HU` hydro unit, `AH` air-handling unit, `FL` fan coil, `FA` filter unit,
`CA` CAV controller, `BU` booster, `AU` water HEX, `CE`/`CL` hot-water heat pump main/sub, `AHC`
advanced HVAC controller) — newer equipment than this firmware knows about.

Still unidentified in this enum: `OCi`, `CDC`, `CR`, `DC`, `DDC`, `GW`, `IDC`, `KIC`, `MCp`, `MCt`,
`ME`, `SR`, `ST`, `TU`, `VDC`, `AIC`, `NONE`, `NOUSE`, `TMP`, `QQ`.

**`OS` matters most here:** it is the second and subsequent outdoor unit of a refrigerant system
built from more than one, and its presence is the authoritative test for whether a loop is multi-OC
(see the `F`/`Foc` note in §8f).

⚠️ **The manual's own main-screen glossary defines `Intake` as "Room temperature".** That is the
conflation to be careful about: the value is the indoor unit's *intake* reading, and the tool — like
the XML's `InletTemp` — presents it as if it were the room's. A unit whose intake sensor is wrong or
badly sited will therefore misreport the room in both the GUI and the protocol. See §8l.

For HomeKit-relevant home installations, **`IC`** is the only one we filter on (indoor unit) — see [lib/mnet_client.js:107](../lib/mnet_client.js#L107).

### 4.4 Bulk poll multiple groups in one request

```xml
<Packet><Command>getRequest</Command>
  <DatabaseManager>
    <Mnet Group="1" Bulk="*"/>
    <Mnet Group="2" Bulk="*"/>
    ...
  </DatabaseManager>
</Packet>
```

This is how [lib/mnet_client.js:fetchAllGroups](../lib/mnet_client.js#L132) implements its 2-second status poll.

## 5. Group registration (Maintenance)

> **Reconstruction.** Schema derived from `g50/apl/MnetGroupRecord`, `g50/apl/MnetRecord`, `g50/apl/ControlGroup`. Not yet verified end-to-end. Almost certainly requires `<UserAuth>` (§6).

### 5.1 Read current group list

```xml
<Packet><Command>getRequest</Command>
  <DatabaseManager>
    <ControlGroup>
      <MnetGroupList/>
    </ControlGroup>
  </DatabaseManager>
</Packet>
```

Response (when populated):

```xml
<MnetGroupList>
  <MnetGroupRecord Group="1" Model="IC" Address="1" Contact="0"/>
  <MnetGroupRecord Group="2" Model="IC" Address="2" Contact="0"/>
  ...
</MnetGroupList>
```

| `MnetGroupRecord` attr | Meaning |
|---|---|
| `Group` | Logical group number (1-50, see §5.3) |
| `Model` | Unit type code (§4.3); `IC` for indoor units |
| `Address` | Physical M-NET bus address of the unit (1-50 for IC, see `Mnet.IC_ADDRESS_MIN/MAX`) |
| `Contact` | "Contact" / hand-controller flag — typically `0` |
| `SubModel` *(EW-50E / AE-200 family only)* | Optional refined classification. Frequently empty even when present. Older G-50A / GB-50A firmware does not emit this attribute. |

Group numbers can be **sparse** in practice (missing IDs between registered groups) and may **exceed 30** — observed up to 38 on a 34-unit install. Clients that derive accessory identity from group numbers should treat them as opaque keys, not consecutive indices.

### 5.2 Write the group list

```xml
<Packet><Command>setRequest</Command>
  <DatabaseManager>
    <ControlGroup>
      <MnetGroupList>
        <MnetGroupRecord Group="1" Model="IC" Address="1"/>
        <MnetGroupRecord Group="2" Model="IC" Address="2"/>
        <MnetGroupRecord Group="3" Model="IC" Address="3"/>
        <MnetGroupRecord Group="4" Model="IC" Address="4"/>
        <MnetGroupRecord Group="5" Model="IC" Address="5"/>
      </MnetGroupList>
      <MnetList>
        <MnetRecord Group="1" GroupNameLcd="ROOM1" GroupNameWeb="Room 1"/>
        <MnetRecord Group="2" GroupNameLcd="ROOM2" GroupNameWeb="Room 2"/>
        <!-- one MnetRecord per group; see §5.2 quirks below -->
      </MnetList>
    </ControlGroup>
  </DatabaseManager>
</Packet>
```

No `<UserAuth>` required — see §6. Set requests on `ControlGroup` are accepted anonymously.

`GroupNameLcd` is the short name shown on the controller's LCD and on simple remote controllers. `GroupNameWeb` is the longer name shown in the web UI.

**Empirically observed validation rules** (probed against firmware copyright 2002-2007):

| Field | Behaviour |
|---|---|
| `GroupNameLcd` | Fixed 10-byte field, space-padded. Character-set restricted: lowercase Latin letters are **silently stripped** (not errored). Writing a mixed-case string like `"Mixedcase"` results in stored value `"M         "` (only the leading uppercase `M` survives). Try uppercase ASCII first; the LCD's character ROM likely only includes a subset of CP-437. |
| `GroupNameWeb` | Stricter validator: `<ERROR Point="GroupNameWeb[<your value>]" Code="0201" Message="Invalid Value"/>`. Rejects multi-word lowercase ASCII strings. Length limit, charset, or both — not yet pinned down. The field gets cleared to `""` when rejected. |

**Important: non-atomic writes**. A `setErrorResponse` does **not** mean nothing was written. The above probe was logged as `setErrorResponse` with errors on every `GroupNameWeb`, yet the `MnetGroupList` part of the same request succeeded fully and the `GroupNameLcd` fields were partially applied (with stripping). After any `setErrorResponse`, always `getRequest` to see what actually persisted.

### 5.3 Address / group ranges (`g50/apl/Mnet`, `g50/apl/Common`)

| Constant | Range | Notes |
|---|---|---|
| `Mnet.IC_ADDRESS_MIN` / `MAX` | 1..50 | Indoor unit M-NET addresses |
| `Mnet.OC_ADDRESS_MIN` / `MAX` | 51..100 | Outdoor unit addresses (`OC_ADDRESS_OFFSET` = 50) |
| `Mnet.ADDRESS_MIN` / `MAX` | 1..255 | Hard protocol range |
| `ControlGroup.ADDRESS_MIN` / `MAX` | — | Group-number range (typically 1..50 on G-50A) |

### 5.4 What is NOT registered through `MnetGroupList`

Sub-elements of a group beyond the head unit (e.g. a remote controller attached to the same group, or a second IC slaved off the first) are typically registered via separate sub-records. The applet additionally writes:

- `<McList>` / `<McNameList>` — remote controllers in the system
- `<InterlockList>` — relations like "turn off group A when group B turns off"
- `<AreaList>` / `<AreaGroupList>` — only used by the area-based UI

For a simple installation (5 IC units, each its own group, no second remote, no interlocks), the §5.2 request alone should suffice. To-be-verified.

## 6. Authentication (`g50/apl/UserAuth`, `g50/apl/Crypt`)

> **Verified by disassembly: the XML protocol is unauthenticated.** `UserAuth` exists only as a UI gate inside the applet — it controls which panels are enabled after "login" — but the controller itself does not validate authentication on incoming HTTP requests. Privileged writes (group registration, network config, user-list edits) are accepted from any client on the LAN.
>
> Evidence:
> - `g50/core/HttpClient` is a 2-method interface (`sendXML`, `getBody`) with no auth state. `HttpClientNml` constructors take only `(host, port[, proxy, ...])` — never credentials.
> - `g50/apl/ControlGroup` and `g50/apl/Mnet` (the classes that build all the `setRequest` packets) contain **zero** references to `UserAuth`, `Crypt`, `AuthID`, `AuthKey` or `Password` in their bytecode.
> - `UserAuth` is referenced only by UI classes: `G50Applet`, `LoginSettings`, `UserRecordSettings*`, `UserRecord*Panel*`, and the `View*SettingsPanel` classes that filter visible groups by `AvailableGroup`.
>
> This is the trust model these controllers were designed under (LAN-isolated, behind a building's management network). Treat any G-50A reachable from a non-trusted network as effectively unauthenticated — segment it.

### 6.1 User categories

`g50/apl/UserAuth` exposes three categories:

| Constant | XML value | Default credentials (factory) |
|---|---|---|
| `USER_CATEGORY_PUBLIC_USER` | `PublicUser` | None (anonymous read) |
| `USER_CATEGORY_ADMINISTRATOR` | `Administrator` | `administrator` / `admin` (confirm with manual) |
| `USER_CATEGORY_MAINTENANCE` | `Maintenance` | `initial` / `init` (confirm with manual) |

### 6.2 Vocabulary

`UserAuth` element attributes (from `g50/apl/UserAuth` constants):

| XML name | Constant | Notes |
|---|---|---|
| `AuthID` | `AUTH_ID` | Session token issued by the controller |
| `AuthKey` | `AUTH_KEY` | Session secret, also issued by the controller |
| `PasswordKey` | `PASSWORD_KEY` | Encrypted form of `Password` for transport |
| `HtmlKey` | `HTML_KEY` | Used by the HTML-based UI variants |

User record (`g50/apl/UserRecord`):

| XML name | Notes |
|---|---|
| `User` | Username |
| `Password` | Cleartext (never sent over the wire — `PasswordKey` is used) |
| `UserCategory` | `Administrator` / `Maintenance` / `PublicUser` |
| `AvailableGroup` | Comma-separated list of group numbers this user is allowed to control |
| `Html` | HTML flag |
| `HtmlKey` | HTML-key encrypted form |
| `AuthID`, `AuthKey` | Persisted session info |

### 6.3 Login flow (reconstructed)

The applet's `LoginSettings` panel:

1. Reads `<UserList>` and a controller-provided random seed via `getRequest UserAuth`.
2. Computes `PasswordKey` = `Crypt.encryption(password, key)` where `key` is derived via `Crypt.createKey()` from the seed and a per-user salt.
3. Sends `setRequest UserAuth` with `<User name="..." PasswordKey="..."/>` (no cleartext password).
4. Controller responds with the user's `AuthID` and `AuthKey`.
5. Subsequent privileged requests carry `<UserAuth AuthID="..." AuthKey="..."/>` inside the `Packet`.

### 6.4 `Crypt` algorithm (`g50/apl/Crypt`)

`Crypt` only exposes:

```
public static String encryption(String plaintext, String key)
public static String decryption(String ciphertext, String key)
public static String createKey(String seed, int rounds)
```

Internals: builds a `StringBuffer`, walks `charAt`, calls `random`, calls `parseInt`. This is a custom string-level cipher — not AES/DES. It exists to keep cleartext passwords off the wire over plain HTTP; it is not strong cryptography.

### 6.5 Important: Crypt scope

Crypt is used for **credential fields only** (`PasswordKey`, `HtmlKey`, derivation of `AuthKey`). The XML payload itself is **not** encrypted — runtime control `setRequest`s containing `Drive="ON"` are sent in cleartext today by [lib/mnet_client.js](../lib/mnet_client.js) and work fine.

## 6a. ScheduleControl — timers / weekly + yearly programs

Reconstructed from `g50/apl/ScheduleControl`, `g50/apl/PatternRecord`, `g50/apl/WPatternRecord`, `g50/apl/YPatternRecord`. Reads against a live controller confirm the element/attribute names below.

### 6a.1 Wire shape

```xml
<DatabaseManager>
  <ScheduleControl>
    <TodayList Group="N"/>                <!-- today's computed events -->
    <WPatternList Group="N" Pattern="P"/> <!-- weekly events for day P (1..7) -->
    <YPatternList Group="N" Pattern="P"/> <!-- yearly slot P -->
    <YearlyList Group="N"/>               <!-- calendar: day → Y-pattern index -->
  </ScheduleControl>
</DatabaseManager>
```

The `Group` attribute lives on each child list, not on `<ScheduleControl>` itself. To target multiple groups in one packet, replace `Group="N"` with `MultiGroup="<bitstring>"` — a per-group enable bitmap (see `ScheduleControl.MULTI_GROUP_ENABLE/DISABLE`).

**`Pattern` is day-of-week, range 1..7** on G-50A/GB-50A firmware (`Pattern=1` is **Sunday**, 2=Monday, …, 7=Saturday). `Pattern>=8` returns `0201 Invalid Value`. Verified against a live controller where the populated `WPatternList` for `Pattern=2..6` matched the contents of `TodayList` on a Tuesday — i.e. weekday patterns hold three events each, while weekend patterns (1, 7) hold one.

`TodayList Group="N"` returns the controller-computed event list for today — the union of the relevant day's `WPatternRecord`s plus any `YearlyList`/`YPatternList` override that applies to today's date. Useful as a sanity check on schedule wiring without having to figure out which day-of-week index the controller uses.

### 6a.2 Pattern records

`WPatternRecord` and `YPatternRecord` share fields from `PatternRecord`:

| Attribute | Meaning |
|---|---|
| `Index` | Event index within the day (1 = first scheduled change of the day, 2 = second, …) |
| `Hour`, `Minute` | Time of day |
| `Drive` | `ON` / `OFF` (only meaningful when `DriveItem` enables it) |
| `Mode` | Runtime Mode enum (only meaningful when `ModeItem` enables it) |
| `SetTemp` | Target temperature in the controller's `TempUnit` (only meaningful when `SetTempItem` enables it) |
| `SetBack` | Energy-saving setback temperature for periods between events |
| `DriveItem`, `ModeItem`, `SetTempItem` | Per-field enable flags. Documented values: `CHK_ON` / `CHK_OFF`. |

**Observed wire encoding quirk**: G-50BA firmware 3.33 returns *empty strings* for both the data fields and the `*Item` flags on events that aren't fully populated by the operator — yet those events still fire. The most likely interpretation is that the empty string is the controller's compact form for "default / not-set", and the legacy `0/1` byte encoding inside the applet maps to `""` on the wire when zero. **For decoding: treat `<Field>=""` as "not present" / OFF, and accept the same XML on write — controllers that want explicit values will accept `CHK_ON` / `CHK_OFF` for `*Item`s.** The `Drive` field stays explicit (`"ON"` for turn-on events) — only the unset values come back blank.

**Confirmed by live round-trip (G-50BA fw 3.33, 2026-05-12)**: writing a `WPatternRecord` with `Drive="ON" DriveItem="CHK_ON"` is accepted, persisted, and read back with the same `CHK_ON`. Writing a record with `Drive="ON" DriveItem=""` works too (that's what TG-2000A historically wrote). Both forms appear to fire equivalently — `CHK_ON` is the preferred explicit form when authoring new records.

### 6a.3 The `Schedule` and `TurnOff` per-unit attributes — not the schedule data

The `<Mnet>` element exposes two per-unit timer-related attributes that are **not** the schedule itself:

- `Schedule="ON"|"OFF"` — whether the controller's schedule subsystem is currently driving this group. `OFF` does **not** mean "no schedule configured" — the WPatternList records can still be fully populated; this just means the controller isn't applying them to the unit right now.
- `TurnOff="ON"|"OFF"` — the unit's own internal auto-off countdown timer (a feature on the indoor unit, separate from controller-level schedules). `ON` means a countdown is running; `OFF` means none.
- `ScheduleAvail="ON"|"OFF"` (EW-50E only) — whether the controller offers a schedule slot for this group at all.

To find out what schedules are actually stored, you must read `<WPatternList>` / `<YPatternList>` / `<YearlyList>` directly — `Schedule="OFF"` units may still have a fully populated weekly program waiting unused.

### 6a.5 EW-50E / AE-200 family extensions

Newer firmware keeps the same envelope but extends the model:

- **Season dimension on weekly patterns.** `<WPatternList>` queries on EW-50E require a `Season="S"` attribute in addition to `Group` and `Pattern` (`getWPatternList` on EW-50E takes three `int` arguments where the older version took one). A companion list element `<WSeasonList>` enumerates the configured seasons.
- **Richer pattern records.** EW-50E's `PatternRecord` adds `AirDirection`, `FanSpeed`, `Humid`, and **five distinct setpoint slots** `SetTemp1..SetTemp5` alongside the original `SetTemp` — likely per-mode setpoint slots so a single event can encode different targets for Cool / Heat / Auto / Dry / etc.
- **Longer Mnet bulk payload.** EW-50E units return considerably more bytes in `<Mnet Bulk="*"/>` responses than G-50A (energy / demand / refrigerant-system fields). The legacy 48-byte decode is a strict prefix; longer bulks decode safely.

A live EW-50E with timers in use returned empty `WPatternList` / `YPatternList` / `TodayList` / `YearlyList` for every group × pattern × season slot probed — suggesting either the timers seen on the LCD are stored under a yet-undocumented element on this firmware, or that controller's schedule simply isn't authored via `ScheduleControl`. **The G-50A / GB-50A side of §6a.1–6a.2 is the well-grounded part; the AE-200-family extension above is partially documented.**

**EW-50E write deltas vs G-50A (verified end-to-end against EW-50E fw 7.70, 2026-05-12)**:

- `<WPatternList>` writes require `Season="N"` in addition to `Group` and `Pattern`. Omitting it returns no error but writes nothing. `Season="1"` works for the basic single-season case.
- `WPatternRecord` writes **must omit `SetBack`** — present in the legacy schema, removed on EW-50E. Including it returns `<ERROR Point="SetBack" Code="0101" Message="Unknown Attribute"/>`.
- `WPatternRecord` writes **must include `AirDirection`** (empty string is fine, `""` is accepted). Omitting it returns `<ERROR Point="AirDirection" Code="0102" Message="Insufficiency Attribute"/>`.
- After a successful write, readback on EW-50E auto-populates `SetTemp1..SetTemp5`, `VentMode`, `Humid` as empty strings even if the writer didn't send them. Decoders should accept these extra attributes without erroring.

A minimal EW-50E-compatible write looks like:

```xml
<WPatternList Group="N" Pattern="P" Season="1">
  <WPatternRecord Index="1" Hour="4" Minute="0"
                  Drive="ON" Mode="" AirDirection="" FanSpeed="" SetTemp=""
                  DriveItem="CHK_ON" ModeItem="CHK_OFF" SetTempItem="CHK_OFF"/>
</WPatternList>
```

### 6a.4 Worked example: weekly "turn on at 08:00 heat to 22, off at 18:00"

```xml
<DatabaseManager>
  <ScheduleControl>
    <WPatternList Group="1" Pattern="1">
      <WPatternRecord Index="1" Hour="8"  Minute="0"
                      Drive="ON"  Mode="HEAT" SetTemp="22.0"
                      DriveItem="ON" ModeItem="ON" SetTempItem="ON"/>
      <WPatternRecord Index="2" Hour="18" Minute="0"
                      Drive="OFF"
                      DriveItem="ON" ModeItem="OFF" SetTempItem="OFF"/>
    </WPatternList>
  </ScheduleControl>
</DatabaseManager>
```

**Verified end-to-end on G-50BA fw 3.33** (2026-05-12): the corresponding `setRequest` is accepted and a follow-up `getRequest` returns the same records. All 7 day-of-week patterns can be batched in a single `setRequest` by emitting multiple `<WPatternList>` children with different `Pattern` values inside one `<ScheduleControl>`. **Replace semantics**: the records inside a `<WPatternList>` write replace the entire day's pattern — there is no partial-update; if you write 1 record for a day, any others previously stored for that day are deleted.

## 6b. Operation Prohibit — IC wall-remote lockout

> **Status (2026-05-19, FULLY UNDERSTOOD)**: see §6b.6 below for the actual mechanism. Prior speculation in this section (about `SystemData.Prohibit` policy, ON-only schedule shapes, mute events, "controller-internal latch") was wrong. The real mechanism is much simpler: **schedules carry per-event prohibit toggles via the `*Item` wire attributes, and the controller continuously pushes the schedule's computed active-prohibit state to ICs**. Our schedule encoder was emitting `CHK_ON` on `DriveItem` for every Drive event, which means "set prohibit on Drive" on every push — hence the locks. Fix: emit empty string for `*Item` when no prohibit interaction is intended.

When the IC's prohibit flag is set, the unit's local wall remote displays "centrally controlled" and refuses user input for the locked attributes. **Cannot be written as an XML attribute on `<Mnet>`** — the controller rejects `Prohibit`, `ProhibitDrive`, `Lock` etc. with `<ERROR Point="..." Code="0101" Message="Unknown Attribute"/>`. Must be sent as a raw M-NET frame via `<MnetRouter>` (§8c.1).

### Wire format (`OperationProhibitionSet`, command class `0D0B`)

```
0D 0B 00 <mode> <bitmap> <duration-hi> <duration-lo>
```

| Byte(s) | Meaning |
|---|---|
| `0D 0B` | command class |
| `00` | reserved / padding |
| `<mode>` | `02` = release, `03` = prohibit |
| `<bitmap>` | 8-bit prohibit selector — `bit 0`=OnOff, `1`=Mode, `2`=SetTemp, `5`=Timer, `6`=FanSpeed, `7`=AirDirection. Bits 3+4 reserved. |
| `<duration>` | 16-bit big-endian seconds. `0000` = permanent. |

**Worked examples** (verified live, 2026-05-15, G-50BA fw 3.33):

```
Release every flag, permanent:    0D0B0002000000   →   reply 0D8B00
Prohibit every flag, permanent:   0D0B0003E70000   →   reply 0D8B00
Prohibit OnOff only, 60s timeout: 0D0B000301003C   →   reply 0D8B00
```

Reply pattern `0D 8B <status>` — `8B` is `0x0B | 0x80` (response marker), `<status>=00` means OK.

### Reading current state (`OperationProhibitionMonitor`, command `2D0B`)

Send `2D0B` (no payload) via `MnetRouter` to an IC. Reply is `2D8B…`. The prohibit bitmap is at **OP[3]** — i.e. byte index 5 of the response frame (after the 2-byte command header `2D 8B` and 3 bytes of `OP[0..2]`). `0x00` = no prohibits set; non-zero = same bitmap layout as the set command.

This is the **authoritative read** for the IC's actual state, not the bulk byte. Use it for diagnostics.

### G-50A's cache vs IC reality

The G-50A maintains a per-group prohibit shadow in its `<Mnet Bulk>` payload (byte index 10 in the legacy 48-byte layout). **The shadow does not update when `OperationProhibitionSet` is sent through `MnetRouter`** because the frame bypasses the controller's cache write-path. The IC's actual lock state is what the wall remote honors, so a manual `0D0B0002000000` is effective even if the bulk poll continues to show `01`. **Treat bulk byte 10 as a lying cache** — always cross-check with `2D0B`.

### Controller-wide policy: `SystemData.Prohibit`

Two values observed in production:

- `SC_ALL` — labelled "SC/RC" in the G-50A web UI under "Range of Prohibited Controllers"
- `RC_ONLY` — labelled "RC only" in the same UI

Both writable via:

```xml
<DatabaseManager><SystemData Prohibit="RC_ONLY" /></DatabaseManager>
```

> **What this setting does NOT do (correction, 2026-05-18)**: previous wording here claimed `RC_ONLY` prevents the controller from re-pushing prohibit when a schedule fires. **Empirically untrue**. After flipping a controller from `SC_ALL` to `RC_ONLY` and clearing all per-IC locks, the locks reappeared anyway within hours. Meanwhile a third controller with the same `RC_ONLY` setting never showed locks. So the setting alone does not explain the difference — see §6b.5.

### 6b.5 Stale notes — earlier hypotheses (kept for context)

The mute-event / paired-ON-OFF heuristic discussed in earlier revisions of this section was wrong. Both were artefacts of an unrelated mechanism (§6b.6 below). The previous text is dropped — see git history.

### 6b.6 Actual mechanism (2026-05-19, confirmed)

The schedule subsystem and the IC-prohibit lockout are **the same system**:

1. **Schedules are stored on the controller** as `WPatternList` records.
2. Each `WPatternRecord` carries three "prohibit toggle" attributes — `DriveItem`, `ModeItem`, `SetTempItem` — each of which takes one of three values:
   - `"CHK_ON"`  → "**set** prohibit on this attribute when the event is the current active schedule entry"
   - `"CHK_OFF"` → "**release** prohibit on this attribute"
   - `""` *(empty)*  → "do not touch the prohibit state for this attribute"
3. The controller maintains a computed **active-prohibit state per group**, derived from "which schedule events have fired up to now today". This is independent of whether an event is *firing right now*.
4. **Every few minutes the controller pushes that computed state to the IC.** This is the periodic `OperationProhibitionSet` (`0D0B…`) frame we observe on the wire.
5. Therefore, **`g50a clear-prohibit` (which targets the IC directly) is overridden on the next push** unless the schedule's computed active-prohibit state is also "no prohibit".

Implications for the encoder in this library:

- **Default to empty string** for all `*Item` attributes when authoring schedules. This matches the well-behaved `:82 g3` reference (`"Drive":"ON","DriveItem":""`) which never locks ICs.
- Use `"CHK_ON"` / `"CHK_OFF"` **only when explicitly modeling a per-event prohibit toggle** — for example, an AE-2000-style "unlock at 17:00" event that releases the wall remote at end-of-day.
- In our TypeScript shape, this is the `driveProhibit` / `modeProhibit` / `setTempProhibit` field on `ScheduleEvent`, taking values `'set'` | `'release'` | `undefined`. The `*Enabled` boolean fields used before 2026-05-19 mapped these to the wrong semantics and were removed.

The earlier confusion arose because we read the `CHK_ON`/`CHK_OFF` names literally as "checkbox state for whether this event fires", instead of as "checkbox state for whether this event toggles prohibit". The XML attribute names look like booleans for a different question. The mtool's UI for the toggles is labelled "Prohibit Remote Controller Operation: [ON/OFF, Mode, Set Temp]" — a separate section from the time + drive value fields — confirming the toggle's purpose.

Practical remediation if locks reappear after a manual fix:

```bash
# 1. read what's actually stored (look for non-empty *Item values that you didn't intend)
g50a dump --host <controller>
# 2. re-author with corrected encoding (empty *Item by default)
g50a apply --host <controller> --in <corrected.json>
# 3. clear IC-level state once; controller's next push will keep it cleared
g50a clear-prohibit --host <controller>
```

### Legacy command variant (`OperationProhibition`, class `0D24`)

Older AE/G-50 generations used a different encoding:

```
0D 24 <onOff:2> <mode:2> <setTemp:2> <timer:2> <fanSpeed:2> <airDir:2> 00000000
```

Each 2-char hex slot: `00`=no change, `10`=release, `11`=prohibit. Total payload truncated to 20 chars before the trailing 8 zeros. **G-50BA fw 3.33 rejects this with reply `0DA4FF`** — the `0D0B` form is what's live on current hardware.

## 7. SystemData (controller-wide configuration)

`g50/apl/SystemData` — top-level controller settings. Read/written via:

```xml
<DatabaseManager>
  <SystemData/>
</DatabaseManager>
```

Selected attributes (full list in the class):

| Attribute | Purpose |
|---|---|
| `Model` | One of `G-50`, `G-50A`, `G-50B`, `G-50BA` |
| `Version` | Firmware version |
| `MacAddress` | Controller's MAC |
| `LocationID` | Site identifier |
| `IPAdrsLan`, `SubnetMaskLan`, `GwLan`, `DNSPri`, `DNSSec` | LAN config |
| `MnetAdrs`, `KaAdrs` | Controller's own M-NET address |
| `MCpAdrs` | MC-p address |
| `TempUnit` | `C` or `F` |
| `DateFormat` | `YYYYMMDD` / `MMDDYYYY` / `DDMMYYYY` |
| `DecimalPoint` | `DOT` or `COMMA` |
| `CsvSeparator` | `COMMA` or `SEMICOLON` |
| `External` | External-signal mode: `WITHOUT` / `EMERGENCY` / `ONOFF` / `ALL` |
| `Prohibit` | Lockout mode: `RC_ONLY` / `SC_ALL` |
| `FilterSign` | Filter-cleanup indicator: `ON` / `OFF` |
| `ShortName` | Short-name display: `ON` / `OFF` |
| `MailTitle`, `PopServer`, `PopUser`, `PopPass`, `PopInterval`, `SmtpServer`, `SmtpAuth` | Mail notification |
| `DemandUnit` | Demand-control hardware: `G50` / `MC_P` / `PLC_D` / `PLC_P` / `OTHERS` / `NOP` |
| `IPDemand`, `IPDemandG50`, `IPIoNotify`, `IPPowerCount`, `PortDemand`, `PortIoNotify`, `PortPowerCount` | External-control endpoints |
| `WhmNo`, `TrendInterval` | Trend / metering |

## 8. Reading additional subsystems

The applet classes one-to-one correspond to top-level XML elements. To work out the schema for a subsystem not yet documented here:

1. `jar xf g50.jar g50/apl/<Name>.class`
2. `strings g50/apl/<Name>.class | grep -v '^\(java\|com\|<\)'` — surfaces XML element/attribute names and enum values
3. `javap -p -c -constants g50/apl/<Name>.class` — shows the construction logic (calls to `XmlTxDoc.addAttribute`, `setTagText`, `addChildren`)
4. Cross-check against `g50/core/G50XmlTb` for top-level element names

`*_I`-suffixed string constants are the internal field name (used as a key into Java tables); the non-suffixed neighbour is the XML name used on the wire. The applet's table-driven design means almost every attribute name is a string constant, easy to recover.

## 8a. Refrigerant-system topology — `<Mnet><RefSystemList/></Mnet>`

The controller can report **which indoor units share an outdoor unit** — useful for spotting mixed-mode HEAT/COOL deadlocks on single-mode VRF systems before they happen.

```xml
<Packet><Command>getRequest</Command>
  <DatabaseManager>
    <Mnet><RefSystemList/></Mnet>
  </DatabaseManager>
</Packet>
```

Response: a flat list of `<RefSystemRecord>` elements, one per device, with three attributes:

| Attribute | Meaning |
|---|---|
| `Address` | This device's M-NET address |
| `OcAddress` | The address of the outdoor unit this device belongs to. For an OC itself, `Address === OcAddress`. |
| `Model` | `IC` / `OC` / `OCi` / `BC` / `BS` / etc. — see `MnetGroupValTb` MODEL_* enum |

To check whether a refrigerant loop supports **mixed-mode** operation (different indoor units running HEAT and COOL simultaneously), look for a **Branch Controller (`Model="BC"`)** and/or a **Branch Selector (`Model="BS"`)** on the same `OcAddress`:

- **BC present** → typically a Mitsubishi R2-series heat-recovery system (PURY / PWFY / WR2). Mixed-mode supported.
- **BS present** → older / specific HR architectures. Mixed-mode supported.
- **Neither** → heat-pump-style single-mode outdoor (Y-series, WY). HEAT + COOL across indoor units leaves the minority direction unsatisfied; the controller accepts the conflicting `setRequest` without complaint.

Worked example output (G-50BA fw 3.33, 30-unit office install):

```
OC  51   IC: 1, 2, 3, 4, 6, 7, 8, 9, 10, 11, 12, 14   BC: 52         → mixed-mode (HR)
OC  66   IC: 16..29, 31, 33-35, 37                    BC: 67  BS: 82 → mixed-mode (HR)
OC  95   IC: 45, 46, 47, 48                           (no BC/BS)     → single-mode
OC  97   IC: 49                                       (no BC/BS)     → single-mode
```

The `g50a-client` `getTopology()` helper builds this structure from the flat list and surfaces `supportsMixedMode` per outdoor system.

## 8b. Controller real-time clock — `<Clock>`

The controller has its own RTC that drives schedules. It's stored as local time with **no timezone field** — operators must match the install's locale themselves. The controller has no NTP — drift is normal over months.

Read:
```xml
<Packet><Command>getRequest</Command>
  <DatabaseManager>
    <Clock Year="*" Month="*" Day="*" Hour="*" Minute="*" Second="*"/>
  </DatabaseManager>
</Packet>
```

Returns:
```xml
<Clock Year="2026" Month="5" Day="13" Hour="6" Minute="20" Second="47"/>
```

Write:
```xml
<Packet><Command>setRequest</Command>
  <DatabaseManager>
    <Clock Year="2026" Month="5" Day="13" Hour="6" Minute="30" Second="0"/>
  </DatabaseManager>
</Packet>
```

`DayOfWeek` is **not accepted** on G-50BA fw 3.33 (returns `<ERROR Point="DayOfWeek" Code="0101"/>`). Other Clock fields are mandatory on write.

The controller is the **time master for the entire M-NET system** — it propagates the time to outdoor and indoor units via M-NET broadcasts. Setting `<Clock>` once on the controller is enough; individual units pick it up downstream.

**Operational use**: schedule a periodic clock sync from a NTP-clocked host. The legacy TG-2000A Windows tool did this on a timer; the same can be a one-liner cron on any modern box. The `g50a-client` CLI has a `time-sync` subcommand that writes the host's local time to the controller — wrap in cron to keep drift bounded.

## 8c. The deeper telemetry — `MnetRouter` (no port 30000 needed)

> **2026-05-13 update**: prior wisdom was that the deep telemetry lived on port 30000 behind a Mitsubishi-licensed token. **That was wrong**. Wireshark capture of the patched MainteToolNet 2017 talking to a G-50BA fw 3.33 shows the entire "Operation Status Monitor" panel using `/servlet/MIMEReceiveServlet` on port 80 — same servlet as the public XML API, no port-30000 traffic at all, no authentication. See `.local/mtool-2017-session-1.pcapng`.
>
> The mechanism is two new XML constructs the public docs don't describe: **`MnetRouter`** (synchronous raw-M-NET pass-through) and **`MnetMonitor`** (async polling with SMTP push-back).

### 8c.1 `MnetRouter` — synchronous raw-M-NET pass-through

The controller will forward arbitrary M-NET frames to any M-NET address on its bus and return the unit's reply verbatim. This is the TG-2000A-class capability the high-level XML hides.

**Request shape:**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Packet>
  <Command>setRequest</Command>
  <DatabaseManager>
    <MnetRouter>
      <MnetCommandList DA="66" CommandInterval="400">
        <MnetCommandRecord Data="397EF0" RcvData="*" />
        <MnetCommandRecord Data="397EF1" RcvData="*" />
        <MnetCommandRecord Data="3112"   RcvData="*" />
      </MnetCommandList>
    </MnetRouter>
  </DatabaseManager>
</Packet>
```

**Response shape:**

```xml
<Packet>
  <Command>setResponse</Command>
  <DatabaseManager>
    <MnetRouter>
      <MnetCommandList DA="66" CommandInterval="400">
        <MnetCommandRecord Data="397EF0" RcvData="39FEF000DE00040002840310E0050200" />
        <MnetCommandRecord Data="397EF1" RcvData="39FEF100100E0F000000000000000000" />
        <MnetCommandRecord Data="3112"   RcvData="3192FF" />
      </MnetCommandList>
    </MnetRouter>
  </DatabaseManager>
</Packet>
```

Attributes:

| Attr | Meaning |
|---|---|
| `DA` | **Destination M-NET address** of the target unit (decimal). OC, BC, IC addresses you'd see in `RefSystemList`. Example: `66`=OC@066, `67`=BC main@067, `82`=BC sub@082, `16-25`=ICs@016-025. |
| `CommandInterval` | Milliseconds to wait between successive `MnetCommandRecord` entries when batched. The M-NET bus is slow; `400` ms is what the mtool defaults to. |
| `MnetCommandRecord Data` | Raw M-NET request bytes (hex string, no spaces). |
| `MnetCommandRecord RcvData` | `"*"` in the request = "return here". In the response, contains the unit's raw reply bytes. |

The reply byte pattern: **response = request with the second byte's high bit set** (`0x80` OR'd). Example: request `397EF0` → response starts `39FEF0…` (`7E` → `FE`); request `2100` → response starts `2180…` (`00` → `80`); request `3112` → `3192…` (`12` → `92`). Then unit-specific payload bytes follow.

### 8c.2 `MnetMonitor` — async polling with SMTP push-back

For continuous trend display the mtool sets up an `MnetMonitor` job. The controller polls the requested registers itself on a timer and ships the results back **as plain-text email to an SMTP server the tool runs locally on port 25**.

```xml
<MnetMonitor RequestID="0929-58_20260513_104418" Command="SET"
             LocalAddress="g50@g50.com" SmtpServer="192.168.1.100"
             Subject="@mt 0929-58_20260513_104418"
             SendAddress1="mnttool@mnttool.com"
             CommandInterval="300" LifeSpan="10800"
             NotifyInterval="30"  SendInterval="60" />
<MnetMonitor>
  <SendCommandList RequestID="0929-58_20260513_104418">
    <SendCommandRecord DA="66" Data="397E00" />
    <SendCommandRecord DA="66" Data="397E01" />
    …
  </SendCommandList>
</MnetMonitor>
```

| Attr | Meaning |
|---|---|
| `RequestID` | Client-chosen, must be unique. Tool format: `<controllerSerial>_<YYYYMMDD>_<HHMMSS>`. |
| `Command` | `SET` (create), `REFRESH` (extend lifespan), `DEL` (cancel). |
| `LocalAddress` | "From" email address the controller uses when sending. Cosmetic. |
| `SmtpServer` | IP of an SMTP server reachable from the controller. The mtool runs its own SMTP listener on port 25 of the laptop. |
| `SendAddress1..5` | Up to 5 recipients. |
| `CommandInterval` | ms between successive M-NET commands within one polling cycle. |
| `LifeSpan` | seconds the job persists on the controller. After this the controller drops it silently. |
| `NotifyInterval` | seconds between full polling cycles. |
| `SendInterval` | seconds between batched email send-outs. |

SMTP body format (verbatim from a capture):

```text
From: <g50@g50.com>
To: <mnttool@mnttool.com>
Subject:@mt 0929-58_20260513_104418
Content-Type: text/plain; charset=ASCII

[MnetMonitor]
RequestID="0929-58_20260513_104418"
StartDate="20260513"
StartTime="104454"
[Data]
104456,,#Monitor Start
104456,66,21808583428443A652801080118012
104456,66,218085834280138014801580168017
104457,66,21800183428025
[END]
```

Lines under `[Data]` are `HHMMSS,DA,raw_response_bytes`. The controller batches multiple replies per line when convenient (the example above has multiple `2180…` segments concatenated).

**For `g50a-client` we don't need `MnetMonitor`** — `MnetRouter` gives us the same data synchronously. We poll at our own cadence and skip the SMTP-server-on-laptop dance entirely. `MnetMonitor` is documented here for completeness.

### 8c.3 M-NET command bytes (observed)

These are the raw M-NET frame types seen in the capture. The first byte is the command class, the second is the sub-command (high bit set on response). Detailed decoding TBD.

| Cmd | Direction | Likely purpose (inferred from mtool screenshot context) |
|---|---|---|
| `2100` | Req | Generic state read (returns ~10 bytes: drive/mode/fan/etc.) |
| `2103` | Req | Address / model identifier (`21830110` etc.) |
| `2104` | Req | Version / capability descriptor |
| `2108` | Req | Capability flags |
| `210A` | Req | ? (single-byte payload `218A01..04`) |
| `2118` | Req | Sub-info (8-byte payload) |
| `3112` | Req | ? (`319201` for ICs, `3192FF` for OC) |
| `3511` | Req | Status flags (`3591NNNNNN`) |
| `397E00..92` | Req | **Memory bank read** — 16 bytes per bank. This is where pressures (PS1/PS3), temperatures (TH1-TH7), valve positions (LEV/SVx), compressor frequency (F), demand state, etc. live. The mtool subscribes a different set of banks per unit type (OC vs BC vs IC). |
| `397EF0` | Req | Per-IC capability + temp-limit block (16 bytes). |
| `397EF1` | Req | Per-IC extended capability (16 bytes). |
| `197F00..10` | Req | Memory write (e.g., `197F10ACFFFFFF` sets something on the OC). |

**Banks the OC was monitored on** (per `MnetMonitor.SendCommandList`): `397E00, 397E01, 397E02, 397E04, 397E30, 397E50, 397E80, 397E90, 397E91`.
**Banks the BC main was monitored on**: `397E00, 397E01, 397E02, 397E80, 397E91, 397E92`.
**Banks the BC sub was monitored on**: `397E00, 397E01, 397E02, 397E91, 397E92`.
**Banks per IC**: `397E00, 397E80, 397E81, 397E82, 397E90`.

The screenshot ([.local/mtool-2017-screenshot.png] not committed) shows what the bytes decode to: `Tc/Te` saturation temps, `THHS/2ISA4a/SV1a/SV1b/SV1c/SV1d/SV9` valve states, `F/Foc/FAN/QiC/Vdc/Iu/Iw` compressor variables, `63HS1/63LS1/TH3-TH18/FAN-Ver/Save/Ope_Status/Attribute/Start-up_unit` — together this **is** the full Operation Status Monitor data. Decoding each bank is the v0.2 work item.

### 8c.4 The previously-suspected port 30000 path

Earlier this doc speculated about a separate authenticated port-30000 service for these queries. Reviewing `MainteToolNetLibrary.dll` more carefully and watching live traffic: **the `MainteHttpClient` class is only used when the operator picks "MN-Converter" at startup** (a dedicated IP-to-M-NET bridge appliance). When the operator picks "G-50", everything routes through `/servlet/MIMEReceiveServlet:80` via `MnetRouter` and `MnetMonitor`. Port 30000 may still serve a role for the MN-Converter path but is not needed for G-50 deep telemetry.

## 8d. What the protocol still does NOT expose

Install-specific facts that need to live in operator runbooks, not protocol queries:

- **Indoor-unit physical interlocks** — fire-alarm relays, occupancy sensors, BMS overrides. The controller may report `Schedule="ON"` and accept `Drive="ON"`, but the indoor unit's contactor stays open if an upstream interlock has tripped. Operators must reset these manually at the unit.
- **External BACnet / Modbus / KNX gateway state** — if a separate gateway is fronting the controller, its translation rules and any state it caches are invisible here.
- **Outdoor-unit model identification** — `RefSystemRecord` carries `Model="OC"` or `OCi` but not the actual model number (PURY-P300 vs PURY-P400 etc.). Confirmation that an OC supports mixed-mode comes from BC/BS presence (§8a heuristic), not a definitive query.

## 9. References to local code

- [lib/mnet_client.js](../lib/mnet_client.js) — verified-working implementation of §2–§4
- [lib/mnet_parser.js](../lib/mnet_parser.js) — partial Bulk decoder (subset of `MnetGroupBulk`)
- [mnet_config.json](../mnet_config.json) — mapping from HomeKit characteristics to per-group sub-addresses

---

## 8d. Memory banks DECODED — IC block (2026-09-03)

**This supersedes the "decoding each bank is the v0.2 work item" note in §8c** for the IC banks.
Decoded by capturing `MnetMonitor` SMTP push-back on the wire while reading the same values off
MainteToolNet's *Operation Status Monitor*, giving a labelled pair for every unit — so these are
observed, not inferred. Verified against 19 ICs on one OC.

### Encoding: signed 4-digit BCD, tenths

Temperature and superheat fields are **16-bit BCD**, value in tenths, with the **top nibble used as
a sign flag** (`8..F` = negative):

| Raw | Decodes to |
|---|---|
| `0255` | +25.5 |
| `0016` | +1.6 |
| `8178` | **−17.8** |
| `7FFF` | **sentinel — sensor not present** (renders blank in the GUI) |

```python
def bcd_temp(f):                      # f = 4 hex chars
    if f == '7FFF': return None
    neg = f[0] in '89ABCDEF'
    return (-1 if neg else 1) * int(('0' + f[1:]) if neg else f) / 10.0
```

### Bank `00` — IC pipe temperatures

Response `39FE00` + 13 payload bytes: one lead byte, then six 16-bit fields.

| Offset (payload) | Field | Meaning |
|---|---|---|
| 0 | lead | `00` |
| 1–2 | **TH1** | intake / return-air temp |
| 3–4 | **TH2** | liquid-pipe temp |
| 5–6 | **TH3** | gas-pipe temp |
| 7–8 | **TH4** | `7FFF` when the unit has no TH4 |
| 9–10 | *unidentified* | equals TH1 on most units, but **not** on units with negative superheat — do not rely on it |
| 11–12 | — | `0000` |

TH1/TH2/TH3 matched the GUI **exactly on every unit tested**.

#### Bank `00` on GUF fresh-air units — `InletTemp` is field 4, not TH1

Observed 2026-12-24 on four `GUF-100RD`/`GUF-100RDH` units (two controllers, both families), bank
`00` read and the XML `InletTemp` read within the same minute. The payload has the same length and
lead byte, but **the XML `InletTemp` equals the fourth field (the `F/P` unit's TH4 slot), not the
first**:

```
GUF, heating:  39FE00 00 0049 0342 0385 0182 0179 0000   XML InletTemp="18.1"
GUF, heating:  39FE00 00 0078 0331 0344 0248 0206 0000   XML InletTemp="24.7"
GUF, idle:     39FE00 00 0129 0225 0198 0226 0202 0000   XML InletTemp="22.6"
```

| Field | `F/P` unit | GUF (observed) |
|---|---|---|
| 1 | TH1 intake = `InletTemp` | **coldest field on every unit** (4.9–12.9 °C in winter); plausibly fresh air before the Lossnay core — unconfirmed |
| 2 | TH2 liquid pipe | liquid pipe (28–39 °C heating) |
| 3 | TH3 gas pipe | gas pipe (34–53 °C heating) |
| 4 | TH4, `7FFF` if absent | **= XML `InletTemp`** on all four units |
| 5 | unidentified | 2–4 K below field 4; unidentified |

What field 4 measures is **upstream of the DX coil**: one unit read 18 °C with its LEV at 572
pulses and the gas pipe at 41–43 °C, which leaves air far warmer at full fan. Whether it is fresh
air after the Lossnay core or return air before it is **not settled** — one unit's value fits the
first, another's (24.8 °C while heating at ~5 °C outside) only the second. Either way a GUF's
`InletTemp` is **neither supply air nor reliably a room temperature**, and a GUF in `HEAT` whose
`InletTemp` sits below setpoint never thermo-offs. Thermistor positions from the GUF service manual
would settle field 1, 4 and 5; until then do not label them.

Any client that decodes bank `00` must branch on unit type (check `2104` / the GUF model first, as
for the dip-switch payload in §8l) rather than read TH1 from field 1.

### Bank `81` — capacity save + superheat

Response `39FE81` + 13 payload bytes:

| Offset | Field | Meaning |
|---|---|---|
| 0 | lead | `00` |
| 1 | Save | `0x64` = 100 % (plain hex, **not** BCD) |
| 2 | Save2 | `0x64` = 100 % |
| 3–4 | **SH/SC** | superheat, signed BCD (see above) |
| 5–12 | *unidentified* | |

Decode matched the GUI on **13 of 15** units. The two misses are explained, not unexplained: one
unit's superheat genuinely varies minute-to-minute (the capture and the screenshot were a minute
apart), and the other was the single unit in **Heating** mode, where this field is presumably SC
rather than SH. Treat heat-mode units as undecoded.

### Bank `90` — LEV opening

Response `39FE90` + 6 payload bytes. **This is where `Li` (LEV pulses) lives.**

| Offset | Field | Meaning |
|---|---|---|
| 0 | lead | `00` |
| 1 | flags | varies `04`–`07`; not yet identified |
| 2–3 | **LEV opening** | **pulses, 4-digit BCD — a plain integer, NOT tenths** |
| 4–5 | state trailer | `9001` = cooling active, `9000` = cooling idle, `8000` = off / heating-idle |

Decoded **15/15 exact** against the GUI across one OC's indoor units, and confirmed live: a unit
switched off went from `000601769001` (LEV 176, cooling) to `000600418000` (LEV 41, off) —
i.e. the trailer tracks drive state and 41 is the shut-valve floor.

Note the units differ from the temperature banks: bank `00`/`81` are BCD **tenths**, bank `90`'s LEV
is BCD **whole pulses**. Don't apply a `/10` here.

### Bank `80` — setpoint in the tail

Response `39FE80` + 13 payload bytes. The last two bytes are the **setpoint (`TO`)**, signed BCD
tenths, same encoding as the temperature banks — `0190` = 19.0 °C, `0210` = 21.0 °C.
Decoded **15/15 exact**. The preceding bytes (`002E0101FE0100080A0000…`) are near-identical across
units and not yet identified.

### On-demand fetch

All of the above are reachable synchronously via `MnetRouter`, so no `MnetMonitor`/SMTP job is
needed to read one unit:

```sh
g50a mnet-bank --host <h> [--port P] --da <IC address> --bank 0x90   # LEV
g50a mnet-bank --host <h> [--port P] --da <IC address> --bank 0x00   # TH1/TH2/TH3
g50a mnet-bank --host <h> [--port P] --da <IC address> --bank 0x81   # superheat
```

This matters because the SMTP trend path only works from the controller's own subnet (see above),
whereas these reads work from anywhere that can reach the servlet.

### The `Schedule` attribute is READ-ONLY

`<Mnet Group='N' Schedule='OFF'/>` in a `setRequest` is **rejected** — the controller echoes the
element and returns `<ERROR Point="Schedule" Code="0101" Message="Unknown Attribute"/>`, and the
flag keeps its previous value. §6a.3 documents `Schedule` as a per-unit attribute; it is readable
but not writable this way.

To disarm a group's timer, **write an empty weekly schedule** (`g50a clear-schedule --group N`).
The arming flag then auto-disarms to `OFF` on its own, as §6a.3 notes — confirmed again on a
G-50BA 3.33: two groups went `Schedule="ON"` → `"OFF"` with `today` reporting no events, and the
`Drive=OFF` state then survived. Take a `dump` backup first; `apply` restores it.

### Derived relationships worth knowing

- **`SH = TH3 − TH2`** — exact on every Cool-ON row, every sample. Useful as a self-check that the
  BCD decode is right.
- **`Li` is the LEV opening in pulses.** It reads exactly **`41`** whenever `IC S = Cool OFF` (valve
  shut) and 150–318 when cooling, scaling with the unit's `QJ` capacity code.
- A **healthy cooling unit** shows TH2 ≈ 2–5 °C (near `Te`). A **satisfied** one lets TH2 drift up
  toward TH1 with `Li = 41`.
- A unit whose TH2 sits ~15 K above its siblings while TH3 stays cold yields an impossible negative
  superheat, and indicates a **refrigerant-side fault local to that unit** (suspect the TH2
  thermistor first). Low airflow gives the opposite signature: cold TH2 and low superheat.

### Other observations from the same capture

- **`MnetMonitor` SMTP push-back is confirmed on the wire** — the controller opens TCP to
  `SmtpServer:25` from ephemeral ports and delivers `[MnetMonitor] … [Data] … [END]` bodies in
  cleartext, one connection per send interval. §8c.2's description is accurate.
- **Controllers ship with no default gateway** in at least one real deployment (`GwLan=""` in
  `SystemData`), which means `MnetMonitor` can only ever deliver to an SMTP listener on the
  controller's **own subnet**. Snapshot reads over `MnetRouter` are unaffected, since those are
  replies. Plan trend capture accordingly.
- **`SystemData` needs explicit attribute wildcards.** A bare `<SystemData/>` `getRequest` returns
  an empty `<SystemData/>` echo, not the configuration. Ask for `Model='*' GwLan='*'` etc.
- **`FilterSign` is a runtime-hours service counter, not a blockage measurement.** On a site where
  it had never been reset it read `ON` for *all* 36 units on a controller. It carries no per-unit
  diagnostic signal — don't treat it as evidence a particular filter is dirty.
- **Attribute support varies per controller and is not predictable from model/firmware.** A G-50BA
  3.33 accepted `FilterSign`/`ErrorSign`; another G-50BA on the *same* firmware rejected them with
  `Unknown Attribute`, and — importantly — **the error fails the entire request**, not just the
  offending attribute. Probe per controller and fall back to the minimal attribute set.

> ⚠️ **`Li` (LEV, bank `90`) is BCD, not hex.** Reading the 2-byte field with `int(x, 16)` silently
> returns the wrong pulse count — raw `0041` is **41** pulses (the shut-valve floor), not `0x41` = 65.
> This bit a live sampler on 2026-10-05; mtool's `Li` column is the BCD value. The same holds for the
> OC banks below. Temperatures use the signed-BCD-tenths helper in §8d; whole-integer fields (LEV,
> `Save`, fan step) are BCD read straight, no `/10`.

---

## 8d-OC. Memory banks DECODED — OC block (PURY-(W)P400, 2026-10-05)

The outdoor unit answers the **same `397Exx`** banks as the ICs, but the field layout differs per
device class — don't reuse the IC map on an OC. Decoded by pairing a live bus read against a
MainteToolNet *Operation Status Monitor* screenshot of **`OC PURY-(W)P400 Adres:063`, fw 3.10**
(capacity `0400`=P400 and fw `0310`=3.10 both confirmed via `397EF0`, see §8k). Values use the same
**signed-BCD-tenths** encoding as the IC banks (§8d).

⚠️ **Single labelled frame, and the OC was *stopped* (`F=0`, compressor off, circuit equalized).**
Temperatures and pressures are validated; compressor / valve / current / Vdc fields were idle and
are **not** range-validated. Running-state confirmation is still pending.

### Bank `00` — OC pressures + heat-exchanger temps

Response `39FE00` + lead `00`, then six 16-bit BCD-tenths fields:

| Offset (payload) | Field | Panel value | Note |
|---|---|---|---|
| 1–2 | **63HS1 / 63LS** | 12.0 | the two pressure sensors; equalized at 12.0 when stopped, so which-is-which is unresolved from this frame |
| 3–4 | **TH4** | 20.1 | live — drifted 19.6 → 20.1 across two samples, which is what positionally fixes this slot |
| 5–6 | **TH7** | 18.4 | |
| 7–8 | **63LS / 63HS1** | 12.0 | the other pressure (pairs with offset 1–2) |
| 9–10 | **TH5** | 15.4 | |
| 11–12 | *unidentified* | 20.7 | no matching panel label |

### Bank `01` — TH3 / TH6

Response `39FE01` + lead `00`, then two BCD-tenths fields: **TH3** (`0166` = 16.6) and **TH6**
(`0130` = 13.0). Matched the panel exactly; TH3 tracked live (16.5 → 16.6).

**What TH6 is on PURY-(W)P400 fw 3.10/5.02 (settled 2026-11-25):** MainteToolNet's own tooltip on
the Refrigerant Circuit Diagram reads *"TH6 — Thermistor — Indicates the inlet pipe temperature of
the heat exchanger"* (the outdoor coil), and the diagram puts it on that coil pipe. It is **not**
outdoor air; `TH7` is the outdoor air. Behaviour matches: ~76 °C in cooling, a few K above `Te` in
heating (−6.5 on the panel, −9.1 on the bus minutes later, `Te` ≈ −15). A **flat value near outdoor
air** (e.g. −0.1 for 7 min at `TH7` 0.7) means no flow through that coil section (capacity control
has it closed). It is not a stuck sensor. Signed BCD: top nibble ≥ 8 = negative (`8091` = −9.1).

### Bank `02` — THHS + saturation temps

Response `39FE02` + lead `00`: **THHS** (`0186` ≈ 18.6, panel 18.4), **Tc** (`0157` = 15.7),
**Te** (`0157` = 15.7), then a non-temperature status word (`5720`), `0000`, and an unidentified
`0259`. Tc/Te are exact; THHS is tentative (off 0.2 K, consistent with the 1-minute sampling gap).

### Bank `04` — absent high-range sensors

Response `39FE04` + `FFFF 0000`. The `FFFF` is the §8d sensor-absent sentinel — `TH15`–`TH18` read
blank on the panel, as expected on this hardware.

### Bank `80` — capacity save (NOT the IC setpoint)

Response `39FE80` + lead `00`, then two plain-hex bytes = **`Save` / `Save2`** (`64` = 100 %),
matching the panel's `Save%=100`. Note this is a **different meaning from the IC bank `80`**, whose
*tail* holds the setpoint (§8d) — same bank number, different field per device class.

### Captured but not yet decoded

`397E30`, `397E50`, `397E90`, `397E91` are logged raw but unmapped. A **running-OC** labelled frame
is needed to place `Vdc` (panel 573.0), `F`/`Foc`, the `SV1a…SV9` valve bitmap, and the
`DEMAND`/`NIGHT`/`SNOW` flags — none of which move while the unit is stopped.

---

## 8e. BC branch valves `a` / `b` / `c` — meaning

The three rows in mtool's BC panel are the **branch solenoid valves**, one set per branch:

| Row | Valve | Open when |
|---|---|---|
| **a** | **SVA** — liquid-side feed | that branch's indoor unit is being fed liquid refrigerant to **cool** |
| **b** | **SVB** — hot-gas feed | the branch is **heating** |
| **c** | **SVC** — suction / return to the low-pressure line | the branch is connected to suction (stays open for cooling-capable branches even when the IC is thermo-off) |

Established on a `C.Only` loop of 19 ICs:

- **`b` was `0` on every branch in every sample** — nothing was heating, exactly as SVB predicts.
- **`a` tracked each IC's cooling demand exactly — 15/15** against the IC table's `IC S`: `a=1` iff
  `Cool ON`, `a=0` when `Cool OFF` / `Stand by`.
- **`c` was `1` on every cooling-capable branch** regardless of demand, and `0` on exactly two: the
  single branch whose IC was in **Heating**, and an **unused** branch.

So `a=1, b=0, c=1` reads as "branch lined up for cooling and actively feeding"; `a=0, b=0, c=1` as
"lined up for cooling, thermo-off"; `c=0` as "not on suction" (heating, or nothing connected).

⚠️ **The bitmap is NOT in the `397Exx` memory banks.** Every bank the mtool subscribed to for the
BC was searched for the 16-bit `a`/`c` patterns and they are absent — the BC banks decode to
temperatures, pressures and LEV positions instead (below). mtool must read the valve states with a
different command class. The likely carriers, seen in the same capture against DA 66/67/82, are the
`2180…`, `19FF…` and `3192…` responses; those are the next thing to target.

## 8f. Decoded field map — verified against 7–8 GUI samples

All temperatures/pressures are **signed BCD tenths** (§8d). Offsets are **payload byte indexes**,
i.e. after the `39FE<bank>` header.

### OC (PURY-(W)P400, tested on fw 3.10/5.02)

| Field | Bank | Byte | Width | Encoding |
|---|---|---|---|---|
| `63HS1` high pressure | `00` | 1 | 2 | BCD/10 |
| `TH4` | `00` | 3 | 2 | BCD/10 |
| `TH7` | `00` | 5 | 2 | BCD/10 |
| `63LS` low pressure | `00` | 8 | 1 | BCD/10 |
| `TH5` | `00` | 9 | 2 | BCD/10 |
| `TH3` | `01` | 1 | 2 | BCD/10 |
| `TH6` | `01` | 3 | 2 | BCD/10 |
| `THHS` | `02` | 1 | 2 | BCD/10 |
| `Tc` condensing | `02` | 3 | 2 | BCD/10 |
| `Te` evaporating | `02` | 5 | 2 | BCD/10 |
| `Vdc` | `02` | 7 | 2 | BCD/10 |
| `Iu` | `50` | 1 | 2 | BCD/10 |
| `Iw` | `50` | 3 | 2 | BCD/10 |
| `QjC` | `80` | 6 | 1 | plain u8 |
| `F` (compressor Hz) | `90` | 2 | 1 | plain u8 |
| `FAN` | `90` | 7 | 1 | plain u8 |

Each matched **7/7 samples** with varying values, so these are not chance fits.

✅ **Re-verified on a second outdoor unit, 2026-09-07** — OC 51, a **P350** on the same firmware
(3.10/5.02), against a Refrigerant Circuit Diagram panel timestamped 102 s from the raw read.
Exact matches on `63HS1` 22.3, `TH7` 25.8, `TH3` 36.9, `THHS` 58.5, `Tc` 37.8, `Iu` 12.9, `Iw` 12.6;
within normal drift on `TH4`, `TH6`, `63LS`, `TH5`, `Vdc`, `Te`. So the map is not P400-specific.

✅ **Unit of `F` is Hz, from Mitsubishi's own tables (2026-11-29).** The MainteToolNet conversion
tables define it: `Tables/OC_CONV3.dll` names `F` "All temporary frequencies" and `Foc` "Temporary
frequency", both `<Unit_EA>Hz</Unit_EA>`, with the note that the value "is determined based on the
tentative frequency, and does not represent the actual compressor frequency"; `Tables/PUMY_CONV3.dll`
labels it `F/Hz`, "Compressor frequency", unit Hz. So `F` is not a 0–100 % load figure and can exceed
100; a percentage would need the model's maximum frequency from its installation manual.

**Third unit type, 2026-11-29 — OC 83, a PUHY-(E)P300** (2-pipe heat pump, fw 7.72/5.02), heating,
against an *Operation Status Monitor* panel (60 s refresh) 3–11 s after the raw read:
`90` = `00 00 12 00 50 14 12 64 14 03 00 00`. Byte 7 = **100 = panel `FAN` 100**, so `FAN` holds on
PUHY too. Byte 2 read 18 against panel `F`/`Foc` 21 while `F` was falling (22 a few minutes earlier),
consistent with the panel's 60 s lag, not a contradiction. **Byte 4 read `0x50` = 80** — no field on
that panel shows 80 (`Save` 100, `QjC` 0, `QjH` 10, `LEV1` 0, `LEV2` 2000), so it stays unidentified;
on the three PURYs read the same afternoon it was 100.

⚠️ **`F` vs `Foc` — narrowed, and probably not resolvable on this installation.**

Updated 2026-09-07 with labelled frames from a *second* outdoor unit (OC 51, a P350) during a live
ramp:

| Time | `F` (byte 2) | byte 4 | byte 5 | byte 6 | Panel |
|---|---|---|---|---|---|
| 21:55:14 | 40 | 32 | 40 | 40 | (21:53:32 panel: `F 33`, `Foc 33`) |
| 21:56:50 | 36 | 31 | 36 | 36 | (21:56:32 panel: `F 40`, `Foc 40`) |
| 21:57:23 | 33 | 31 | 33 | 33 | |

- **Byte 4 is NOT `Foc`** — it read 32 while both `F` and `Foc` were 40, and then held at 31 while
  the other three swung 40 → 36 → 33. It is a separate, slowly-varying field. (An earlier note here
  floated byte 4 as the `Foc` candidate; that is retracted.)
- **Bytes 2, 5 and 6 all track `F` exactly**, including through the ramp, so `Foc` is byte 5 or 6 and
  the two are still not separated.

### ✅ CLOSED — the manual gives the formula: `F = Foc + Fos`

From the MainteToolNet manual's *Operation Status Monitor Terminology*:

| Mark | Official name | Meaning |
|---|---|---|
| **`F`** | Temporary compressor frequency for calculation | variable for control — **total frequency: `Foc` + `Fos`** |
| **`Foc`** | " | total frequency of the **OC** unit |
| **`Fos`** | " | total frequency of the **OS** unit |
| `F1` | Temporary compressor frequency of No.1 Comp | variable for control |
| `F2` | Temporary compressor frequency of No.2 Comp | variable for control |
| `Primality` | — | whether the unit is **primary or secondary** |
| `Power` | Power source frequency | mains frequency (Hz) |
| `Save` | — | **signal of capacity saving from a system controller**; a figure is %, **no signal shows as 100 %** |

So a refrigerant system may be built from **several outdoor units** — a P400 can be delivered as
2 × P200 — and with no `OS` present `Fos = 0`, making **`F` ≡ `Foc` identically**. That is arithmetic,
not coincidence, and no capture on a single-OC loop can ever separate them.

> ⚠️ **Contradicted 2026-11-25:** a single-OC PURY-(W)P400 (no OS) in **defrost** showed **`F 50`,
> `Foc 30`** on the MainteToolNet panel (`Ctrl Mode Defrost`, `21S4a 0`, FAN 0). So `F ≠ Foc` does occur
> without an OS, at least in defrost: `F` is a control variable and can carry a target the compressor
> isn't running at. A defrost is the state to capture if `F` and `Foc` (bank `90` bytes 2/5/6) are
> ever to be separated. Outside defrost they stayed equal on every panel that day.

⚠️ **`F` is a *control variable*, not a measurement.** The official name is "temporary compressor
frequency **for calculation**", and the same wording covers `Foc`, `Fos`, `F1` and `F2`. Do not treat
it as observed shaft speed — in particular, power estimated from `Vdc`/`Iu`/`Iw`/`F` inherits that
caveat on top of the unmeasured inverter output voltage (§8f).

⚠️ **`Save = 100 %` means "no capacity-saving signal received"**, not "limited to 100 %". Reading it
as "no demand limiting in effect" is right in substance, but it is the *absence* of a signal, so do
not infer that a system controller is actively permitting full output.

**`F1`/`F2` also explain why bank `90` carries several frequency-like bytes** — a unit may have two
compressors. Bytes 2 and 6 were identical across a 12-sample ramp and byte 5 matched 11/12, which
fits `F`, `Foc` and `F1` all coinciding on a single-OC, single-compressor loop; byte 4 behaves
differently again and stays unidentified.

That fully accounts for the observations: equal in every sample ever taken, across two different
outdoor units, two firmware revisions, steady state *and* a live ramp that moved bytes 2, 5 and 6 in
lockstep. The same panel's **`Start-up unit OC`** field is the other tell — it only means anything
when a system has more than one outdoor unit.

**Consequences for a client:**

- On a single-OC loop, report one frequency and do not pretend to distinguish them.
- Do **not** hard-code `Foc = F`. On a multi-OC system they will differ — so if this ever runs
  against one, that is the moment the distinction becomes both visible and necessary.
- **Test for it properly, don't guess:** the protocol has a dedicated model code **`OS`** for an
  auxiliary (slave) outdoor unit (§4.3). A refrigerant system containing an `OS` is multi-OC and
  `F ≠ Foc` is possible there; one with a lone `OC` cannot distinguish them. That is a device-list
  check, not a measurement — so a client can decide whether to report one frequency or two without
  ever comparing values.

A 12-sample ramp on OC 51 (22 s spacing, `F` swinging 36 → 23 → 31 as units cycled) pins down which
bytes are which:

| | behaviour over the ramp |
|---|---|
| **bytes 2 and 6** | **identical in 12/12 samples** — consistent with `F` and `Foc` being one number on a single-OC loop |
| byte 5 | equal to them in 11/12; once read 26 against 28 during an acceleration — either a lagging variant or a torn read, **not claimable either way** |
| byte 4 | plainly **a different field**: decayed 31 → 29 → 26 → 24 monotonically and then held at 24 while `F` bounced 23 → 31. Looks like a held minimum or a long-window average; unidentified |
| byte 7 | `FAN`, moved 34 → 22 with the load |
- Stop trying to force it locally. MainteToolNet §3.19 (*fixed value setting of compressor
  frequency*) could drive a commanded value away from the natural one, but on a single-OC loop that
  changes both numbers together, so it would not answer the question either.

### BC (main 067 / sub 082)

| Field | Bank | Byte | Width | Encoding |
|---|---|---|---|---|
| `PS1` | `00` | 1 | 2 | BCD/10 |
| `PS3` | `00` | 5 | 2 | BCD/10 |
| `T1` | `00` | 7 | 2 | BCD/10 |
| `T2` | `00` | 9 | 2 | BCD/10 |
| `T5` | `01` | 3 | 2 | BCD/10 |
| `T6` | `01` | 5 | 2 | BCD/10 |
| `PT1` | `01` | 7 | 2 | BCD/10 |
| `PT3` | `01` | 11 | 2 | BCD/10 |
| `dPHM` | `02` | 1 | 2 | BCD/10 |
| `SC1` | `02` | 3 | 2 | BCD/10 |
| `SC6` | `02` | 5 | 2 | BCD/10 |
| `SH2` | `02` | 7 | 2 | BCD/10 |
| `L1`, `L2`, `L3` | `92` | 1, 3, 5 | 2 each | BCD (whole) |

A recurring `B276` / `3276` in the BC banks appears to be a **not-present sentinel**, distinct from
the ICs' `7FFF`.

**BC derived values are plain differences of panel fields** (checked exactly on two BCs, ver 7.04,
2026-11-25):
`SC1 = PT1 − TH11`, `SC6 = PT3 − TH16`, `SH2 = TH12 − TH15`. `PT1`/`PT3` behave as the saturation
temperatures of `PS1`/`PS3`. MainteToolNet tooltips: `SH2` *"bypass outlet superheat"*, `SC6` *"LEV3 inlet subcool"*. Note that
TH11 sits **downstream of the first HIC**, so `SC1` includes the subcooling the HIC adds on purpose.
Don't treat a high `SC1` as proof of a healthy charge.

### ⚠️ The manual's terminology tables are PER-MODEL-FAMILY — do not port them onto this map

The MainteToolNet manual (WT03939X75 §8) carries a separate *Operation Status Monitor Terminology*
table for **each** outdoor-unit family, and the same mark means different things across them. A
future session must not "correct" the empirical map above from the wrong table.

Demonstrated: the `PURY-P400/500YMF-C` table defines **`TH6` as the ambient air temperature**, yet on
our OC 66 `TH6` reads **76.2 °C** and on OC 51 **37.9 °C** — clearly a hot pipe — while `TH7` reads
34.0 / 26.0, which *is* the ambient. That table also lists `TH11`/`TH12` for twin compressors and
R32 composition sensing, neither of which our panels show, so it describes a **newer generation**
than the units here (`Ver.3.10/5.02`). Likewise `SV5b`/`SV5c`, which our panel *does* show, are
defined only in the **`PUHY`** (2-pipe heat pump) tables, not the `PURY` ones.

**The offsets in §8f are labelled against our own hardware and take precedence.** Use the manual for
*concepts*, not for mark-to-field identification.

Marks whose meanings are consistent across every family's table, and therefore safe to rely on:

| Mark | Meaning |
|---|---|
| `21S4a`/`b` | 4-way valve — switches the cooling/heating cycle, **`0` = cooling, `1` = heating** |
| `SV1` | solenoid valve, discharge↔suction bypass — **returns oil from the oil separator** |
| `SV4a` | capacity control and high-pressure limiting (frequency-control backup), discharge↔suction bypass |
| `SV6a` | hot gas bypass |
| `SV3`…`SV8`, `SV5b`/`SV5c` | capacity control of the outdoor heat exchanger (`SV5b`/`c` liquid side) |
| `SLEV` | oil-return LEV opening — meters liquid and oil back from the accumulator |
| `AL` | accumulator liquid level — `0` a little, `1` medium, `2` much (**overcharge**) |
| `AK` | heat-exchanger capacity control variable |
| `DEMAND` | input **stop** signal for the compressor (`1` effective) |
| `NIGHT` | reduces outdoor fan frequency (`1` effective) |
| `SNOW` | runs the outdoor fan while the compressor is stopped (`1` effective) |
| `52F` | contactor for the No.2 fan |
| `Repeater` | `0` prohibits / `1` permits communication with the centralised control system |
| `THHS` | inverter radiator-plate temperature; governs the inverter cooling fan |
| `63HS` / `63LS` | high / low pressure sensor (`63LS` also feeds refrigerant-composition sensing) |
| `P1 (BC/main BC)` | the BC's high pressure, i.e. `63HS1`, measured at the liquid side |

**`21S4a = 0` in cooling is now confirmed from the vendor side**, which independently corroborates
§8i's finding that mixed mode does *not* reverse the 4-way valve.

### Still undecoded, and what it needs

Everything below was **constant for the whole capture**, so there is no signal to correlate against
— these are not hard, just un-observed:

- OC booleans/enums: `Ctrl Mode`, `Ope Mode`, `21S4a`, `SV1a`, `SV2`, `SV4a–d`, `SV5b`, `SV5c`,
  `SV9`, `DEMAND`, `DEMAND2`, `NIGHT`, `NIGHT2`, `SNOW`, `CH21`, `ALh`, `Ope Status`, `Attribute`,
  `Start-up unit`, `FAN-Ver`, `Rotation Timer`, `QjH`, `TH15`–`TH18` (blank on this model).
- BC: `BC Sig`, `OC Sig`, `SVM`, `SVM2`.
- IC: `QJ` (capacity code), `B_No`, and the `Mode` / `State` / `IC S` enums — though bank `90`'s
  trailer (`9001` / `9000` / `8000`) clearly tracks drive state and is the obvious candidate.

> **2026-09-04:** the OC booleans above were never going to appear in a `397E` bank — on the PUMY
> family they live in `197F10<addr>`, and the whole panel is decoded in §8k. The equivalent
> subscription for a PURY OC (DA 66) is `2100 397E00 397E01 397E02 397E04 397E30 397E50 397E80
> 397E90 397E91`, with no `197F`, so a PURY's flags are still open — but check the subscription list
> before searching banks again.

**To finish the client, capture with the same bank subscription while the plant does something
different:** heating operation (makes the `b` row and `BC Sig` non-trivial), a defrost cycle, an
active DEMAND or NIGHT signal, an alarm, and a compressor ramp where `F ≠ Foc`. Plus target the
non-`397E` opcodes for the valve bitmap.

---

## 8g. IC identity opcodes — branch number IS readable (2026-09-03)

**This corrects §8c / the `project-4th-floor-relocation` note that "no XML query exists" for the BC
branch-port per indoor unit and that only MainteToolNet's raw pass-through reads it.** It is read
with a single raw M-NET frame through `MnetRouter`, so any client can do it.

Found by parsing the **HTTP** side of a MainteToolNet session (`/servlet/MIMEReceiveServlet`, the
synchronous `MnetRouter` calls) rather than the `MnetMonitor` SMTP trend — mtool issues these during
its *Connect Infor* scan. Worth remembering: the trend stream and the interactive queries are two
different channels, and the interesting one-shot identity data is only in the latter.

| Request | Response | Meaning | Verified |
|---|---|---|---|
| `210A` | `218A <bb>` | **BC branch port**, 1 byte. `0x01`–`0x0E` = branch 1–14, `0x00` = the 16th branch (shown as `0` in mtool) | **19/19 ICs** |
| `2108` | `2188 02 <cc>` | **Capacity code** (mtool's `QJ`) | **19/19 ICs** |
| `2103` | `2183 01 <aa>` | The unit's own M-NET address | 19/19 |
| `2100` | `2180 03 80<ic> 83<oc> 84<bc> 1100` | Unit relations: own address (type `0x80`=IC), its OC (`0x83`), its BC (`0x84`) | 19/19 |
| `2104` | `2184 …` | Model / capability block | not decoded |
| `2118`, `3112`, `3511` | — | near-constant across units; not decoded | — |

Example — read one unit's branch and capacity:

```sh
g50a mnet-raw --host <h> [--port P] --da 24 210A 2108
#   210A -> 218A09      branch 9
#   2108 -> 21880204    capacity code 4
```

### Splitting main BC from sub BS

`210A` gives the branch *number*, not which BC controller — on a main-BC-plus-sub-BS system the
numbering restarts, so several ICs legitimately report the same value. `2100` is no help either: it
reports the **main** BC address even for units hanging off the sub BS.

**The rule: the lower IC addresses belong to the main BC, the higher ones to the sub BS.** The two
sets do not interleave, so there is a single address boundary between them.

What the rule does *not* fix is the boundary's position — you don't know a priori how many ICs sit
on the main BC. Find it by grouping on the first branch-number collision, since a repeated branch
number can only mean a second controller:

```python
groups, seen = [[]], set()
for ic, br in sorted(branch_by_ic.items()):   # ascending IC address
    if br in seen:                            # a repeat can only mean a new controller
        groups.append([]); seen = set()
    groups[-1].append((ic, br)); seen.add(br)
# groups[0] -> main BC, groups[1] -> sub BS, in address order
```

Two cheap cross-checks on the result:

1. group sizes fit their controllers (main BC 16 branches, sub BS 8),
2. the sub group's branch numbers equal the occupied branches in the **BC(sub) valve bitmap**.

Verified on a 19-IC system: ICs 16–31 → main BC 067 (branches 1–14 and 0), ICs 33–37 → sub BS 082
(branches 2, 3, 4, 8) — consistent with the rule, and the sub group matches the bitmap exactly.

A loop with **no repeated branch number has a single BC**, which is the same check in the negative.
Confirmed on a 12-IC loop: 12 distinct branches, and `RefSystemList` reports `BC 52, BS —`.

### Branch numbering within a controller is unordered

A separate point, not a qualification of the BC/BS rule above: **branch position within one
controller bears no relation to IC address** and must be read per unit with `210A`. Two loops on the
same G-50 order it differently:

| Loop | Ordering |
|---|---|
| OC 66 | **ascending** — IC 16→br 1, 17→2, … 29→14 |
| OC 51 | **descending, then not** — IC 1→br 9, 2→8, 3→7, 4→6, 6→4, 7→3, 8→2, 9→1, then 10→11, 11→10, 12→12, 14→13 |

So a client that guesses branch from address order will be right on one loop and wrong on the next.
Branch numbers also need not be contiguous — OC 51 leaves branch 5 unused.

### Reading an OC's connected ICs

Two ways, and the first is better:

1. **`<Mnet><RefSystemList/></Mnet>`** (what `g50a topology` uses) — one query, returns every OC
   with its full IC list plus BC/BS addresses.
2. **`2100` against the OC** — returns `2180 85 83<oc> 84<bc> [A6<bs>] 80<ic> 80<ic> …`, but the
   frame is a fixed length so the IC list is **paged**: an OC with a BS fits 3 ICs per response,
   one without a BS fits 4. mtool issues it repeatedly to walk the list. Use `RefSystemList` unless
   you specifically need the raw path.

`2108` also works on an **OC**, returning its own capacity code — `0x50` = 80 → P400, `0x46` = 70
→ P350. Summing the ICs' codes against it gives the connection ratio.


Type prefixes seen in `2100` and in the OC/BC `2180` enumerations: **`0x80` = IC, `0x83` = OC,
`0x84` = BC, `0xA6` = BS.** The OC's enumeration lists its ICs in ascending address order, *not*
branch order, so it is not a shortcut to the branch map.

---

## 8h. Corrections and family differences (2026-09-03)

### `MnetRouter` is a `setRequest`

Easy to get wrong: the raw-frame pass-through is issued as
`<Command>setRequest</Command>`, **not** `getRequest`, even though it is a read. A `getRequest`
carrying `MnetRouter` is rejected with
`<ERROR Point="MnetCommandList" Code="0101" Message="Unknown Attribute"/>` — a misleading message
that points at the wrong element.

### Branch `0x00` is context-dependent

`210A` returning `0x00` means **the 16th branch** on a system that has a BC — but **"not
applicable"** on a system that has none. Verified on a PUHY-300 (2-pipe heat pump, no BC): both its
ICs return `218A00`.

Consequence for the grouping algorithm in §8g: **check `RefSystemList` for a BC/BS first and skip
grouping entirely when the loop has neither.** Otherwise two ICs both reporting `0` look like a
branch-number collision and you infer a phantom second controller.

### Capacity code: `QJ = round(P / 5)`

Exact, not a lookup: P20→4, P25→5, P32→6, P40→8, P50→10, P63→13, and it continues P80→16,
P100→20, P125→25. The rounding is what makes P32→6 (not 6.4) and P63→13 (not 12.6). Inverting
`QJ → P` needs the standard-size list, since 6 could be 30 or 32 and only 32 is a real product.

`2108` works on an **OC** as well as an IC: `0x50`→P400, `0x46`→P350, `0x3C`→P300.

### PUMY-SP is a different frame format — the PURY offsets do NOT transfer

On `PUMY-SP112YMK` outdoor units all 14 banks answer, but:

- the byte after `39FE<bank>` is **not** the PURY's constant `00`. It is systematic:
  **`(330 − DA − bank) mod 256`**, verified on every bank of two units — i.e. these frames carry a
  leading check byte the PURY frames don't, which shifts everything;
- the payloads are heavily `FF`-filled — far fewer live fields than a PURY.

~~Unconfirmed reads pending a labelled sample~~ — **bank `02` is now confirmed against a labelled
frame (§8k):** after the check byte it is `TH8`, an unidentified rising temperature, `FFFF`, **`Vdc`**,
**`I(comp)`**, `FFFF`. Bank `91` is likewise confirmed as **`LEV_A`** / **`LEV_B`** in whole BCD
pulses. Banks `50` and `90` are *not* subscribed by mtool for this family, so the earlier guesses
about them stay unverified — and the PUMY panel's remaining fields turned out to live in a different
opcode family entirely (§8k).

### `RefSystemList` omits powered-off systems

A refrigerant system whose outdoor unit is powered down **does not appear** in `RefSystemList` at
all, even though its indoor units still exist and are still addressable. Useful as a quick
"is that OC alive" check — and a trap if you treat the list as a static inventory.

### Absent devices answer `#NO ACK ERROR`

Probing an M-NET address with nothing on it returns `#NO ACK ERROR` (address-level, independent of
opcode). `SystemData`'s `MCpAdrs` / `DemandUnit` being empty strings is the corresponding
controller-side signal that no MC-p or demand controller is configured.

---

## 8i. Mixed-mode operation — decoded from a live HEAT test (2026-09-03)

Method: switch one indoor unit on a cooling-dominant heat-recovery loop into **HEAT**, and read raw
banks against matched MainteToolNet frames. Worth doing rather than waiting for winter — a single
small unit is enough to tip the loop into mixed mode, though **not immediately** (see the Pre.H.
note below).

### `QjC` and `QjH`

Both live in OC bank `80`:

| Field | Bank | Byte | Encoding |
|---|---|---|---|
| `QjC` cooling indoor capacity | `80` | 6 | plain u8 |
| `QjH` heating indoor capacity | `80` | 8 | plain u8 |

`QjC` verified exactly against labelled frames: `0x1A` = 26 and `0x1F` = 31 matched mtool's 26 and
31. `QjH` sat at `00` through every cooling-only frame and went to **`04`** in the same frame mtool
showed `QjH = 4`. Byte 9 moved with byte 8 in that frame; on one sample it cannot be told apart
from byte 8, so treat byte 9 as unidentified.

### Mode enums

| Field | Cooling-only | Mixed, cooling-dominant |
|---|---|---|
| OC `Ope Mode` | `C.Only` | **`C.Main`** |
| BC `OC Sig` | `C.Only` | **`C.Main`** |
| BC `BC Sig` | `C.O.ON` | **`C.H.ON`** |

**`21S4a` stayed `0`** throughout, i.e. the 4-way valve keeps its cooling orientation in `C.Main`.
So `21S4a` will only be exercised by a heating-dominant loop, not by mixed mode.

### The BC `b` row is confirmed as SVB, empirically

The `b` row had been all-zero in every sample ever taken. During the test it went **non-zero on
exactly the one branch whose IC reached `Heat ON`**, and that branch read `a=0, b=1, c=0` — hot-gas
valve open, liquid and suction shut. That is precisely what §8e predicted from theory; it is now
observed.

### `c=0` means "not on suction", covering stopped units too

§8e originally said `c=0` marked a heating branch or an unused one. A labelled frame with two
**stopped** units showed `c=0` on both of their branches as well, and a unit switched from HEAT to
COOL had its `c` go `0 → 1`. So `c=0` = branch isolated from suction, which includes stopped,
heating, and unused. The `a` row's 1:1 correspondence with `IC S = Cool ON` held in every frame
checked, including with 7 units cooling simultaneously.

### `State = Pre.H.` — a unit can look heating for minutes without being served

IC `State` has a value beyond ON / Run / Stand by / Stop: **`Pre.H.`**. A unit commanded to HEAT
entered `Pre.H.` with `IC S = Heat OFF`, and stayed there for **~7 minutes** — opening its LEV to
500 pulses and letting TH2 rise above room temperature — while the OC still reported `C.Only`,
`QjH = 0` and an all-zero `b` row. Only later did `IC S` become `Heat ON` and the loop flip to
`C.Main`. Do not infer "this unit is heating" from Mode, LEV or pipe temperatures; use `IC S`.

### In HEATING, `SH/SC` is not `TH3 − TH2`

Confirmed: a heating unit displayed `SH/SC = 21.7` with TH2 and TH3 both reading 14.7 — difference
zero. The §8d formula is **cooling-only**, as scoped. The heating (subcool) formula is not yet
established; `Tc − TH2` was close on one sample but not exact, so it is not claimed here.

### Bank-90 trailer — earlier claim RETRACTED

§8d claimed the bank `90` trailer meant `9001` = cooling active, `9000` = idle, `8000` = off. **That
is wrong.** Observed on one IC across the test:

| State | LEV | Trailer |
|---|---|---|
| OFF, mode COOL | 41 | `8000` |
| ON, HEAT, `Pre.H.` / `Heat OFF` | 41 | `9000` *and* `8000` on different samples |
| ON, HEAT, `Pre.H.` / **`Heat ON`** | 180 | **`A001`** |
| ON, COOL, `Cool ON` (earlier) | 150–318 | `9001` |

What survives: **low byte `01` = thermo-ON** (seen for both `Cool ON` → `9001` and `Heat ON` →
`A001`), and the high nibble distinguishes cooling (`9`) from heating (`A`) *when thermo-on*. The
thermo-off values are not explained — the same displayed state produced both `8000` and `9000`.

### The BC valve bitmap is definitively not in the memory banks

> **Followed up 2026-09-04 — see §8k.** The subscription list bounds the search: the five subscribed
> BC opcodes this section never examined (`397EF0`, `397EF1`, `2100`, `197F00`, `3112`) have all now
> been read, and none carries the bitmap either. The best-supported explanation is that **mtool
> derives the `a`/`b`/`c` rows from IC state plus the `210A` branch map**, so there is no opcode to
> find. Stop hunting.

Proven, not suspected: with a labelled frame captured **4 seconds** after a raw snapshot, the
16-bit `a` pattern (`0000110000001000`) and `c` pattern (`1111110111111101`) appear in **none** of
BC banks `00, 01, 02, 40, 80, 91, 92`, in either bit order. mtool must obtain valve state through an
opcode not yet identified. Bank `91` is the only BC bank that moved during the test, so it remains
the best place to look, but it does not contain the bitmap itself.

---

## 8j. Reading a MainteToolNet pcapng — what worked, so nobody relearns it

Notes from extracting `.local/analiza-20260903.pcapng` (16 min, mtool ↔ a G-50BA). Test fixtures:
that pcap plus the older `mtool-2017-session-*.pcapng` and `capture-81-2026-05-19.pcapng`.

### Tooling

**There is no `tshark` on this Mac, but `/usr/sbin/tcpdump` reads pcapng fine** (it announces
`reading from PCAP-NG file …`). No conversion needed.

```sh
# ASCII payloads for one side of the traffic
tcpdump -r cap.pcapng -nn -A 'tcp port 25' | sed 's/[^[:print:]]/./g' > smtp.txt   # trend push
tcpdump -r cap.pcapng -nn -A 'tcp port 80' | sed 's/[^[:print:]]/./g' > http.txt   # queries
# who talks to whom
tcpdump -r cap.pcapng -nn | awk '{print $3" > "$5}' | sed 's/:$//' | sort | uniq -c | sort -rn
```

The `sed` stripping non-printables is **essential** — raw bytes otherwise corrupt the text and
break every regex downstream.

⚠️ `tcpdump -A` interleaves payload with its own header lines, and XML gets split across TCP
segments. It was good enough for line-oriented data, but **a real tool should reassemble TCP
streams** rather than regex over `-A` output.

Timestamps: `-A` emits a header line per packet, e.g.
`17:04:40.216887 IP 192.168.1.100.56472 > 192.168.1.2.80: Flags [P.], …`. Track the most recent
such line to attribute payload lines to a time — needed to pair captures with GUI screenshots.

### Port 25 — the `MnetMonitor` trend push (bulk bank data)

Plaintext SMTP bodies: `[MnetMonitor]`, `RequestID=`, `SmtpServer=`, `[Data]`, rows, `[END]`.
Each data row is `HHMMSS,<DA>,<HEX>`:

```python
re.findall(r'^(\d{6}),(\d*),([0-9A-Fa-f]{4,})\s*$', text, re.M)
```

861 of 881 rows in that capture were `39FE<bank>` memory-bank responses. This is the cheap way to
get a large labelled-in-time corpus of bank payloads for many units at once.

### Port 80 — synchronous queries and the subscription setup

**The trap that cost time: `DA` is an attribute of `MnetCommandList`, not `MnetRouter`.** A regex
anchored on `<MnetRouter[^>]*DA="…"` matches **zero** times.

```python
for da, body in re.findall(r'<MnetCommandList DA="(\d+)"[^>]*>(.*?)</MnetCommandList>', t, re.S):
    for data, rcv in re.findall(r'Data="([0-9A-Fa-f]*)"\s*RcvData="([^"]*)"', body):
        ...   # request has RcvData="*", the response carries the hex
```

**The single most valuable query — which banks mtool actually polls per unit:**

```python
re.findall(r'<SendCommandRecord\s+DA="(\d+)"\s+Data="([0-9A-Fa-f]+)"', t)
```

That is how the `210A` branch opcode was found, and how it was established that a panel field must
live in the subscribed set. Run it first on any new capture.

### Frame conventions worth knowing before parsing

- **Response = request with the second byte's high bit set:** `397E`→`39FE`, `2100`→`2180`,
  `210A`→`218A`, `2D0B`→`2D8B`.
- `MnetRouter` is issued as **`setRequest`**, even though it reads (see §8h).
- `RcvData="#NO ACK ERROR"` = nothing at that M-NET address, independent of opcode.
- Payload encoding: signed BCD tenths, `7FFF` = sensor absent (§8d). **PUMY frames prepend a check
  byte `(330 − DA − bank) mod 256`** which must be skipped or every offset is wrong (§8h).
- Synchronous `MnetRouter` traffic in that capture is confined to the *Connect Infor* scan and model
  selection; the Operation Status Monitor panel itself is fed by the SMTP subscription. So if a
  displayed field isn't in a subscribed bank, look for a **different dialog's** one-shot query.

---

## 8k. The `197F` / `19FF` family — where the OC panel actually lives (2026-09-04)

Method: a 3-minute capture (`.local/analiza2-20260904.pcapng`) of the trend push with mtool's
*Operation Status Monitor* open on **OC 95**, a PUMY, paired with a screenshot whose PC clock read
`08:11:49`. The rows stamped `081150`–`081154` are that screenshot's sample, matched on three
independent values — `TH8 41.8`, `I(comp) 6.3`, `VDC 548.0`. So this is a labelled frame, not an
inference. The controller's clock runs ~4 s ahead of the PC's.

⚠️ **First, why the earlier search failed: the PUMY OC panel is not carried by `397Exx` at all.**
Its subscription is four opcodes — `197F02`, `197F10<addr>` (×14 addresses), `397E02`, `397E91`.
§8f and §8i looked only in `397E` banks, so the flags were never in scope.

### `19FF10<addr>` — a byte-addressed memory window

Response layout: `19FF 10 <addr> <handle> 00 <8 data bytes>`, the 8 bytes being **4 × u16
little-endian** starting at `addr`, two bytes per field. Consecutive frames deliberately overlap
(mtool reads `0x06` and `0x0A`, which share `0x0A`/`0x0C`) and the overlapping values agree — that
is what proves the addressing rather than assumes it.

The units are **not** §8d's BCD tenths. These are plain little-endian binary:

- temperatures, pressures, subcool — **hundredths** (`0x0827` = 20.87)
- currents — **tenths** (`0x003F` = 6.3 A)
- Hz, fan step, LEV pulses — **integers**

| addr | Field | Confidence |
|---|---|---|
| `0x00` | *unidentified*, constant `0x04` | ~~IC count~~ **RETRACTED** — OC 97 has **one** IC and also reads `4` |
| `0x03` | **FAN** step | confirmed — `3`/`5` on OC 95, `6` on OC 97's panel, `0` on a stopped unit |
| `0x05` | *unidentified*, per-unit constant (`0x81` OC 95, `0x74` OC 97) | ~~flag byte~~ **RETRACTED** — see below |
| `0x06` | **ETm** target evaporating temp (5.00) | constant, as a target should be |
| `0x08` | **Pdm** target discharge pressure (29.50) | constant |
| `0x0A`–`0x20` | **LEV 1–12** | exact on all 12 (`60,60,158,158,60×8`) |
| `0x2A`–`0x40` | **SCm 1–12** | `SCm3` = 10.00 ✓, rest `0` ✓ |
| `0x4A`–`0x60` | **SC 1–12** | `SC3` = 13.16 → panel 13.2 ✓ |
| `0x6A` | **SC** | 12.95 → 13.0 ✓ |
| `0x6C` | **SCm** target subcool | 8.00 ✓ |
| `0x6E` | **F/Hz** | 33 ✓ (46 → 39 → 33 over the three cycles) |
| `0x70` | **TH4** | 65.19 → 65.2 ✓ |
| `0x72` | **TH6** | 25.84 → 25.8 ✓ |
| `0x74` | **TH7** | 21.47 → 21.5 ✓ |
| `0x76` | **TH3** | 22.26 → 22.3 ✓ |
| `0x78` | **TH8** | 41.78 → 41.8 ✓ |
| `0x7A` | **63HS** high pressure | 20.87 → 20.9 ✓ |
| `0x7C` | **I(input)** | 1.6 ✓ (2.0 → 1.8 → 1.6) |
| `0x7E` | **I(comp)** | 6.3 ✓ — independently agrees with `39FE02` |
| `0x80` | *unidentified* | `0xE1C1` on OC 95, `0x39B0` on OC 97 — not a fixed sentinel |
| `0x22`–`0x28` | LEV 13–16 | unused on both units (`60`/`70` idle defaults) |
| `0x42`–`0x48`, `0x62`–`0x68` | SCm 13–16, SC 13–16 | all zero on both units |
| `0x82` and up | — | random bytes; **page 10 ends at `0x81`** |

The `m` suffix means *target*: `ETm`, `Pdm` and `SCm` sat perfectly constant while `SC`, `F/Hz` and
every temperature moved. Don't read a constant there as a broken decode.

⚠️ **The flags are NOT on page 10 at all** (corrected 2026-09-04, later the same day). The earlier
guess that `0x05` was the flag byte with bit 0 = `52C` is **wrong**, and two independent checks kill
it:

- **A same-unit running/stopped diff.** OC 95 was running at 08:11 (`52C = 1`, `F/Hz 33`, `FAN 3`)
  and stopped by mid-afternoon (`F/Hz 0`, `FAN 0`). Across that change **only `0x03` moved** —
  `0x00`, `0x02`, `0x04` and `0x05` were byte-identical. `52C` cannot be in `0x00`–`0x05`.
- **`0x05` is a per-unit constant**, `0x81` on OC 95 in *both* states and `0x74` on OC 97, so it
  looks like configuration, not state.

And the whole page is now accounted for (`0x00`–`0x81`, table above), with no byte left over that
could hold six booleans. So `52C`, `21S4`, `SV1(A)(B)(C)` and `demand` live in **another record** —
the remaining candidates are `19FF02`'s undecoded `lead`/`f0`/`f1`, `39FE02` byte 2–3, `39FE91`
bytes 0–3, or a page other than `10`. A same-unit differential is still the right method; there is
just no need to capture a trend for it now (see the request-form correction below).

**A usable differential exists right now:** OC 97 shows `SV1(A) = 1` while OC 95 showed all three
`SV1` bits `0`, and OC 95 cycles its compressor within the hour.

### `19FF02` — a short status record, and this one reads standalone

Lead byte plus six u16, in §8d's 13-byte shape but **big-endian and binary**:

| Field | Meaning |
|---|---|
| f2 | **minutes of continuous compressor operation** |
| f4 | **TH2**, hundredths |
| f5 | **63LS** low pressure, hundredths |
| lead, f0, f1, f3 | undecoded — `f0`/`f1` swing non-monotonically, `f3` is always `0000` |

`f2` went `0x1D → 0x1E → 0x1F` across three one-minute cycles; reads `0000` on OC 97, which is
stopped; and read `0000` on OC 95 later the same morning once its own compressor stopped.

`f4`/`f5` are claimed on three labelled samples plus a physical cross-check: on the **stopped** OC 97
they read 23.05 °C and 14.65 kgf/cm² — near-ambient, and near the equalized R410A saturation
pressure for that temperature — while on OC 95 both rose together (`6.90/6.70 → 8.11/7.45 →
12.09/11.02`) exactly as its compressor wound down and the circuit equalized.

### The request form: `197F10<addr>7600` — the 5th byte is mandatory

**Corrected 2026-09-04.** An earlier version of this section concluded that `197F10<addr>` only
works inside a `MnetMonitor` subscription, and therefore that the PUMY panel could only be read from
the controller's own subnet. **That was wrong, and the cause was the request, not the transport.**

`197F10<addr>` on its own answers with an empty or stale payload:

```
197F100A       -> 19FF100AED3C0000000000000000     zeros
197F106A       -> 19FF106A8D3CCFE425238D750252     stale; byte-identical across 20 minutes
197F100A08     -> 19FF100A08E4000000000000CC01     zeros — so 0x76 is not arbitrary
197F100A76     -> 19FF100A767636013C003C003C00     LIVE
197F100A7600   -> 19FF100A760036013C003C003C00     LIVE, byte-identical to mtool's format
```

The reply **echoes the request's 5th and 6th bytes** into the two positions after `<addr>`, which is
why mtool's frames show a constant `7600`: it sends `197F10<addr>7600`. Send nothing there and the
controller substitutes a check byte of the form **`(344 − DA − addr) mod 256`** — verified at five
addresses on each of two units (DA 95 sums to 249, DA 97 to 247, and 97 − 95 = 2). Same shape as the
`(330 − DA − bank)` bank check byte of §8h.

`0x76`'s meaning is unknown; `0x00` and `0x08` in that position both return zeros, so treat it as a
required literal.

**Consequence: the whole PUMY panel reads synchronously from anywhere that can reach the servlet.**
No trend push, no SMTP listener, no presence on the controller's subnet. `g50a mnet-raw --da 97
197F106A7600` is enough.

⚠️ **Rate-limit yourself.** Rapid sequential `MnetRouter` requests made a live G-50BA time out at
60 s while a monitoring system was polling it every 10 s. It recovered on its own after a pause.
Keep batches to a handful of frames.

### Validated on a second unit, against two labelled panels

Read on **OC 97** at 14:17 against panels at 14:10:07 and 14:14:07 (`FAN 6`, `ETm 9.0`,
`Pdm 29.5`, `LEV1 310`, `LEV2–12 60`, `SCm 8.0`, `F/Hz 35`, `TH4 56.1`, `TH6 13.7`, `TH7 31.6`,
`TH3 34.2`, `TH8 43.9`, `63HS 20.9`, `I(input) 1.6`, `I(comp) 5.9`):

| addr | decoded | panel |
|---|---|---|
| `0x03` | 6 | `FAN 6` ✓ |
| `0x06` | 9.00 | `ETm 9.0` ✓ |
| `0x08` | 29.50 | `Pdm 29.5` ✓ |
| `0x0A`–`0x0C` | 310, 60 | `LEV1 310`, `LEV2 60` ✓ |
| `0x6C` | 8.00 | `SCm 8.0` ✓ |
| `0x6E` | 35 | `F/Hz 35` ✓ |
| `0x70`–`0x78` | 58.16, 13.27, 32.04, 35.53, 44.32 | `TH4`, `TH6`, `TH7`, `TH3`, `TH8` ✓ |
| `0x7A`–`0x7E` | 21.37, 1.6, 6.0 | `63HS`, `I(input)`, `I(comp)` ✓ |

A second unit, different values, a different `ETm`/`Pdm` pair and a `LEV1` three times the idle
floor. The map is not a fit to one frame.

**`19FF02`'s `f4` = `TH2` is also now confirmed**, with reads at 14:14:01 and 14:14:21 bracketing a
14:14:07 panel by six seconds: `f4` 32.04 → **panel `TH2 31.2`** → 32.90 (rising), `f5` 9.55 →
**panel `63LS 9.7`** → 9.52 (falling). One earlier read had `f4` = 20.30 while the panel had read
30.8 ninety seconds before — a genuine ~10 K transient, and a coherent one: that loop was running
`SC` 0.6–1.0 K with its single indoor unit at `SH/SC` 2.0–2.2 and the LEV wide open at 310, i.e.
close enough to flooding that a liquid slug to the suction line is expected. **Take one sample per
field and you will mis-identify it; bracket the panel.**

### `397EF0` is an identity bank on every device class

Payload offsets are zero-based **after** the lead byte (a PURY's `00`, a PUMY's check byte):

| bytes | Field |
|---|---|
| 0 | model / generation code |
| 2–3 | **capacity, BCD** — `0400` = P400, `0350` = P350, `0112` = P112; `0000` on BCs and ICs |
| 6–7 | **firmware version, BCD** — `0310` = 3.10, `4000` = 40.00, `0704` = 7.04 |

Calibrated against units of *known* capacity and *known* firmware, so the decode is anchored at both
ends rather than fitted:

| Unit | byte 0 | capacity | version |
|---|---|---|---|
| OC 66 | `DE` | `0400` → P400 ✓ known | 3.10 ✓ known |
| OC 51 | `DE` | `0350` → P350 ✓ known | 3.10 |
| OC 51 (other controller) | `81` | `0350` → P350 | 5.13 |
| OC 95 | `D6` | `0112` → P112 | 40.00 ✓ matches panel `Ver40.00` |
| OC 97 | `D6` | `0112` → P112 | 40.00 |
| BC 67 | `26` | `0000` | 7.04 |
| BC 82 | `27` | `0000` | 6.08 |
| IC 24 | `70` | `0000` | 1.50 |

Two units of identical capacity but different generation (`DE` vs `81`, both P350) show byte 0 is a
model code and not derived from capacity.

⚠️ **`2108` returns `0xFF` on the PUMY family** — verified on both OC 95 and OC 97 — so `397EF0` is
the only way to read a PUMY's capacity. `2104` gives series code `0C` for both, against `A2` for the
PURYs, which is the documented reason the PURY field map does not transfer (§8h).

⚠️ **mtool's panel title is the operator's model *selection*, not the unit's identity.** The OC 95
panel reads `PUMY-P36/48NKMU2(-BS)` — a North-American designation — while `397EF0` reports P112,
consistent with a `PUMY-SP112YMK`. Trust `397EF0`. (The `Ver40.00` in the same title *is* read from
the unit.)

**Confirmed by experiment:** starting the monitor with a *different* model selected
(`PUMY-P60NKMU2(-BS)`) changed the title and **nothing else** — same field set, same data, same
opcodes. Model Selection is cosmetic; it does not change what is polled.

### The PUMY check byte, confirmed twice more

`(330 − DA − bank) mod 256` (§8h) held on two new pairs: DA 95 / bank `F0` → `0xFB`, and DA 97 /
bank `F0` → `0xF9`.

### The BC valve bitmap: mtool almost certainly derives it

§8i proved the bitmap is in none of the BC's `397E` banks and left "some opcode not yet identified"
as the explanation. **The subscription list bounds what "not yet identified" can mean.** For DA 67
and 82 mtool subscribes to exactly:

```
397EF0  397EF1  2100  197F00  3112  397E00  397E01  397E02  397E80(67 only)  397E91  397E92
```

§8i searched `00, 01, 02, 40, 80, 91, 92` — note `40` is not even subscribed — leaving `397EF0`,
`397EF1`, `2100`, `197F00` and `3112` genuinely unexamined. All five have now been read on both
BCs, and **none contains a 16-bit pattern resembling the `a` / `c` rows**:

| Opcode | BC 67 response | What it is |
|---|---|---|
| `397EF0` | `39FEF000260000000284070420000000` | identity (above) |
| `397EF1` | `39FEF100010000000000000000000000` | one non-zero byte |
| `2100` | `21808584438342A652801080118012` | neighbour list — 67 self, 66 the OC, 82 the sub BC, then ICs |
| `197F00` | `19FF00006743004000000000` | identity echo — `0x67`/`0x43` are the DA in BCD and in hex |
| `3112` | `319201` | a single `01` |

**So there is no BC valve query, and the likeliest explanation is that mtool computes those rows.**
Every observation in §8e and §8i is a function of data mtool already holds:

- `a = 1` iff that branch's IC reads `IC S = Cool ON` — matched 15/15, and again with 7 units cooling
- `b = 1` iff the IC reads `Heat ON` — the single heating branch in the §8i test
- `c = 0` iff the branch is stopped, heating, or unused — all of which follow from IC state plus the
  `210A` branch map

A genuine hardware readout would be expected to disagree with the derivation *sometimes*; across
every sample ever taken it never has. **Treat the BC valve rows as a derived view and stop hunting
for the opcode.** To falsify, find a state where the two must differ: a BC changeover or defrost, or
a branch whose SVA the outdoor unit shuts while its indoor unit still reports `Cool ON`.

### Reading captures — use the tool, not `tcpdump -A`

`packages/mtool-pcap` now holds a pcapng/pcap reader, TCP reassembly and these extractors, with a
CLI. §8j's `tcpdump -A` recipe is still fine for a first look but **loses records that split across
segments** — one row did in this very capture (`39FE82002E01080A01` + `030020640104`).

```sh
node packages/mtool-pcap/dist/cli.js banks cap.pcapng            # DA x opcode, either transport
node packages/mtool-pcap/dist/cli.js subs  cap.pcapng            # subscription list
node packages/mtool-pcap/dist/cli.js trend cap.pcapng --da 95    # trend rows, one unit
```

⚠️ **`subs` is empty unless the capture covers the moment a monitor panel was opened.**
`analiza2-20260904.pcapng` missed it and has no `SendCommandRecord` at all;
`analiza-20260903.pcapng` has the full list. `banks` reconstructs the same answer either way, from
whatever actually flowed.


---

## 8l. `197F00` is the DipSW Monitor's read — the dip switches are on the bus (2026-09-07)

mtool's *DipSW Monitor* uses exactly **two** opcodes, and nothing else:

```
197F00 -> 19FF00 <13-byte payload>
2104   -> 2184 80 FFFF <DA> 07 B0 00        (model / attribute)
```

Captured with the dialog open on IC 024 and paired with the panel itself (`Address 024`,
`Attribute IC`, `Model F/P`, `Board Indoor Unit`), so the switch bits below are **labelled, not
inferred**.

### Payload map

Payload = the 13 bytes after `19FF00`, zero-indexed:

| idx | Field | Evidence |
|---|---|---|
| 0 | **DA** | `0x18` = 24 |
| 1 | *unidentified* | `DA + 0x61` on all eight `F/P` units, but **not** a general rule — see the model note |
| 2–3 | **SW1**, u16 little-endian, bit *n−1* = switch *n* | `0x0100` → bit 8 → **SW1-9 ON**; the panel shows exactly one switch on, #9, and SW1-9 is *Auto restart after power failure* — which is plausibly ON estate-wide, so the mapping is confirmed by meaning and not only by position |
| 4 | **SW2**, bit *n−1* = switch *n* | `0x04` → **SW2-3 ON**, matching the panel |
| 5 | **SW3**, bit *n−1* = switch *n* | `0x8C` = bits 2,3,7 → **SW3-3, SW3-4, SW3-8 ON**, exactly the three the panel shows |
| 6–7 | `D0 28` on every `F/P` unit seen | candidates for SW4 / SW7 / SW8 / SWIC; **unresolved** — see below |
| 8 | **bit 3 = SWC** (air-outlet selector, the monitor's "SWIC-6"); **bit 1 = CN32 lockout** (live input, *not* a switch) | 2026-10-15..17, see *Byte 8* below; other bits always 0 so far |
| 9–11 | **live state, NOT switches** | see the warning below |
| 12 | `0x03` on `F/P` | |

**`SW2` is the capacity code in binary**, and it equals `2108`'s `QJ`. Confirmed on **three unit
types**, against both labelled panels and `2108`:

| Unit | SW2 byte | Switches ON | QJ | Capacity |
|---|---|---|---|---|
| IC 024 London | `0x04` | 3 | 4 | P20 |
| IC 028 Berlin | `0x05` | 1, 3 | 5 | P25 |
| ICs 012/035/049 (GUF) | `0x0D` | 1, 3, 4 | 13 | P63 |

The two labelled panels make this airtight: London's SW2 shows **only #3**, Berlin's shows **#1 and
#3**, and those are the *only* switches that differ between the two units in the entire dialog.

### ⚠️ The payload layout is model-dependent — check `2104` first

`F/P` indoor units return a **13-byte** payload; the `GUF-100RDH` fresh-air units return **10**:

```
IC 24 (F/P, P20): 19FF00 18 79 00 01 04 8C D0 28 00 48 A0 05 03
IC 12 (GUF, P63): 19FF00 0C 0C 00 00 0D 00 11 00 88 09
```

Bytes 0 (DA) and 2–5 (SW1/SW2/SW3) carry the same meaning on both, and everything from byte 6 on
does not. Byte 1 is `DA + 0x61` on every `F/P` unit but takes unrelated values on the GUFs
(`0x0C`, `0x04`, `0x00` for DAs 12, 35, 49), so **do not treat it as a rule** — an earlier version of
this section did. Parse only bytes 0–5 without first identifying the model via `2104`, whose
response length also varies by type.

**Why bytes 6–7 are still unresolved:** the panel also shows **SW4, SW7, SW8 and SWIC** (London reads
SW4-5, SW7-4, SW8-1, SWIC-2/3/4 ON), and those bytes are constant at `D0 28` across every `F/P` unit
seen (eight on one floor, seventeen on another) — which are also identical in those switch banks, so
there is no signal to correlate. The GUFs differ in both, but their layout differs too, so they
cannot be diffed against the `F/P` units either. Resolving this needs a labelled panel for a unit
that shares the `F/P` layout **but differs in SW4/SW7/SW8**.

### Byte 8 — SWC and the CN32 lockout (2026-10-15..17)

Seventeen `F/P` units on one PURY loop returned four values of byte 8 — `00`, `02`, `08`, `0A` — so two
bits vary. Labelled DipSW Monitor panels for three of them separate the two bits:

| Unit | byte 8 | Panel differs from the `00` unit in | Runs on `Drive=ON`? |
|---|---|---|---|
| A | `00` | — | yes |
| B | `0A` | **SWIC-6 (SWC) ON**, nothing else | **no** |
| C | `08` | **SWIC-6 (SWC) ON**, nothing else | yes |

B and C share the one visible difference (SWC), so **bit 3 (`0x08`) = SWC**. B's extra bit 1 has
**no switch on the panel** at all. Per OC404 §5, SWC chooses upper-only vs upper-and-lower air
outlet: a mechanical setting, unrelated to running.

**Bit 1 (`0x02`) is the CN32 remote ON/OFF input holding the unit in its external-control lockout.**
Evidence, all from the same loop:

- It was set on exactly the 9 units that would not stay on, and on none of the 8 that ran — across
  both `SWC` values, so it is not a proxy for SWC.
- Each of those 9 had a field-fitted **window-contact interlock** on CN32 (a PAC-SE55RA-style
  adapter feeding a small relay module). The window wiring had been cut during a refurbishment.
  Shorting or opening the window wires changed nothing — the module held its output regardless.
- **Unplugging CN32 (or cutting the cable after the module) cleared bit 1 on every one of the 9**,
  read back on the bus immediately, and each unit then accepted `Drive=ON` and kept running. Seven
  of them read `0A → 08`, two `02 → 00` — SWC untouched.
- It survived a power cycle of all indoor units while the adapter stayed plugged in — live input
  state, not a latched fault.

Behaviour while bit 1 is set, worth recognising without a bus read:

- The controller **accepts** `setRequest Drive="ON"` (setResponse, no error), `Mode` and `SetTemp`
  stick, but `Drive` reads back **OFF within ~20 s** — every time, slow-paced or not. Not bus load.
- No alarm is raised and `ErrorSign` stays OFF.
- A local remote shows a **blinking prohibit icon** when ON is pressed; `CHECK` reports only "RC"
  (no stored error).
- `DriveItem`/`ModeItem` etc. still read `CHK_OFF` — this is *not* the controller's prohibit
  (`0D0B`, `clear-prohibit` cannot release it).

The adapter sheet (PAC-SE55RA-E, written for Mr.SLIM A-control) explains it: CN32 Red–Brown closed =
remote/central ON/OFF locked out and the unit follows Orange–Red, which is open in a prohibit-only
wiring = OFF. That sheet is not verified against City Multi boards, but the bus behaviour matches it.

`g50a dipsw <da>...` decodes bytes 0–5 and both byte-8 flags (`decodeIndoorDipSwitches` in
`g50a-client`); the flags are reported only for the 13-byte `F/P` layout.

### SW1-1 ON with no remote fitted — `TH1` freezes

All seventeen units above have **SW1-1 ON** (room temperature from the remote's sensor) and, during
the refurbishment, **no remote attached**. Their `397E00` `TH1` and the XML `InletTemp` then **did
not change at all** — same value across ~80 min while `TH2`/`TH3` on the same unit moved by up to
1.2 K, and the same values as 10 days earlier — even on units running in cooling. Readings came in
coarse ~0.4 K steps (`21.3 / 21.7 / 22.1 / 22.4`). On the two units later fitted with a remote,
`TH1` started moving (21.3 → 20.5 and 21.7 → 20.5 within the hour). The likely reading: with SW1-1
ON, `TH1`/`InletTemp` reports the remote's sensor, and with no remote it is a stale value rather than
the intake thermistor. Two units is thin evidence; one more unit without a known remote also moved,
so this is not yet a rule. Until it is, treat a frozen `InletTemp` on a remote-less unit as "no room
reading", not as a room at constant temperature.

### ⚠️ Bytes 9–11 are live state — an earlier reading of them was wrong

A previous pass compared these bytes across units and concluded there was a "two-valued
configuration field" distinguishing some ICs. **That was an artifact of sampling different units at
different moments.** The same unit (IC 24) returned three different triples inside one hour:

| Time | idx 9–11 | Unit state |
|---|---|---|
| ~15:5x | `48 E0 25` | — |
| 16:51 | `4A E4 05` | — |
| 16:55 | `48 E0 05` | thermo-off, LEV 41 |

Dip switches cannot change by themselves, so these are runtime bytes. **Only bytes 2–5 are
configuration.**

They do not track drive state either. Three reads a minute apart with the unit in an *identical*
state — thermo-off, `LEV 41`, bank `90` reading `0041 9000` every time — still moved:

| Time | idx 9–11 | bank `90` |
|---|---|---|
| 16:55:53 | `48 E0 05` | `0041 9000` |
| 16:56:48 | `48 E4 25` | `0041 9000` |
| 16:57:45 | `48 E4 05` | `0041 9000` |
| 17:0x (later) | `48 **A0** 05` | — |

Byte 9 held; bytes 10 and 11 each flipped a single bit (`0x04` and `0x20`) on a sub-minute timescale
with nothing about the unit changing. That is the signature of **handshake / validity bits**, in the
same family as the mandatory `0x76` request byte of §8k — not data. **Build nothing on bytes 9–11.**

When diffing configuration across units, diff bytes 2–5 only, and prove a candidate byte is static
by re-reading *one* unit several minutes apart before drawing any conclusion from it.

### Reading dip switches for a whole floor

`197F00` answers synchronously from anywhere, so the DipSW Monitor is no longer needed to audit
switch settings in bulk:

```sh
for da in 16 17 18 19 20 21 22 23 24; do
  g50a mnet-raw --host <h> --da $da 197F00
done
```

### The `F/P` model class is the **PFFY** series — floor standing

`Model F/P` in mtool's DipSW Monitor corresponds to Mitsubishi's **PFFY-P·VKM-E** floor-standing
indoor units (`PFFY-P20 / P25 / P32 / P40VKM-E`), per service manual **OC404**. Two consequences
worth knowing before interpreting `TH1`:

- **The intake is at floor level.** Unlike a ceiling cassette, this unit samples air at the bottom of
  the room, where cold air pools. A low `TH1` relative to mid-room is therefore *geometrically*
  possible on this model without any sensor fault, so distinguishing the two needs a control unit or
  a physical measurement.
- **`TH1` is `TH21` on the board** — the manual calls it the *room temperature thermistor*; `TH22` is
  the liquid pipe and `TH23` the gas pipe, matching bank `00`'s `TH1`/`TH2`/`TH3`.

### SW1/SW2/SW3/SW4 functions on `Model F/P` (`PFFY`), from OC404 §9-3

The authoritative table, so these are the *meanings* behind the bits above. Effective timing matters:
**SW1/SW3 take effect "under suspension"** (unit stopped), **SW2/SW4 "before power supply ON"**.

| SW1 | Function | ON | OFF |
|---|---|---|---|
| 1 | **Thermistor (room temperature detection) position** | built-in **remote controller** | **indoor unit** |
| 2 | Filter clogging detection | provided | not provided |
| 3 | Filter cleaning | 2,500 hr | **100 hr** |
| 4 | Fresh air intake | effective | not effective |
| 5 | Switching remote controller display | indicates thermostat ON | indicates fan operation ON/OFF |
| 6 | Humidifier control | always while heat is ON | depends on condition |
| 7 | Air flow when… | Low | Extra low |
| 8 | Heat thermostat OFF | setting air flow | depends on SW1-7 |
| 9 | **Auto restart function** | **effective** | not effective |
| 10 | Power ON/OFF by breaker | effective | not effective |

**SW2 (poles 1–6) is the capacity code**, and the manual gives a pattern per capacity — which is
exactly the `QJ` value in binary, confirming the byte-4 decode above from the vendor side.

| SW3 | Function | ON | OFF |
|---|---|---|---|
| 1 | Heat pump / cooling only | cooling only | **heat pump** |
| 2 | Limitation at damper open operation | not effective | effective |
| 3 | Vane | available | not available |
| 4 | Vane swing function | available | not available |
| 5 | Vane horizontal angle | second setting | first setting |
| 6 | Vane cooling limit angle | horizontal | Down B, C |
| 7 | Change LEV opening when thermostat OFF | effective | not effective |
| 8 | Heat 4 degrees up | not effective | effective |
| 9 | **Superheat setting temperature** | 9 (5) degrees | **6 (2) degrees** |
| 10 | **Sub cool setting temperature** | 15 degrees | **10 degrees** |

⚠️ **Dip switches are read-only over M-NET — there is no write path.** `197F00` exposes them, and
MainteToolNet's *Indoor unit function settings* dialog (manual §3.16, "Setting the Values for Indoor
unit Functions") offers only **two** functions:

```
Thermo differential of the heater
Differential of auto mode changing
```

Neither is the thermistor position, so **SW1-1 can only be changed physically on the board.** Note
also *which* board: the OC404 tables put **SW1 on the address board**, while SW2/SW3/SW4 are on the
**indoor controller board** — and SW1/SW3 take effect "under suspension", so the unit must be
stopped.

`SW4` (poles 1–5) is **model selection**, factory-preset per model; `SWC` selects the air outlet
(see OC404 §5); `SW11`/`SW12` are the rotary address switches and `SW14` the connection number for
an R2-series outdoor unit; `SW5` selects 220 V / 240 V.

**Why SW3-9/SW3-10 are useful:** they set the indoor unit's *target* superheat and subcool. On our
installation both read OFF, i.e. **target SH = 6 K and target SC = 10 K**, which gives a reference
for judging whether a measured `SH/SC` from bank `81` is normal or flooded.

**SW1-1 is the one that matters for diagnostics.** It selects which sensor the unit *controls on*. With
it OFF, the controlled variable is the indoor unit's own intake thermistor — i.e. the `TH1` of bank
`00`, and the `InletTemp` the controller reports. Two consequences:

- A unit whose `TH1` reads wrong will drive the **room** wrong by exactly that error, while looking
  perfectly healthy in every table (see the `InletTemp` warning in §8d's neighbourhood).
- Sampling many units, `TH1` sits within ~0.5 K of each unit's own setpoint, which is a *tautology*
  under this setting rather than evidence of comfort — and it is a quick way to confirm SW1-1 is OFF
  across an installation without reading the switch.

**Quantifying a suspect room thermistor.** OC404 §9-1 gives the check as "disconnect the connector,
measure resistance; normal 4.3–9.6 kΩ at 10–30 °C ambient; abnormal = open or short", and the
characteristic is `Rt = 15·exp{3480·(1/(273+t) − 1/273)}` kΩ with `R0 = 15 kΩ ±3 %`, `B = 3480 ±2 %`:

| °C | kΩ | | °C | kΩ |
|---|---|---|---|---|
| 0 | 15.0 | | 22 | 5.80 |
| 10 | 9.6 | | 24 | 5.35 |
| 18.5 | 6.68 | | 25 | 5.2 |
| 20 | 6.28 | | 30 | 4.3 |

⚠️ **The manual's pass/fail band will NOT catch a drifted sensor.** A thermistor reading 6.7 kΩ in a
24.5 °C room is reporting ~18.5 °C — badly wrong, and comfortably inside the "normal" 4.3–9.6 kΩ
window. To test for drift, compare the measured resistance against the **actual** room temperature
using the curve above, not against the band.

**SW1-3 = OFF is worth knowing before interpreting `FilterSign`:** a 100-hour filter reminder trips
after ~4 days of running, so `FilterSign` reads ON more or less permanently on every unit and carries
no information about actual filter condition.

⚠️ **Switch numbering is model-dependent.** The dialog itself warns that "title of DipSW on the
circuit board has the difference depending on the model" and points at a SWA/SWB conversion table.
The bit→switch mapping above is verified only on `Model F/P`, `Board Indoor Unit`. Do not carry a
*meaning* (as opposed to a bit position) across models without a labelled panel for that model.

## 8m. Reading the controller's stored alarm history — `<Alarm><AlarmList>`

The G-50 keeps an on-board alarm history that survives the units being off, readable with a plain
unauthenticated `getRequest`. This is what mtool's error-history views read, and it is how error
codes were pulled for the 4N estate without MainteToolNet.

```xml
<Packet><Command>getRequest</Command>
  <DatabaseManager>
    <Alarm><AlarmList PriorityLevel="0"/></Alarm>
  </DatabaseManager>
</Packet>
```

`PriorityLevel` is **mandatory** — omitting it returns `<ERROR Point="PriorityLevel" Code="0102"
Message="Insufficiency Attribute"/>`. It is also a **filter**, not just a flag; the history is
partitioned across levels and you must read each one to see everything:

| PriorityLevel | Holds (observed on G-50BA 3.33) |
|---|---|
| `0` | Comms / system faults — `6607` No-ACK, `6608` No-response, etc. (`Detect="0"`) |
| `1` | Preliminary / intermittent codes — e.g. `1204` |
| `2` | Sensor & refrigerant faults — e.g. `5105`, `5112`, `5115` |
| `3` | (empty on this install) |

Each `<AlarmRecord>` carries:

| Attr | Meaning |
|---|---|
| `Index` | Row number within the level |
| `Address` | M-NET address that raised it (OC/BC/BS or IC) |
| `Detect` | Detecting sub-unit (often the IC branch for a BC-side fault; `0` for comms) |
| `AlarmCode` | The 4-digit check code (look up in the unit's service handbook) |
| `Year`…`Second` | Onset timestamp (controller clock — reliable; the OC's own clock may be wrong) |
| `RecovYear`…`RecovSecond` | Recovery timestamp; **all blank = still active** |
| `Count` | Repeat count for a recurring preliminary code (seen on `1204`) |

A record is **active** when its `Recov*` fields are empty. A daily recovery time that always lands
at the same clock minute (e.g. 17:00) is a scheduled OFF clearing the flag, not a real self-repair —
cross-check against the unit's drive state. The live snapshot equivalent is
`AlarmStatusList` (`g50a alarms`), which lists only currently-active alarms; `AlarmList` is the
historical log with onset/recovery pairs.

## 8d-OC2. Outdoor banks DECODED — PUMY block (PUMY-P200YKM4, 2026-10-06)

The PUMY mini-City-Multi outdoor unit (here **OC 89, PUMY-P200YKM4.TH fw 30.00**) answers the same
`397Exx` banks as the PURY (§8d-OC), but a **newer MainteToolNet is required** — an older copy
returns "Uncorrespondence unit type" and the `197F10` panel path used for the older PUMYs (OC 95/97,
§8k) does **not** apply here; this generation is read on `397E`. Decoded from a pcapng paired with
labelled *Operation Status Monitor* frames in **three states (cool / heat / idle)**, so each field is
verified by its movement, not a single fit. Same signed-BCD-tenths helper as §8d unless noted.

| Bank | Field map (after the lead byte) | Notes |
|---|---|---|
| `00` | **63HS**, **TH4**, _unid (~15, stable)_, **63LS** | BCD tenths; `7FFF`=absent in tail |
| `01` | **TH3**, **TH6**, **TH2** | signed BCD tenths (neg = top nibble ≥ 8) |
| `02` | **TH7**, _unid_, —, **VDC** (×0.1 V), **I(comp)** (×0.1 A) | VDC e.g. `5810`=581.0 V |
| `09` | **GR**, **HIC SC**, **HIC SCm**, **W(comp)** (binary W), **I(input)** (×0.1 A) | W(comp) is plain binary: `05EB`=1515 W |
| `81` | **Pdm**, **LEV_A**, **LEV_B**, **ETm**, **SC**, **SCm** | LEV_A/B integer; ETm `0090`=9.0 |
| `90` | **F/Hz**, **Foc** | plain hex: `0x24`=36 Hz, `0x1F`=31, `0x00`=0 |

Cross-mode confirmations (cool 19:48 / heat 19:54 / idle 19:58):

- **F/Hz** `90`: `24`/`1F`/`00` = 36 / 31 / 0 Hz.
- **W(comp)** `09` (binary): `05EB`/`0498`/`060C` = 1515 / 1176 / 1548 W.
- **ETm** `81`: `0060`/`0090`/`0120` = 6.0 / 9.0 / 12.0.
- **VDC** `02`: 560.0 → 581.0 V; **I(comp)** `02`: 9.8 → 0.0 A; **I(input)** `09`: 2.8 → 0.0 A.
- **63HS/63LS/TH4/TH7** `00`/`02`: exact in all three frames.

Still open: the `00`/`01`/`02` unidentified slots (one reads a stable ~15 °C; bank 02 has a second
unmapped temp), and the longer PUMY-only banks (`50`–`5A`, `92`–`96`) carry the SCm1-30 / SC1-30 /
per-IC arrays and demand/valve flags — not yet mapped field-by-field.

### Fresh-air unit (FU / GUF-100RD) — decoded (2026-10-06)

The interlocked FU (DA 43) is **not** polled on `397E` at all; it uses the GUF/Lossnay opcode family,
**one opcode per field** (not banked). Decoded from the same pcapng (cool/heat/idle), temperatures in
the same signed-BCD-tenths as the IC/OC:

| Opcode | Field | Encoding |
|---|---|---|
| `358326` | **TH1** (intake / return air) | signed BCD tenths |
| `358010` | **TH2** (liquid pipe) | signed BCD tenths |
| `358009` | **TH3** (gas pipe) | signed BCD tenths |
| `358325` | **TH4** | signed BCD tenths |
| `358106` | **SH/SC** | signed BCD tenths |
| `318A01` | **Li** (LEV opening) | BCD integer (e.g. `0253`=253, `0628`=628) |
| `2D9B61` | **Save** (%) | `6464` = 100/100 |

**Mode / run-state** is carried in the opcode *suffix* of the `2581xx` / `3182xx` / `2D82xx` family,
not a payload field: cooling polls `258101` and `31822E`, heating polls `258102` and `31822F`,
stopped uses `318200`. The exact On/Off, FU-Sig (Cool ON / Heat ON / Stop) and Damper bits inside
`3182xx`'s `05 02 .. .. 01 FF` payload are not fully pinned yet — the byte at offset 3/4 flips with
mode (`0D` present when running) but the full bitmap is unverified. Other polled opcodes
(`258102`, `2D8207/08`, `318231`, `359006`, `359100`, `35910A`, `359129`, `359700`) are captured but
unmapped.

## 8n. Fresh-air unit (GUF) registration, set-request acknowledgement, MnetRouter timing (2026-10-13)

Observed on one G-50BA fw 3.33 controller with a GUF-100RD fresh-air unit and PUMY outdoor units.

### A GUF without a local remote registers as `FU` and goes silent

- A GUF with **no local remote** defaults to **interlock mode** and registers as `Model="FU"`.
  Until it is interlocked with a master indoor unit it is **dormant and silent on M-NET**: a raw
  `2103` poll to its address hangs about 60 s with no reply, while the outdoor unit's
  `RefSystemList` still lists it as `FU` (so the controller raises no alarm for it).
- **Interlocking it with an indoor unit through the controller wakes it up.** It then answers
  immediately, follows the master's mode and setpoint, and keeps answering when stopped.
- Removing the interlock sends it dormant again. **Clearing the OC's stored connection information
  (SW5-2 on the PURY/PUMY outdoor board) re-registers it as `FU` again**, so that alone does not
  convert it.
- After the installer fitted **local remotes** it answered, registered as `Model="IC"` in both the
  group list and `RefSystemList`, and its `2104` reply changed. This is consistent with
  "no remote ⇒ FU", but the remote was not tested in isolation.
- `2104` reply layout: `2184 <attr> FFFF <DA> 07 …`. The attribute byte read `0x89` while the unit
  was FU and `0x80` as IC (same as a working standalone GUF). The type signature (`2108` = `0D`)
  is ventilation in both cases.

### A set request is acknowledged whether or not it is applied

The controller answers `<Command>setResponse</Command>` with no `<ERROR>` even when the unit does
not apply the value, so **always read the value back**.

- `Mode="AUTO"` is acknowledged and ignored when `AutoModeSW="DISABLE"`. Verified with the unit off
  and with `Drive="ON"`: the mode was unchanged 30 s later. `AutoModeSW` is readable
  (`<Mnet Group="N" AutoModeSW="*"/>`) and is the quick check before trying AUTO.
- A set to a group whose unit is silent is acknowledged too (the stored defaults come back).
- After a **mode change on a running unit** the first read-back can still show the old mode for a
  few seconds, so re-read after 10–20 s before calling the write a failure.

### Changeover is not exposed as an XML attribute

`ChangeOver`, `ChangeoverMaster`, `MasterGroup`, `AutoChangeover`, `ModeLock` and `PriorityGroup`
all return `Unknown Attribute` on `<Mnet>`. The changeover setting exists in the controller's web
interface only.

### `CommandInterval` does not delay a single frame

`MnetCommandList CommandInterval` is the spacing between frames when several `MnetCommandRecord`
entries are sent in one request. With **one** record, a `2103` poll answered in 1.7 to 4.0 s for
values of 0, 400, 3000 and 8000 ms, so it has no effect there. The roughly 60 s hang on a silent
unit is the controller's own retry, not this interval.

## 8o. Bus reply strings, ping replies, mode writes and remote CHECK (2026-10-15..17)

Observed on one G-50BA fw 3.33 controller with PURY (heat-recovery) and PUMY loops of `F/P`
(PFFY) indoor units. Generic behaviour; the building-specific log lives with the installation.

### `MnetRouter` reply strings are not all "absent"

The text in `RcvData` distinguishes cases that matter for diagnosis. Capitalisation varies between
replies (`#NO ACK ERROR` and `#No Ack Error` both occur), so match case-insensitively.

| `RcvData` | Seen when | Read as |
|---|---|---|
| `#No Ack Error` | address with nothing on it (§8h); also a powered, addressed unit whose bus side was not answering | **nothing acknowledged the frame** — not proof the device is physically absent |
| `#No Response Error` | a known unit that had dropped off mid-day (`6607` raised at the same minute) | the unit was expected but did not answer |
| `#No Answer Error` | once each on two healthy units; an immediate retry succeeded | transient — retry before concluding anything |
| *(no reply, ~60 s hang)* | a registered device that is dormant or silent (§8n) | expected-but-silent; the controller's own retry |

The same unit moved between these states: `No Response` one day, `No Ack` the next with
28 V present on its M-NET terminals and its own remote working, then (after a power cycle)
**intermittent** — some opcodes answered, others `No Ack`, on consecutive reads. It became fully
reliable after a CN32 lockout on it was removed (§8l *Byte 8*); whether the two were related was
not isolated. Practical rule: **retry the same frame two or three times, and try a second opcode
(`197F00`, `397E00`) before declaring a unit off the bus.**

### `2103` ping replies

| Device | `2103` reply |
|---|---|
| Indoor unit | `2183 01 <DA>` — e.g. `2183010D` for DA 13 |
| Outdoor unit, BC controller, BS | `2183FF` |

A clean `2183…` is the cheapest "is it on the bus" check.

### An alarm `Recov*` stamp is not proof of recovery

A `6607` (no ACK) on an indoor unit received a recovery timestamp at 05:16 while the unit still did
not acknowledge any frame. Together with the scheduled-OFF artefact in §8m: confirm recovery on the
bus (`2103`) before closing an alarm on the strength of `Recov*`.

### A `Mode` write re-applies the mode's setpoint limits

Units holding `SetTemp="17"` in COOL came back with **`SetTemp="19"`** after a `setRequest` carrying
only `Mode="COOL"` — the mode write re-clamped the setpoint to the cool range. Send `SetTemp`
explicitly with every `Mode` write, and read both back.

### The local remote's CHECK shows the stored error, not necessarily a current one

On an MA remote, `CHECK` displayed an error code and address that were last season's (the sensor
had since been replaced); the unit's actual problem was the CN32 lockout, which stores no error
(`CHECK` shows only "RC" on a unit that never faulted). Cross-check a remote's error code against
the controller's `AlarmList` dates before acting on it.
