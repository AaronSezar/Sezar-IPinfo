<div align="center">
  <a href="https://remote.fast/">
    <img src="assets/sezar-ipinfo.webp" alt="SezarNetwork IP Address Information JSON API" width="340">
  </a>

  <h1>Sezar IPinfo</h1>
  <p><strong>IP intelligence. Without the token limits.</strong></p>
  <p>A free, public IP address information API by SezarNetwork.<br>Instant IP geolocation and network information through a single HTTP request.</p>

  <a href="https://remote.fast/"><img src="https://img.shields.io/badge/Quick%20Endpoint-remote.fast-00B8A9?style=for-the-badge" alt="Quick endpoint: remote.fast"></a>
  <a href="https://api.sezar.network/ipinfo"><img src="https://img.shields.io/badge/API-SezarNetwork-20252B?style=for-the-badge" alt="SezarNetwork API"></a>
  <br><br>
  <img src="https://img.shields.io/badge/Access-Public-2EA043?style=flat-square" alt="Public access">
  <img src="https://img.shields.io/badge/Price-Free-2EA043?style=flat-square" alt="Free">
  <img src="https://img.shields.io/badge/API%20Key-Not%20Required-00B8A9?style=flat-square" alt="API key not required">
  <img src="https://img.shields.io/badge/Monthly%20Quota-Unlimited-00B8A9?style=flat-square" alt="Unlimited monthly quota">
  <img src="https://img.shields.io/badge/Response-JSON-F7DF1E?style=flat-square" alt="JSON response">
  <br><br>
  <a href="#quick-start">Quick Start</a> · <a href="#api-reference">API Reference</a> · <a href="#response-format">Response</a> · <a href="#integration-examples">Integrations</a> · <a href="#usage-policy">Usage Policy</a>
</div>

---

## Overview

**Sezar IPinfo** is a public REST-style API that allows developers, system administrators, and network engineers to retrieve information associated with an IP address without registering an account, purchasing an API token, or managing a monthly request allowance.

Originally introduced on **September 13, 2022**, as part of the SezarNetwork Developers Hub, the service provides IP geolocation, geographic coordinates, network organization information, and timezone data in a lightweight JSON response.

Whether you need to identify the public IP address of a server, enrich an application with regional information, or integrate IP lookups into your own infrastructure, Sezar IPinfo is designed to be simple to use from virtually any HTTP-capable environment.

> [!IMPORTANT]
> Sezar IPinfo is free and publicly accessible. No API keys, authentication tokens, paid subscriptions, or monthly request quotas are required. This repository provides documentation for the hosted service; its backend source code is not distributed here.

## Why Sezar IPinfo?

Many IP intelligence services require API credentials and impose monthly request quotas on their free plans. Applications that grow beyond those allowances may need a paid subscription. Sezar IPinfo takes a different approach: public access without a monthly request quota or token management.

| Feature | Sezar IPinfo |
| :--- | :--- |
| Pricing | Free |
| Account registration | Not required |
| API key / token | Not required |
| Monthly request quota | Unlimited |
| Automatic public IP detection | Supported |
| Custom IP address lookup | Supported |
| Geolocation and network organization | Included |
| Timezone information | Included |
| Response format | JSON |
| Access | Public HTTP API over HTTPS |

The service does not require a dedicated SDK or additional software beyond an HTTP client.

## Quick Start

### 1. Get your public IP address and its details

Run either of the following commands in your terminal:

```bash
curl 'https://remote.fast/'
```

Or use the original SezarNetwork API endpoint:

```bash
curl 'https://api.sezar.network/ipinfo'
```

For convenience, the short domain can also be used with cURL as follows:

```bash
curl remote.fast
```

When the `ip` parameter is omitted, the service returns information for the public IP address associated with the incoming request. If you are connected through a VPN or proxy, the returned address may be that network's public exit IP.

### 2. Look up a specific IP address

Pass the address through the `ip` query parameter:

```bash
curl 'https://remote.fast/?ip=8.8.8.8'
```

Or:

