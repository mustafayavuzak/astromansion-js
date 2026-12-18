# Changelog

## 0.1.0-alpha.14

- `ChartStyleShow` gains `outer_angles`, `true` by default. A synastry
  wheel numbers the first person's angles ASC1, DSC1, MC1 and IC1, and
  draws the second person's Ascendant and Midheaven as ASC2 and MC2 beside
  them when the second birth has a known time. A style can leave the
  second person's two out alone. The heading writes one numbered line for
  each person, with the Sun and, at a known time, the Ascendant.

- `ChartRenderOptions` gains `subject`, the line under the title that names
  whose chart it is, such as a person's name and birthplace, in place of
  the Ascendant's line. Transits, the solar, lunar and Saturn returns,
  progressions and solar arcs read it. Other kinds keep their own line.

- `ChartStyleShow` gains four parts drawn only when set `true`, so a wheel
  that names none of them draws as before. `aspect_glyphs` puts each major
  aspect's symbol on its line. `axis_badges` runs each angle's line across
  the signs to a badge outside that names it, a synastry's ASC2 and MC2
  too. `stacked_degrees` writes each body's degree as a column of its
  degree, its sign and its minute. `outer_ring_outside` gives the second
  chart of a synastry or transits wheel its own band outside the signs.

- `ChartStylePreset` gains `professional`.

## 0.1.0-alpha.13

- `ChartStyleShow` gains `vertex` and `fortune`, both `true` by default. On
  a chart cast at a known time the wheel names the Vertex and the Part of
  Fortune beside the angles, each with its degree, and a style can leave
  either out alone. `angle_labels` switches ASC, DSC, MC and IC, and with
  it off the two names go too.

- A wheel whose bodies the request does not choose draws Chiron and leaves
  out the Mean Node, which stood a degree or two beside the True Node. The
  data, the tables and the CSV keep the Mean Node. `sign` answers Chiron on
  every plan.

- `renderPng`, and `renderChart` with a PNG, draw at 192 dots per inch
  unless the request names a `resolution`, twice the drawing's own size.
  `width` still sets the size in pixels.

- `renderAstrocartography` takes a `style` (`AcgMapStyle`, with
  `AcgMapColors`, `AcgMapShow`, `AcgMapSizes` and the `AxisLabel` axes the
  lines are drawn at) and `bodies`, at most 10 added beside the ten
  planets under the plan's rule.

- The generator reads `minProperties` and `maxProperties`, which limit
  how many entries an object holds, and writes them in the member's doc
  comment, as `colors.bodies` holds at most 20.

## 0.1.0-alpha.12

- `renderChart`, `renderSvg` and `renderPng` type their `options`, which
  were any JSON object. `ChartRenderOptions`, `SvgOptions` and `PngOptions`
  name every option, and `style` is `ChartStyle`: each colour, ring, size,
  line and drawn part the Chart Designer sets, such as
  `style.colors.axis_lines`, with what it draws in the editor's hint. The
  API's schema publishes them, and the generator writes them from it.
  `RenderSvgRequest` and `RenderPngRequest` are the two methods' bodies.

- An options object built before the call now has to keep its words as
  the types name them. One declared as `const options = { theme: "dark" }`
  holds a `string` where `Theme` is asked. Declare it with its type, as
  `const options: ChartRenderOptions = { theme: "dark" }`, or with
  `as const`.

- The generator reads `propertyNames`, which limits an object's member
  names, and writes such an object as a `Partial` record keyed by the
  names' type, as `lines.aspects` is keyed by `Aspect`.

- `AspectRow` carries `approximate`, which marks an aspect of the Moon on
  a birth day sent without a time.

## 0.1.0-alpha.11

- A technique's answer carries notes beside its result. `defaults` names
  each option the request left out and the value the technique chose, and
  `birth_clock` (with `partner_clock` for a second chart) notes a birth time
  the clocks showed twice, with the offset the answer read and the other
  one. `TechniqueEnvelope` and `NatalResponse` type them as `BirthClockNote`.
  The methods still return the result as `data`, and the notes stay in
  `raw`. The generator now recognises the wrapper by the fields it requires,
  `technique` and `result`, so the notes never stop it opening the wrapper.

- A technique whose answer the birth time decides, such as `transits`,
  `progression`, `vedicChart` or `synastry`, rejects a birth without a time
  with a `ValidationError` whose `errorCode` is `time_required`, rather than
  reading it at noon. `chart` and `bodies` read such a birth at local noon,
  leave out the axes and the Arabic lots, give every body a `null` house and
  say `time_known: false`. Naming `arabic_lots` or an axis there without a
  time is refused the same way.

- `renderSharecard` without a `type` draws the synastry card when it is
  given a partner and the natal card when it is not. The API's own default
  is now the natal card, and a one-chart call used to send `synastry` and be
  refused.

- `SignResponse.sign` may be `null`. A body that changed sign on a birth day
  sent without a time has no single sign, and `day_signs` and `change` name
  both and the minute it moved.

