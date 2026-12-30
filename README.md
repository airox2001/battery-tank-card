# Battery Tank Card

[![Release](https://img.shields.io/github/v/release/airox2001/battery-tank-card)](https://github.com/airox2001/battery-tank-card/releases)
[![License: MIT](https://img.shields.io/github/license/airox2001/battery-tank-card)](LICENSE)

A Home Assistant card that shows the batteries of all your sensors as **tanks**, as a **list** or with their **discharge curve**,
in **four styles**: futuristic, industrial, sport and retro.

![Battery Tank Card, tank view, in its four styles](images/tanks.png)

*Italiano più sotto ⬇️*

## What it shows

- **One tank (or row) per battery**, filled to its %, green, amber or red by level
- For sensors that report the cell **voltage** (mV or V), the **% computed from the real voltage** with one discharge curve per battery type, so a sensor stuck at "100 %" cannot fool you
- The **% the sensor declares** next to the computed one, highlighted when the two differ by `diff` points or more
- Sensors that only report a **%** (or a low/medium/high state, or a battery `binary_sensor`) too, marked "% only" / "state only"
- The **full battery type** under every sensor, for example "AAA alcalina 1,5 V", "2× AAA alcalina 3 V", "CR2450 litio bottone 3 V", "AAA NiMH 1,2 V"
- A header with the **average**, the **lowest battery** and how many are low
- Optional **sections by zone** or by Home Assistant area
- Tap a battery (or press Enter / Space on it) to open the usual Home Assistant details of the sensor

One file, no dependencies, no requests to other servers. The card never sends commands to your devices.

## The three views

| `view` | What you see |
|---|---|
| `tanks` (default) | One tank per battery, filled to its %. Voltage, % and battery type under each tank (picture above). |
| `list` | One row per battery with icon, bar, mV and %. |
| `detail` | Like the list, plus the discharge curve of the battery type with the point where the battery is now (and the % the sensor declares as a dashed line). Sensors without voltage are shown as rows. |

![List view in the four styles](images/list.png)

![Detail view with the discharge curves, in the four styles](images/detail.png)

## The four styles

| `style` | Look |
|---|---|
| `futuristic` (default) | Neon glass tanks on dark blue |
| `industrial` | Riveted steel drums, brass, hazard stripes when low |
| `sport` | Slanted carbon fuel cells, racing red |
| `retro` | Cream enamel jars with chrome lids and an analog dial |

Every style works in all three views. On a phone the tanks wrap to fit:

<img src="images/phone.png" alt="Retro style, tank view, on a phone" width="320">

## Installation

The card is not in the HACS default catalog yet. Install it as a custom repository:

[![Open your Home Assistant instance and open this repository in HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=airox2001&repository=battery-tank-card&category=plugin)

- **Add from link:** click the button above (My Home Assistant), then *Download*.
- **HACS, custom repository:** HACS → ⋮ → *Custom repositories* → add `https://github.com/airox2001/battery-tank-card`, type *Dashboard* → open *Battery Tank Card* → *Download*.

**Manual:** copy `battery-tank-card.js` to `/config/www/` and add the resource `/local/battery-tank-card.js` (type *JavaScript module*) in Settings → Dashboards → Resources.

## Configuration

| Key | Default | Description |
|---|---|---|
| `entities` | – | List of batteries. Required unless `auto: true`. Each item is an entity id or an object (below). |
| `auto` | `false` | Also add the batteries found by the card: voltage sensors (unit `mV`/`V`, or `device_class: voltage`) between 0.5 and 4.5 V, **only** when the same device also has a battery sensor (`device_class: battery`, in % or a `binary_sensor`), or its model is a known battery model (IKEA, Aqara, SONOFF, SwitchBot Bot: they also get their cell type), or the voltage sensor itself has `device_class: battery`. Then battery % sensors (unit `%` **and** `device_class: battery`) of devices not already shown. A name or id never qualifies: a 3.3 V supply voltage such as `sensor.esp_vcc_voltage` is ignored. |
| `exclude` | `[]` | With `auto`: entity ids (or parts of them) to leave out. |
| `view` | `tanks` | `tanks`, `list` or `detail`. |
| `style` | `futuristic` | `futuristic`, `industrial`, `sport`, `retro`. |
| `lang` | `it` | `it` or `en`. |
| `name` | `Batterie` / `Batteries` | Card title. |
| `group` | `false` | `true` = sections with a title, by the item's `zone`, else the Home Assistant area of the entity or device, else "Altre"/"Other". |
| `sort` | `low` | `low` (lowest first), `name`, or anything else for the config order. |
| `low` | `20` | % at or below which a battery is "low" (red). Number 0-100, else the default. |
| `warn` | `50` | % at or below which a battery is "warning" (amber). Must be ≥ `low`, else max(`low`, 50). |
| `diff` | `20` | Difference (points) between computed and declared % that is highlighted. |
| `show_declared` | `true` | Show the % declared by the sensor (`battery`) next to the computed one. |

Entity item keys:

| Key | Description |
|---|---|
| `entity` | Required (`voltage` is accepted as an alias). A voltage sensor (`mV`, `V`, or `device_class: voltage` without unit: value > 100 = mV, else V), a battery % sensor (unit `%`, or no unit and `device_class: battery`), a `binary_sensor` with `device_class: battery` (on = low), or a sensor without unit whose state is `critical`/`empty`/`low`/`medium`/`high`/`full` (shown as "state only", also with `device_class: battery`). Anything else shows "Not a voltage nor a %". |
| `name` | Name under the tank. Default: friendly name without "voltage"/"battery". |
| `cell` | Battery type, used for the curve and the label: `aaa`, `aa`, `lr44`, `alkaline`, `aaa_nimh`, `aa_nimh`, `nimh`, `cr2032`, `cr2450`, `cr2477`, `cr1632`, `cr123a`, `cr2`, `lithium_aa`, `lithium_aaa`, `liion`. An unknown value is a configuration error. |
| `cells` | Cells in series (1-8, default 1): the `cell` curve is used at n × mV, the label says "2× …". Without `cell` the guessed curve (see `battery_type`) is read per cell, at mV ÷ `cells`. Not applied to a custom `curve`. |
| `battery_type` | Text under the name instead of the automatic one (e.g. `4× AA alcalina 6 V`). Without `cell` and `battery_type` the card writes "tipo da verificare" / "type to be checked" and, for a voltage, guesses the curve from the voltage per cell (< 2 V alkaline, > 3.3 V Li-ion, else lithium coin). |
| `battery_note` | Small note under the type. |
| `battery` | Battery % entity of the same device, shown as "sensore xx%": unit `%`, or `device_class: battery` without unit (a battery entity in V/mV is ignored). |
| `curve` | Custom curve `[[mV, %], …]` instead of the `cell` one. It is for the **whole pack**: write the mV as the sensor reports them, the curve is not multiplied by `cells`. At least 2 valid points, else a configuration error. |
| `zone` | Section title with `group: true`. |

### Examples

Tanks by zone, with the battery types:

```yaml
type: custom:battery-tank-card
view: tanks
style: retro
group: true
entities:
  - {entity: sensor.garage_door_voltage, cell: cr1632, zone: Garage}
  - {entity: sensor.attic_sensor_voltage, cell: aa_nimh, cells: 2, battery: sensor.attic_sensor_battery, zone: Attic}
  - {entity: sensor.desk_remote_voltage, cell: liion, battery_note: USB-C}
  - {entity: sensor.shed_lock_battery, battery_type: "3× AAA alcalina 4,5 V"}
```

The card is set up in YAML. In a dashboard: Add card → Manual, then paste one of these.

Let the card find the batteries by itself:

```yaml
type: custom:battery-tank-card
auto: true
exclude:
  - sensor.test_device
view: list
style: futuristic
lang: en
```

Discharge curves for a few chosen batteries, lowest first:

```yaml
type: custom:battery-tank-card
view: detail
style: industrial
lang: en
sort: low
low: 15
warn: 40
entities:
  - {entity: sensor.garage_door_voltage, cell: cr1632}
  - {entity: sensor.studio_window_voltage, cell: aa}
  - {entity: sensor.gate_keypad_voltage, cell: cr123a}
```

If you pick the card from the card list instead, it starts with `auto: true`.

## Discharge curves

One curve per battery type, for one cell, the same in every view. A pack of n cells in series uses n × mV (a custom `curve` is already for the whole pack). Values between points are interpolated.

| Battery type (`cell`) | mV → % |
|---|---|
| Alkaline (`aaa`, `aa`, `lr44`, `alkaline`) | 1600→100, 1550→96, 1500→90, 1450→80, 1400→68, 1350→55, 1300→43, 1250→31, 1200→21, 1150→12, 1100→6, 1000→0 |
| NiMH (`aaa_nimh`, `aa_nimh`, `nimh`) | 1400→100, 1350→92, 1300→78, 1260→62, 1230→48, 1200→36, 1170→24, 1130→12, 1100→6, 1000→0 |
| Lithium coin, label "litio bottone" / "lithium coin" (`cr2032`, `cr2450`, `cr2477`, `cr1632`) | 3000→100, 2950→96, 2900→88, 2850→76, 2800→62, 2750→47, 2700→33, 2650→22, 2600→13, 2550→6, 2500→0 |
| Lithium CR123A / CR2, label "CR123A litio 3 V" (`cr123a`, `cr2`) | 3000→100, 2950→92, 2900→82, 2850→70, 2800→57, 2700→35, 2600→18, 2500→8, 2400→0 |
| Lithium AA/AAA (`lithium_aa`, `lithium_aaa`) | 1800→100, 1750→92, 1700→80, 1650→62, 1600→42, 1550→25, 1500→14, 1400→5, 1200→0 |
| Li-ion (`liion`) | 4200→100, 4100→90, 4000→80, 3900→68, 3800→55, 3700→40, 3600→24, 3500→12, 3400→5, 3300→0 |

Examples: AAA NiMH at 1300 mV ≈ 78 %; 2× AAA alkaline at 2948 mV (1474 mV per cell) ≈ 85 %.
The curves are for light loads, as battery-powered sensors work; NiMH is read at its resting voltage (flat around 1.2-1.25 V).


## Good to know

- If an entity in `entities` does not exist (a typo, or a renamed sensor), its tank says *Entity not found: sensor.xxx*
  (*Entità non trovata* in Italian) and shows the battery by itself as soon as the entity appears.
- A voltage sensor that is `unknown` or `unavailable` is shown as "waiting for data", never as 0 %.
- With `auto: true` a name containing "battery" is never enough: the card checks the unit and the `device_class`,
  so a 3.0 V `sensor.x_battery_voltage` is read as a voltage, never as 3 %.
- The labels are in Italian by default; `lang: en` switches them to English.
- The fonts (Orbitron, Rajdhani and Righteous) are built into the card: it works offline, see [Fonts](#fonts).

---

## Italiano

Scheda per Home Assistant che mostra le batterie di tutti i sensori come **serbatoi**, come **elenco** o con la **curva di scarica**,
in **quattro stili**: futuristico, industriale, sport e retrò.

**Cosa mostra**

- Un **serbatoio (o una riga) per batteria**, riempito alla sua %, verde, ambra o rosso
- Per i sensori che danno la **tensione** della cella (mV o V), la **% calcolata dalla tensione vera** con una curva di scarica per tipo di batteria: un sensore fermo a "100 %" non inganna più
- La **% dichiarata dal sensore** accanto a quella calcolata, evidenziata quando differiscono di `diff` punti o più
- Anche i sensori che danno solo la **%** (o uno stato basso/medio/alto), segnati "solo %" / "solo stato"
- Il **tipo di batteria** completo sotto ogni sensore, per esempio "AAA alcalina 1,5 V" o "CR2450 litio bottone 3 V"
- Toccando una batteria si aprono i dettagli di Home Assistant; la scheda non manda mai comandi ai dispositivi

**Viste:** `view: tanks` (serbatoi, predefinita), `list` (elenco), `detail` (elenco con curva di scarica).
**Stili:** `style: futuristic` (predefinito), `industrial`, `sport`, `retro`.

**Installazione:** la scheda non è ancora nel catalogo HACS. Usa il pulsante *Add from link* qui sopra, oppure
HACS → ⋮ → *Custom repositories* (archivi personalizzati) → `https://github.com/airox2001/battery-tank-card`, tipo *Dashboard* → *Scarica*.
A mano: copia `battery-tank-card.js` in `/config/www/` e aggiungi la risorsa `/local/battery-tank-card.js` (modulo JavaScript).

**Configurazione:** nella dashboard Aggiungi scheda → Manuale, poi incolla:

```yaml
type: custom:battery-tank-card
auto: true          # trova da sola le batterie
view: tanks         # tanks, list, detail
style: retro        # futuristic, industrial, sport, retro
group: true         # sezioni per zona / area
```

Oppure elenca i sensori con `entities` (con `cell` per il tipo di batteria, per esempio `cr2032`, `aa`, `aaa_nimh`);
tutte le opzioni sono nella tabella *Configuration* qui sopra. Le scritte sono in italiano; con `lang: en` diventano in inglese.
Se un'entità non esiste la scheda scrive *Entità non trovata: sensor.xxx* e torna normale da sola quando l'entità c'è.

## Fonts

Orbitron, Rajdhani and Righteous are embedded in the file (woff2, latin subset), so the card works fully offline:
it makes no request to Google Fonts or any other server. System fonts are used as fallback.
The fonts are licensed under the SIL Open Font License 1.1 (see [`OFL.txt`](OFL.txt)).

## License

MIT for the code (see [`LICENSE`](LICENSE)), SIL Open Font License 1.1 for the fonts (see [`OFL.txt`](OFL.txt)).
