# GeoIP

oCMS Internal Analytics module supports GeoIP-based country detection using the MaxMind GeoLite2-Country database.

## Overview

When enabled, the analytics module detects and records the country of each visitor based on their IP address. This data appears in:
- Country breakdown statistics on the analytics dashboard
- Geographic distribution charts
- Country-specific filtering options

## Setup

### 1. Download the GeoLite2-Country Database

MaxMind provides a free GeoLite2-Country database:

1. Create a free account at [MaxMind GeoLite2](https://dev.maxmind.com/geoip/geolite2-free-geolocation-data)
2. Download the GeoLite2-Country database in MMDB format
3. Extract `GeoLite2-Country.mmdb` to a location on your server

### 2. Configure the Database Path

Set the `OCMS_GEOIP_DB_PATH` environment variable:

```bash
export OCMS_GEOIP_DB_PATH=/path/to/GeoLite2-Country.mmdb
```

Or in your systemd service file:

```ini
[Service]
Environment="OCMS_GEOIP_DB_PATH=/opt/geoip/GeoLite2-Country.mmdb"
```

### 3. Restart oCMS

The database is loaded once at startup for optimal performance.

## Database Updates

MaxMind updates the GeoLite2 databases weekly (Tuesdays). To update:

1. Download the new database from MaxMind
2. Replace the existing `.mmdb` file
3. oCMS automatically detects file changes and reloads the database within an hour

Alternatively, restart oCMS to immediately load the new database.

## Graceful Degradation

If the GeoIP database is not configured or cannot be loaded:
- The analytics module continues to function normally
- Country detection is silently disabled
- The "Countries" section shows "Unknown" for all visitors
- A warning is logged at startup

## Performance

- Database is loaded once at startup (memory-mapped)
- Lookups are thread-safe and extremely fast (<1ms)
- Memory usage depends on database size (~5MB for GeoLite2-Country)

## Troubleshooting

### Country Data Not Appearing

1. Check if `OCMS_GEOIP_DB_PATH` is set
2. Verify the file exists and is readable
3. Check startup logs for GeoIP-related messages

### All Visitors Showing as "Unknown"

- Ensure you're using the **Country** database, not City or ASN
- Check that visitors are not all from local/private IP ranges
- Verify the database file is not corrupted

### All Visitors Showing as "Local Network"

- Traffic is coming from private IP ranges (10.x.x.x, 192.168.x.x, 172.16.x.x)
- If behind a reverse proxy, ensure X-Real-IP or X-Forwarded-For headers are configured
- See [[Reverse Proxy]] for header configuration

## Related

- [MaxMind GeoLite2](https://dev.maxmind.com/geoip/geolite2-free-geolocation-data) — Database downloads
- [[Reverse Proxy]] — Nginx/Apache header configuration
- [[Configuration]] — Environment variables reference