- Every date an answer writes `DD-MM-YYYY` also comes `YYYY-MM-DD`, in a
  field of the same name with `_iso` added. `MoonPhaseQueryEvent` and
  `SaturnReturnResponse` name their `timezone`, `UTC` unless said otherwise.
  A birth date runs to the year 2999.

- A request without a key to an endpoint that needs one is answered 401, an
  `AuthenticationError`, where it was 403. The schema marks the operations
  open without a key.

- The catalog lists each fixed star once. Fifteen stars filed under two
  spellings, such as `El Nath` and `Elnath`, were two rows, so the category
  resolves 891 targets where it said 906, and either spelling still finds
  the star. `arabic_lots` holds all 38 lots. `Lot of Eros` and
  `Lot of Nemesis` had dropped out because a minor planet publishes their
  bare names.

- The README no longer says `asteroids` holds twenty-eight thousand bodies.
  It holds 165, the MansionSQL `asteroids` table answers, and `fixed_stars`
  is the table too large for one chart. That refusal is an
  `AstroMansionError` with `errorCode` `query_too_wide`, not a
  `ValidationError`.

## 0.1.0-alpha.10

- `renderAstrocartography` takes `format`. Left out or `"svg"`, the map is
  the self-contained SVG, and `"png"` gives a PNG twice its size. The API now
  draws the map as the AstroMansion site draws it, 800 by 443 pixels, each
  planet's line named at its end and the site's key under the map, without
  the former title and table of line meanings.

- `lunarCalendar` reads a month's lunar calendar, each day with its lunar
  day, phase, illumination and events, generated from the API's schema like
  the other methods. It takes `year`, `month` and `lang`. The endpoint table
  counts 80 operations, and the README says so in place of the stale 69.

- `exportReport` takes `theme`, `"light"` or `"dark"`, the report's palette.

- The birth's fields (`date`, `time`, `lat`, `lon`, `timezone` and
  `houses`) carry the API's own descriptions, and `searchPlaces` says a
  search never counts toward the month's calculations.

## 0.1.0-alpha.9

- A retry never waits in silence. Before each wait a server's answer asked
  for, such as a rate limit's, the client writes a warning with
  `console.warn`, naming the status, the wait and the retry it comes before.
  A visitor and the Free plan may send 3 requests a minute, so the fourth
  waited up to 8 seconds a retry with nothing said.

- `NatalResponse` has `time_known`. The API's natal answer for a birth
  without a time says `false` and leaves out the Ascendant, the Midheaven,
  the houses and the aspects to the two angles, which only the time decides.
  It used to give the noon chart's angles as if they were the person's. The
  answer check now requires `time_known`, which the API sends in every
  natal answer.

## 0.1.0-alpha.8

- The package says what it covers where npm searches. The description
  names natal charts, transits, synastry, Vedic charts and astrocartography
  from NASA JPL ephemerides, and the keywords name the techniques and terms
  people search for, such as `birth-chart`, `horoscope`, `vedic-astrology`,
  `astrocartography` and `typescript`. The code is the same as
  0.1.0-alpha.7.

## 0.1.0-alpha.7

- Nine techniques the API published since 0.1.0-alpha.6 have methods,
  generated from its schema like the others: `agePoint`, `decennials`,
  `fixedStars`, `greatConjunctions`, `ingresses`, `lots`,
  `primaryDirections`, `temperament` and `venusStar`. The endpoint
  table counts 79 operations.

- `saturnReturn` takes `options.returns`, how many returns to follow, from
  1 to 4. Each row is one crossing with its `pass`, `jd` and `lon`, so a
  retrograde return lists all three of its crossings.

- `transitHits` times the five major aspects when `aspects` is left out, in
  place of the conjunction alone. Aspect names are read in any letter case,
  a minor aspect is refused by name, and `pass` counts the perfections at
  each point of the zodiac apart, so a sextile from either side starts at 1.

- The API's answers changed where the astrology did, and the client is
  unchanged. An aspect's orb narrows with its kind, in a chart and in a
  composite. Six lots follow Paulus, al-Biruni and Bonatti, the Lot of Death
  from the eighth cusp. Antiscia report contra-antiscia too, declinations
  leave out pairs that are one point, and a divisional chart holds the lagna,
  Rahu and Ketu. An ingress names the `utc_offset` of its local time, the
  firdaria's periods open on the local birthday, and `sign` types the Sun's
  and the Moon's motion as `false`.

- A birth time its named zone's clocks skipped, such as 01:30 in London on
  28 March 2021, is refused with a 422 that says so. Send the UTC offset in
  hours as `timezone` to cast it on purpose.

## 0.1.0-alpha.6

- `sign` wraps `POST /v1/sign`: one body's sign at a birth, its degree, house
  and motion, and the signs it held that day, typed as `SignRequest` and
  `SignResponse`. It is generated from the API's schema like the others, so
  the client and the module shortcut have it, and the endpoint table counts
  70 operations.

- `renderChart` documents the zodiac a chart of one moment is drawn in:
  `zodiac` (`tropical`, `sidereal` or `draconic`) and a sidereal chart's
  `ayanamsa`, both under `options`. The client passes them as it passes every
  option, so no code changed.

