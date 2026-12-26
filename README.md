# SE-W707-weather-fix

Bring live weather back to the **Sony Ericsson W707 “Alicia”** prototype. The phone's original **Weather info** menu lets you choose a city, and the outer displays show current conditions, highs, lows and the three-day forecast with their original animations.

**Tested on a real W707 prototype running firmware R1AA071.** No firmware patch, phone-side installation or DNS change is required. Other firmware builds have not been verified.

## How it works

The W707 still requests weather from `sonyericsson.accu-weather.com`. This small Python server acts as the phone's HTTP proxy and answers the original requests directly.

```text
W707 over cellular data
  │  HTTP
  ▼
weather.py on a VPS
  ├─ location-select.asp   → country and city lists from the built-in catalog
  └─ forecast-data.asp     → HTTPS request to Open-Meteo → W707 weather XML
```

The server translates weather conditions into the phone's icon codes and sends four days of data, as expected by the firmware. The phone handles temperature conversion, layout and animation. Forecasts are cached in memory for 15 minutes per location.

## Quick start

You'll need a working cellular Internet account on the phone and a VPS reachable over IPv4 with **Python 3.10 or newer** installed. The server uses only the Python standard library. The default Open-Meteo endpoint requires no API key for non-commercial use.

### 1. Start the server

Copy [weather.py](weather.py) to the VPS. This is the only file needed at runtime.

**Restrict access before starting.** The server is single-threaded and has no authentication. Limit inbound TCP port 8080 to your cellular connection's public IP where possible, but keep in mind that mobile networks may share or rotate that address. Allow outbound DNS and HTTPS. Keep your home router's ports closed.

Run this on the VPS as an unprivileged user.

```sh
python3 -B weather.py --bind 0.0.0.0 --port 8080 -v
```

Leave it running. In another terminal on the VPS, check the proxy.

```sh
curl --noproxy "" -x http://127.0.0.1:8080 http://sonyericsson.accu-weather.com/w707
```

Expect `W707 OK - absolute form`. This checks the proxy without contacting the weather provider. For local testing, omit `--bind` to listen only on `127.0.0.1`.

### 2. Configure the phone

Open **Settings → Connectivity → Internet settings → Connect using**. Create a separate PS data account using the same APN and authentication as your working Internet account. Under **Options → Edit → Proxy settings**, enable the proxy and edit **Proxy servers → HTTP**. Menu labels may vary.

| Setting | Value |
| --- | --- |
| Account name | W707 Weather |
| APN and carrier credentials | Copy from your working Internet account |
| HTTP proxy address | Public IPv4 address or domain of the VPS, digits and dots only |
| HTTP proxy port | `8080` or the port selected with `--port` |
| Proxy username and password | Leave blank |

Save and select the account. If the phone offers a separate Java Internet profile, select the same account there. The server address `0.0.0.0` means listen on all IPv4 interfaces. Enter the VPS public IP (or domain) on the phone.

### 3. Choose a city

1. Open **Settings → Weather info → Location**.
2. Select a region, country and city. Try **Europe → Hungary → Pécs** or **Europe → Russia → Yoshkar-Ola**.
3. Request an update if one does not start automatically. Check the outer display for the city, update time and temperatures.

The region names are built into the handset. Choosing a region triggers the first server request. A successful selection normally produces two `location-select.asp` requests followed by one `forecast-data.asp` request, all with HTTP status 200.

**Use your original Internet account for normal browsing.** The weather proxy rejects unrelated destinations. Switching back may also stop automatic weather updates.

## Troubleshooting

With the weather account selected, open `http://sonyericsson.accu-weather.com/w707` in the phone's built-in browser. Look for a fresh `W707 browser check` in the server log. This tests the phone-to-server connection separately from XML parsing.

| Symptom | What to check |
| --- | --- |
| Only the startup message appears | Check the VPS address, proxy port, firewall and current cellular egress IP. A successful local curl test alone does not establish phone connectivity. |
| Browser check works, Weather stays silent | Check the Java Internet profile. Weather is an embedded Java application and may use a different account. |
| Country or city list fails | These lists are served locally. Check the requested region and country with `-v`. |
| HTTP 400 | Reselect the location. A required parameter may be missing or the stored city ID may be unknown. |
| HTTP 403 | Check the destination host and request path. Other apps using the proxy can also trigger this response. |
| HTTP 502 | Check DNS, HTTPS access to Open-Meteo and the upstream error in the log. |
| HTTP 200 but the screen does not update | Use `-vv` to inspect the XML. A successful socket write does not confirm the phone parsed the response. |

Use `-v` for connection timing, request details and cache activity. Use `-vv` to include the full response XML. The cellular HTTP connection is unencrypted. Review logs for location and device information before sharing them.

## City catalog

The catalog covers **1,444 distinct places across 244 country and territory codes** in all ten handset regions. It includes national capitals, administrative seats and major cities. Look under Central America for the Caribbean and Middle East for Turkey. Cairo appears under both Africa and Middle East.

To add a city, insert a row in `CITIES` in [weather.py](weather.py), keeping cities alphabetical within each country.

The fields are region, country code, country label, local city ID, city name, latitude and longitude. Choose a unique three-character uppercase alphanumeric ID within the country. The phone stores the combined ID. Keep existing IDs stable and avoid pipes in names. Restart the server after editing.

## Credits and licensing

- Place names and coordinates were adapted from [GeoNames](https://www.geonames.org/export/) under CC BY, primarily via [geonamescache](https://pypi.org/project/geonamescache/3.0.2/). Some spellings, coordinates and regional groupings were adjusted for the handset.
- Weather data is provided by [Open-Meteo](https://open-meteo.com/) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The [free API terms](https://open-meteo.com/en/terms) limit the service to non-commercial use.

This independent preservation project is unaffiliated with Sony Ericsson, Sony, Ericsson and AccuWeather. The server uses the widgets already installed on the handset. No proprietary firmware or graphics are required on the server.
