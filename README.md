# VedAstro Ephemeris · House Cusps & Chart Angles

Calculate the ascendant, midheaven, vertex, and house cusps in Placidus, Whole Sign, and other systems. Each example uses an official VedAstro SDK and runs on the public API free tier.

[Open the API builder](https://vedastro.org/Swiss-Ephemeris-House-Cusps-Ascendant-Midheaven-Free-API-Builder.html) · [Python index](https://github.com/VedAstro/VedAstro.Ephemeris.Python) · [Node.js index](https://github.com/VedAstro/VedAstro.Ephemeris.NodeJS)

## Pick a scenario

| Scenario | What it answers | What to read |
| --- | --- | --- |
| `london-placidus` | What are the house cusps for a London chart? | Read the 12 cusps in order and the ascendant in angles. |
| `london-whole-sign` | How does the same chart look with Whole Sign houses? | Compare its cusps with the Placidus example. |
| `moving-angles` | How quickly are the London chart angles changing? | Use the cusp and angle speeds in degrees per day. |

For the first scenario, the SDK calls `EphemerisHouses` with the following parameters. Edit [scenarios.json](scenarios.json) to try your own inputs. Times with a trailing `Z` are in UTC.

```json
{
  "time": "2000-01-01T12:00:00Z",
  "latitude": 51.48,
  "longitude": 0,
  "houseSystem": "Placidus",
  "includeSpeeds": false
}
```

## Run it with an SDK

Run the commands from this repository. Replace `london-placidus` with any scenario name from the table. The scripts print the relevant fields from the response.

### Python

Use Python 3.10 or later. Activate a virtual environment before installing.

```sh
python -m pip install -r requirements.txt
python run.py london-placidus
```

### Node.js

Use Node.js 22 or later.

```sh
npm ci
node run.cjs london-placidus
```

### Java

Use JDK 21 and Git. Set `JAVA_HOME` to your JDK. On Windows, enter `.sdk-java`, run `.\mvnw.cmd -DskipTests package`, then return to the example directory for the `java` command.

```sh
git clone https://github.com/VedAstro/VedAstro.Java.git .sdk-java
git -C .sdk-java checkout --detach ecc37ecdf4f4ecfe9f05a39e83f929fea062ca5d
(cd .sdk-java && ./mvnw -DskipTests package)
java --class-path .sdk-java/target/vedastro-1.0.0.jar Run.java london-placidus
```

### Go

Use Go 1.26 or later.

```sh
go mod download
go run . london-placidus
```

### Dart

Use Dart 3 and Git.

```sh
dart pub get
dart run run.dart london-placidus
```

### PHP

Use PHP 8.1 or later with the OpenSSL extension enabled and Git.

```sh
git clone https://github.com/VedAstro/VedAstro.PHP.git .sdk-php
git -C .sdk-php checkout --detach 03a0ae047fdf0038aae6c9b1385970cabccc7ee1
php run.php london-placidus
```

When running many scenarios on the free tier, pause if the API reports HTTP 429.
