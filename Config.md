## Introduction

The whole config system is based in TOML, to make it more accessible for people.
In the beginning it didn't have the save and load system, so for manual editing TOML was better.

This is also why wayweather depends on [tombl](https://github.com/snyball/tombl) because reading toml files manually would be a pain.

## Config System

The config system is most simple when show from the `make_conf` function.

```bash
make_conf() {
  # Create default configuration file
  CONF_PATH="$HOME/.config/wayweather/"
  CONF_FILE="config.toml"

  mkdir -p "$CONF_PATH"
  touch "$CONF_PATH$CONF_FILE"
  echo '# WayWeather config
# ip_loc enables/disables autolocation through ip address
# latitide, longitude, city and country must be set when ip_loc is false
# units can be either "imp" or "met" (imperial and metric)

[wayweather]
ip_loc = true
latitude = 0
longitude = 0
city = ""
country = ""
units = "met"' >"$CONF_PATH$CONF_FILE"
}
```

The default config sets IP Location to true, meaning the IP Location is on. Other values are empty, units are not and the default is metric.

Latitude and Longitude are floating point numbers with two decimal places, so it uses the decimal degrees.
City and Country are just Visual elements, as it is much nicer to use names to places.

Reading the config is just checking if `ip_loc` is true or not and getting values based on that.

```bash
  eval "$(tombl -e config=wayweather "$CONF_PATH")"
  if [ "${config[ip_loc]}" = "true" ]; then
    LOC=$(curl http://ip-api.com/json?fields=lat,lon,city,country -s | jq -c)
    CONF=(
      ["LAT"]="$(echo "$LOC" | jq -r '.lat' | awk '{printf "%.2f",$1}')"
      ["LONG"]="$(echo "$LOC" | jq -r '.lon' | awk '{printf "%.2f",$1}')"
      ["CITY"]="$(echo "$LOC" | jq -r '.city')"
      ["COUNTRY"]="$(echo "$LOC" | jq -r '.country')"
      ["UNITS"]="${config[units]}"
    )
  else
    CONF=(
      ["LAT"]="${config[latitude]}"
      ["LONG"]="${config[longitude]}"
      ["CITY"]="${config[city]}"
      ["COUNTRY"]="${config[country]}"
      ["UNITS"]="${config[units]}"
    )
  fi
```

I use IP-API for the geolocation as it's free.

## `--set` or Setting Locations

```
> wayweather [-s/--set] [OPTIONS]

OPTIONS:
  Arguments for setting custom location
  Enclose in double quotes (") for expected result

  INFO: Aruments --lat, --long, --city, --country must
  be used together, --units may be used separately

  INFO: When Saving a Custom Location, ALL arguments
  must be used. --skip-config is optional.

    --lat=LATITUDE      Latitude in decimal format
                        with two decimal places
    --long=LONGITUDE    Longitude in decimal format
                        with two decimal places
    --city=CITY         City name
    --country=COUNTRY   Country name
    --units=UNITS       Either "met" or "imp" for
                        metric and imperial units
    --save              Save custom location for
                        future use. Use with all
                        setting arguments.
    --skip-config       Skip config generation
                        when saving custom location

EXAMPLE:
  > wayweather --set --lat="40.71" --long="-74.01" --city="New York" --country="USA" --units="imp" --save
  [LOG] Saved location: New York, USA (40.71, -74.01) [°F, inch, mph]
  [LOG] Config Generated
```

All the arguments are already known other than `--save` and `--skip-config`, but these are for Location saving which is on another page. So I will be skipping that here.

There's a lot of argument checks in this functions, like

```bash
    if ! [[ -v LAT ]] && ! [[ -v LONG ]] && ! [[ -v COUNTRY ]] && ! [[ -v CITY ]]; then
      if [[ -v UNITS ]]; then
        LOCAT="false"
      elif [[ "${config[latitide]}" == "0" ]] && [[ "${config[longitude]}" == "0" ]] && [[ "${config[country]}" == "" ]] && [[ "${config[city]}" == "" ]]; then
        LOCAT="true"
      else
        LOCAT="false"
      fi
    else
      LOCAT="false"
    fi
```

Some of it may be redundant, but it works and runs quite fast so I don't care that much.

Setting the config is just rewriting the config with user provided values

```bash
    echo "# WayWeather config
# ip_loc enables/disables autolocation through ip address
# latitide, longitude, city and country must be set when ip_loc is false
# units can be either \"imp\" or \"met\" (imperial and metric)

[wayweather]
ip_loc = $LOCAT
latitude = $LAT
longitude = $LONG
city = \"$CITY\"
country = \"$COUNTRY\"
units = \"$UNITS\"" >"$CONF_PATH"
    echo "[LOG] Config Generated"
```

## `--reset`

```
> wayweather [-r/--reset] [-u/--units]

OPTIONS:
  -u, --units      Reset units when reseting the location

When setting a location via wayweather, it is saved to
the config file (at $HOME/.config/wayweather/config.toml).

This option will reset location information, but ignore
units, unless specified.
```

Reset uses part of the `--set` function for it to work.

```bash
    eval "$(tombl -e config=wayweather "$CONF_PATH")"
    echo "# WayWeather config
# ip_loc enables/disables autolocation through ip address
# latitide, longitude, city and country must be set when ip_loc is false
# units can be either \"imp\" or \"met\" (imperial and metric)

[wayweather]
ip_loc = true
latitude = 0
longitude = 0
city = \"\"
country = \"\"
units = \"${config[units]}\"" >"$CONF_PATH"
    echo "[LOG] Config Reset to Default"
```

This resets everything but the units to default. To reset the units the user must specify `--units` after `--reset`, then it will switch to `make_conf` function.