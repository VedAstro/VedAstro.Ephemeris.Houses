# 🏠 House Cusps & Chart Angles · VedAstro Ephemeris

![Wheel showing the 12 Placidus house cusps for the London example](./docs/example.png)

Build an astrology chart wheel. Calculate house cusps, the ascendant, and midheaven, and compare house systems.

**[Try the API builder ↗](https://vedastro.org/Swiss-Ephemeris-House-Cusps-Ascendant-Midheaven-Free-API-Builder.html)** · [Pick a scenario](#-pick-a-scenario) · [Run an example](#-run-an-example) · [Read a result](#-read-a-result)

## How does a birth time set the angles of a chart?

The ascendant is the point of the ecliptic rising on the eastern horizon. The midheaven is defined by the local meridian. An astrology chart uses these angles as landmarks and a selected house system to divide the chart into houses. [Swiss Ephemeris house systems and chart angles](https://www.astro.com/swisseph/swephprg.htm#house-cusp-calculation).

### Comparing house systems

Hold the instant and birthplace fixed while changing the house system. Draw the returned cusps in house order and mark the ascendant and midheaven separately. This lets a chart reader see which boundaries depend on the house convention. At high latitudes, check that the chosen system is defined before drawing its wheel.

For a production integration, see [API pricing and key purchase options](https://vedastro.org/Developer-API-Pricing.html).

## 🚀 Run an example

Clone this repo, then run either set of commands from its root. The examples use the official SDKs and work on the public free tier. Pick any scenario name from the list below.

**Python 3.10+** · Activate a virtual environment before installing.

```sh
python -m pip install -r requirements.txt
python run.py london-placidus
```

**Node.js 22+**

```sh
npm ci
node run.cjs london-placidus
```

The same scenarios also run in [Java, Go, Dart, and PHP](#-more-sdks).

## 🎯 Pick a scenario

1. **What are the house cusps for a London chart?**
   Run `london-placidus`. Read the 12 cusps in order and the ascendant in angles.

2. **How does the same chart look with Whole Sign houses?**
   Run `london-whole-sign`. Compare its cusps with the Placidus example.

3. **How quickly are the London chart angles changing?**
   Run `moving-angles`. Use the cusp and angle speeds in degrees per day.

4. **How does the same instant look in New York?**
   Run `new-york-cusps`. Compare cusps and angles with the London chart.

5. **How does the chart look with equal-size houses?**
   Run `london-equal`. Compare the spacing of the cusps with the Placidus result.

Edit the inputs and output fields in [scenarios.json](./scenarios.json) to make a scenario your own. A trailing `Z` in a timestamp means UTC.

## 📊 Read a result

**What are the house cusps for a London chart?**

Read the 12 cusps in order and the ascendant in angles. Here is a shortened result from the live API. Decimals are rounded for readability.

```json
{
  "houseSystem": "Placidus",
  "angles": {
    "ascendantDegrees": 24.27143518,
    "midheavenDegrees": 279.61245615
  }
}
```

<details>
<summary>See the inputs for this request</summary>

The SDK calls `EphemerisHouses` with these inputs.

```json
{
  "time": "2000-01-01T12:00:00Z",
  "latitude": 51.48,
  "longitude": 0,
  "houseSystem": "Placidus",
  "includeSpeeds": false
}
```

</details>

## 🧰 More SDKs

<details>
<summary>Java</summary>

Use JDK 21 and Git. Set `JAVA_HOME` to your JDK. On Windows, enter `.sdk-java`, run `.\mvnw.cmd -DskipTests package`, then return to the example directory for the `java` command.

```sh
git clone https://github.com/VedAstro/VedAstro.Java.git .sdk-java
git -C .sdk-java checkout --detach ecc37ecdf4f4ecfe9f05a39e83f929fea062ca5d
(cd .sdk-java && ./mvnw -DskipTests package)
java --class-path .sdk-java/target/vedastro-1.0.0.jar Run.java london-placidus
```

</details>

<details>
<summary>Go</summary>

Use Go 1.26 or later.

```sh
go mod download
go run . london-placidus
```

</details>

<details>
<summary>Dart</summary>

Use Dart 3 and Git.

```sh
dart pub get
dart run run.dart london-placidus
```

</details>

<details>
<summary>PHP</summary>

Use PHP 8.1 or later with the OpenSSL extension enabled and Git.

```sh
git clone https://github.com/VedAstro/VedAstro.PHP.git .sdk-php
git -C .sdk-php checkout --detach 03a0ae047fdf0038aae6c9b1385970cabccc7ee1
php run.php london-placidus
```

</details>

If you hit the free-tier limit while trying several examples, wait a minute and run the next one.

[Browse all Ephemeris repos from the Python index](https://github.com/VedAstro/VedAstro.Ephemeris.Python) · [Node.js index](https://github.com/VedAstro/VedAstro.Ephemeris.NodeJS) · [MIT license](./LICENSE)