```bash
curl 'https://api.sezar.network/ipinfo?ip=8.8.8.8'
```

Both endpoints provide access to the same service. Replace `8.8.8.8` with the IP address you want to look up.

## API Reference

| Property | Value |
| :--- | :--- |
| Original endpoint | `https://api.sezar.network/ipinfo` |
| Short endpoint | `https://remote.fast/` |
| HTTP method | `GET` |
| Authentication | None |
| Query parameters | `ip` (optional) |
| Response format | JSON array |

### Query parameters

| Parameter | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `ip` | String | No | IP address to look up. When omitted, the caller's public IP is used. |

### Endpoint examples

| Operation | Endpoint |
| :--- | :--- |
| Detect caller IP | [`api.sezar.network/ipinfo`](https://api.sezar.network/ipinfo) |
| Detect caller IP (short URL) | [`remote.fast`](https://remote.fast/) |
| Look up an IP | [`api.sezar.network/ipinfo?ip=8.8.8.8`](https://api.sezar.network/ipinfo?ip=8.8.8.8) |
| Look up an IP (short URL) | [`remote.fast/?ip=8.8.8.8`](https://remote.fast/?ip=8.8.8.8) |

## Response Format

The API returns a JSON array containing an object with the requested IP address and its associated information. The following is an illustrative response from the original SezarNetwork API documentation:

```json
[
    {
        "ip": "151.253.165.70",
        "city": "Dubai",
        "region": "Dubai",
        "country": "AE",
        "loc": "25.0772,55.3093",
        "org": "AS5384 Emirates Telecommunications Corporation",
        "timezone": "Asia/Dubai"
    }
]
```

### Response fields

| Field | Type | Description | Example |
| :--- | :--- | :--- | :--- |
| `ip` | String | IP address associated with the lookup | `151.253.165.70` |
| `city` | String | Estimated city | `Dubai` |
| `region` | String | Estimated region, state, or province | `Dubai` |
| `country` | String | Two-letter country code | `AE` |
| `loc` | String | Estimated latitude and longitude, separated by a comma | `25.0772,55.3093` |
| `org` | String | Associated network organization and, where present, autonomous system number (ASN) | `AS5384 Emirates Telecommunications Corporation` |
| `timezone` | String | Associated IANA timezone identifier | `Asia/Dubai` |

> [!NOTE]
> The top-level JSON value is an **array**, not an object. For the documented single-IP response, access the first item (`data[0]`) before reading fields. IP-based geolocation is approximate and should not be treated as a precise physical location or proof of a person's identity. Network ownership and geographic information may change over time.

## Integration Examples

The following snippets are client-side usage examples only. No backend implementation is included in this repository.

### cURL + jq

Print a formatted JSON response:

```bash
curl -fsS 'https://remote.fast/' | jq .
```

Extract only your public IP address:

```bash
curl -fsS 'https://remote.fast/' | jq -r '.[0].ip'
```

Retrieve country and timezone for a specified IP:

```bash
curl -fsS 'https://remote.fast/?ip=8.8.8.8' | jq '.[0] | {country, timezone}'
```

### Python 3

Using the Python standard library, without any third-party dependencies:

```python
import json
from urllib.parse import urlencode
from urllib.request import urlopen

endpoint = "https://remote.fast/"
query = urlencode({"ip": "8.8.8.8"})

with urlopen(f"{endpoint}?{query}", timeout=10) as response:
    data = json.load(response)

if not isinstance(data, list) or not data or not isinstance(data[0], dict):
    raise ValueError("Unexpected API response")

info = data[0]
print("IP:", info.get("ip"))
print("Country:", info.get("country"))
print("Organization:", info.get("org"))
```

### JavaScript (Node.js 18+)

Using the built-in Fetch API:

```javascript
async function lookupIP(ip) {
    const url = new URL("https://remote.fast/");
    if (ip) url.searchParams.set("ip", ip);

    const response = await fetch(url, {
        signal: AbortSignal.timeout(10000)
    });
    if (!response.ok) throw new Error(`HTTP ${response.status}`);

    const data = await response.json();
    if (!Array.isArray(data) || !data[0]) {
        throw new Error("Unexpected API response");
    }
    return data[0];
}

lookupIP("8.8.8.8")
    .then(console.log)
    .catch(console.error);
```

Call `lookupIP()` without an argument to retrieve the server's public IP information.

### PHP 8+

Using the cURL extension:

```php
<?php
$ip = '8.8.8.8';
$url = 'https://api.sezar.network/ipinfo?' . http_build_query(['ip' => $ip]);

$ch = curl_init($url);
curl_setopt_array($ch, [
    CURLOPT_RETURNTRANSFER => true,
    CURLOPT_CONNECTTIMEOUT => 5,
    CURLOPT_TIMEOUT => 10,
    CURLOPT_FAILONERROR => true,
]);

$response = curl_exec($ch);
if ($response === false) {
    $error = curl_error($ch);
    curl_close($ch);
    throw new RuntimeException($error);
}
curl_close($ch);

$data = json_decode($response, true, 512, JSON_THROW_ON_ERROR);
if (!isset($data[0]) || !is_array($data[0])) {
    throw new RuntimeException('Unexpected API response');
}

$info = $data[0];
print_r($info);
```

## Use Cases

- **Server administration** — identify the public IP address and network of a server or cloud instance.
- **VPN and proxy diagnostics** — inspect the public exit IP and its associated country or network.
- **Application development** — enrich applications with approximate regional information.
- **Network monitoring** — add network organization and geographic context to monitoring workflows.
- **Localization** — use country and timezone information as an initial hint for regional settings.
- **Automation** — integrate lookups into shell scripts, bots, internal tools, and backend services.

## Integration Notes

- Prefer HTTPS for all requests, including requests to `remote.fast`.
- Set reasonable connection timeouts and handle HTTP, network, and JSON parsing failures.
- Cache repeated lookups where appropriate to reduce unnecessary traffic.
- Validate user-supplied IP addresses before making requests and use URL encoding when constructing query parameters.
- Do not assume that every field will be available for every address or that geolocation is always accurate.
- Unlimited monthly access is not a guarantee of uninterrupted availability or a specific request throughput.

## Usage Policy

Sezar IPinfo is provided by SezarNetwork as a free public service for developers and the wider community.

- The hosted API is available without paid tokens or a monthly request quota.
- Integration into your own applications and tools is welcome.
- Selling or reselling access to the Sezar IPinfo API itself is prohibited under the SezarNetwork rules.
- Use the service responsibly and avoid activity that disrupts access for other users.

This is a **documentation-only repository**. Public API access does not imply that the underlying backend source code is open source or licensed for redistribution.

## Original Documentation

<details>
  <summary>View the original SezarNetwork IPinfo API documentation (September 13, 2022)</summary>
  <br>
  <img src="assets/api-documentation.webp" alt="Original SezarNetwork IP Address Information JSON API documentation showing endpoint, cURL example, and JSON response" width="850">
</details>

## Frequently Asked Questions

**Do I need an API key or account?**  
No. The service is public and does not require registration or authentication tokens.

**Is there a monthly request limit?**  
No. Sezar IPinfo is offered without a monthly request quota.

**What is the difference between the two domains?**  
`remote.fast` is the convenient short endpoint for accessing the Sezar IPinfo service. `api.sezar.network/ipinfo` is the original SezarNetwork endpoint.

**Can I get information about an IP other than my own?**  
Yes. Add `?ip=IP_ADDRESS` to either endpoint.

**Is the source code available?**  
No. This repository documents the public API and provides integration examples, not the backend source code.

---

<div align="center">
  <h3>Built by SezarNetwork</h3>
  <p>Making IP intelligence accessible to everyone.</p>
  <a href="https://sezar.network/">SezarNetwork</a> · <a href="https://remote.fast/">remote.fast</a> · <a href="https://api.sezar.network/ipinfo">Public API</a> · <a href="https://github.com/AaronSezar">GitHub</a>
  <br><br>
  <sub>Established in 2022 · Free access · No API tokens</sub>
</div>