- `natal` answers every major aspect between the planets, the Ascendant and
  the Midheaven that holds within its pair's orb, tightest first. It listed
  only the planets' aspects under one degree before. The client is unchanged.

## 0.1.0-alpha.5

- MansionSQL opens with Basic. `query` needs the API's own `query` scope,
  which Basic, Pro and Enterprise grant, in place of the `advanced` scope of
  Pro and Enterprise. The client itself is unchanged.

## 0.1.0-alpha.4

- Centre watermark switches follow the API across natal, paired wheels and
  PDF reports. Styled SVG and PNG examples also show transparent surroundings.

- `renderChart` draws ten chart kinds as SVG or PNG, with the API's
  optional style. The client and the module shortcut return bytes or write
  the document to `output`. Its body is the generated `ChartRenderRequest`
  type. Examples cover styled SVG and PNG requests.

- Saturn-return wheels accept cycles 1 through 3. Custom Keplerian bodies
  follow the actual chart moment, including composite midpoints.

- The README has a section on `planetarySystem`. It shows the three answers
  every satellite carries, the frame with its pole, and the options that
  narrow the answer.

- The satellite answer's new fields are typed and checked. `FramePole` types
  the `pole` the planet-centred frame's equator is built on.
  `SatelliteGeocentric` adds the optional `longitude`, `latitude` and
  `position_icrf_km`, and `SystemTime` adds `offset_seconds`, `utc` and
  `local`.

- The planet-centred frame is the planet's equator on its IAU 2015 pole at
  J2000.0. Its `frame_id` reads `jupiter_equator_iau2015_j2000_fixed` where it
  read `jupiter_equatorial_inertial`, and likewise for the other five
  systems. Neptune's pole moved by 0.51 degrees, Mars's and Jupiter's by one
  or two arcseconds, and the other three did not move.

- `renderChart` and `renderPng` describe the API's headings as they now are.
  Every heading names the drawn frame's Ascendant sign and degree, and
  `options.lang` picks `en` or `tr` for it.

## 0.1.0-alpha.3

- `planetarySystem` calculates a planet's satellites for a birth, in three
  frames at once. It is the API's new operation, so the client has 68
  methods. Its body is sent as given, as in
  `client.planetarySystem({ birth, parent: "jupiter" })`, and it needs a plan
  with extended bodies.
- Its answer is typed and checked like every other typed answer. A satellite
  kernel's coverage reads as pairs of Julian days, typed as
  `readonly [number, number]`.

## 0.1.0-alpha.2

- The four custom body methods answer with typed results, as the API's
  schema now describes them. `saveCustomBody` answers with the placement and
  whether it was saved, and `chartWithCustomBody` with the placement.
  `customBodies` answers with the count and the saved bodies, and
  `deleteCustomBody` with whether the body was deleted. Each answer is
  checked against its shape before it is returned, like every other typed
  answer. The answers themselves did not change.

## 0.1.0-alpha.1

- The package is the JavaScript twin of the Python SDK 0.3.2. It has the
  same methods under the same names, written in camelCase, and the same
  arguments, answers, and errors. Python's `render_png` is `renderPng` here,
  and `search_places` is `searchPlaces`.
- Every one of the API's 67 operations has a method, generated from the API's
  schema. A chart method takes the birth fields flat, as
  `client.natal({ date, lat, lon })`, nests them under `birth`, and checks
  them before anything is sent. A two-person method takes the two charts as
  `client.synastry(birth, partner)`. `options` and `output` stand beside the
  fields or come in a second object.
- A JSON answer is a `Result`. Its fields read directly, as
  `chart.summary.Sun.sign`, and `data`, `raw`, `technique`, `result`, and
  `toDict()` read as in Python. A `{technique, result}` wrapper is opened by
  its exact shape. Each answer is checked against the shape the API publishes,
  and one outside it rejects with the code `unexpected_answer`.
- Every document method takes `output` and writes the file on Node.js, Bun,
  and Deno. Where the runtime has no file system, `output` is refused before
  the request is sent.
- `bodies()` walks the catalog's pages, stops a walk too large to start by
  accident, and reports its progress through `onPage`.
- `renderSharecard()` is written by hand, as in Python, so the two charts stay
  two arguments while `partner` is optional.
- Module-level shortcuts: every endpoint is a function of the package,
  together with `setApiKey()`, `reset()`, `defaultClient()`, `request()`, and
  `bodies()`. The key is read from the `apiKey` option, then `setApiKey()`,
  then `ASTROMANSION_API_KEY`.
- `ErrorPolicy` and `VERSION` are exported, as Python exports `ErrorPolicy`
  and `__version__`. `timeout` counts seconds, as in Python.
- The README, `EXAMPLES.md`, and `examples/natal_chart.ts` follow the Python
  SDK's, section by section.

## 0.1.0-alpha.0

- The first release, which claimed the name on npm: the client, its
  transport, its retries, its errors, and `request()` for any published path.
