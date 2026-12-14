# Image profile analysis API | AvatarLookup

Upload a picture to estimate portrait attributes, including image type and age when available. This is the official AvatarLookup example repository for synchronous image uploads, with runnable clients in seven languages.

- **API documentation:** https://avatarlookup.com/api-docs
- **API base URL:** `https://api.avatarlookup.com`
- **Authentication:** `X-API-Key` header
- **Get an API key:** https://avatarlookup.com/register?utm_source=github&utm_medium=referral&utm_campaign=avatarlookup_image-profile-analysis-api
- **Pricing:** https://avatarlookup.com/pricing

Send `service_type=image_profile` and `file` as multipart data to `POST /api/v1/image/profile`. The returned `data.identifier` is an image fingerprint. It cannot establish who owns an account.

Portrait estimates describe the image. They cannot verify a person’s identity or age.

## Products in this repository

| Product | Code | How it runs | Input | Product page |
|---|---|---|---|---|
| Image profile analysis | `image_profile` | Synchronous image upload | image file | https://avatarlookup.com/products/image_profile |

## Image profile analysis (`image_profile`)

Upload a picture to estimate portrait attributes, including image type and age when available.

### Single check — `POST /api/v1/image/profile`

```bash
curl -X POST "https://api.avatarlookup.com/api/v1/image/profile" \
  -H "X-API-Key: sk_your_api_key" \
  -F service_type=image_profile \
  -F file=@portrait.jpg
```

**Response**

```json
{
  "code": 0,
  "msg": "ok",
  "data": {
    "service_type": "image_profile",
    "identifier": "img:7013df96c540904a4b7ba295e9162ab2",
    "category": "individual portrait",
    "age": 39,
    "gender": "male",
    "skin_color": "white",
    "hair_color": "brown"
  }
}
```

| Field | Type | Description |
|---|---|---|
| `identifier` | string | Fingerprint of the submitted picture, derived from its content. The same picture always yields the same value. |
| `category` | string | What the picture is: individual portrait, group photo, game avatar, cartoon avatar, landscape, pet avatar or object. unknown when no portrait could be produced. |
| `age` | integer | Estimated age as an integer, in the range 0-80. Omitted when it could not be estimated (for example when no gender was determined). |
| `gender` | string | male, female or unknown. |
| `skin_color` | string | Descriptive skin tone, for example white, east_asian or hispanic. Treat it as an open set; unknown when not determined. |
| `hair_color` | string | Descriptive hair colour, for example black, brown, blond or gray white. Treat it as an open set; unknown when not determined. |

## Limits, timeouts and errors

- **5 requests in flight per user.** Single and multi checks share this limit; a multi request counts as one request. Only one multi check per account runs at a time.
- **Timeouts:** 60 seconds for a single check, 300 seconds for a multi check. A timed-out multi check fails as a whole and is refunded in full.
- Undetermined results return HTTP `422` with code `42200` and are not charged.
- `GET /api/v1/balance` returns the balance in USD micros (`data.balance_micros`, 1,000,000 = USD 1).

| Code | Meaning |
|---|---|
| `40000` | Unsupported service type or conflicting request fields |
| `40001` | Invalid JSON body |
| `40002` | Invalid identifier |
| `40100` | Missing or invalid API key |
| `40200` | Insufficient balance |
| `42200` | The identifier could not be determined at this time; no data, not charged |
| `42900` | A usage quota is exhausted, or there are too many unfinished orders |
| `42901` | All five in-flight slots are busy, or a multi check is already running; not charged, honor `Retry-After` |
| `50303` | At capacity right now; not charged, retry after `Retry-After` seconds |
| `50400` | Did not finish within its timeout; not charged |
| `50300` | Validation service maintenance |

Do not blindly repeat a request after an uncertain client-side timeout; check your balance or task first.

## Runnable examples in seven languages

Every client reads the key from `AVATARLOOKUP_API_KEY` and supports `MODE` = `image`.

| Language | Folder | Run |
|---|---|---|
| Python | [`examples/python`](examples/python) | `python3 client.py` |
| Node.js | [`examples/nodejs`](examples/nodejs) | `node client.js` |
| Go | [`examples/go`](examples/go) | `go run .` |
| Java | [`examples/java`](examples/java) | `java Client.java` |
| C# | [`examples/csharp`](examples/csharp) | `dotnet run` |
| PHP | [`examples/php`](examples/php) | `php client.php` |
| Shell / curl | [`examples/shell`](examples/shell) | `./client.sh` |

The image example uploads `portrait.jpg` from the working directory by default (set `FILE` to another path). No sample picture is included.

## Frequently asked questions

### Where is the price?

See the [AvatarLookup pricing page](https://avatarlookup.com/pricing). This repository does not hard-code prices.

## Official resources and responsible use

- Documentation: https://avatarlookup.com/api-docs
- Registration: https://avatarlookup.com/register?utm_source=github&utm_medium=referral&utm_campaign=avatarlookup_image-profile-analysis-api
- Pricing: https://avatarlookup.com/pricing
- OpenAPI contract: [`openapi.yaml`](openapi.yaml) · Machine-readable facts: [`product.json`](product.json) · [`llms.txt`](llms.txt)
- License: [MIT](LICENSE) for the sample code

Process only identifiers you are authorized to check and follow applicable privacy laws and platform terms. WhatsApp, Telegram, Viber, LINE and Zalo and related marks belong to their owners; no affiliation or endorsement is implied.

---

*Last reviewed: 2026-12-14 · Maintained by AvatarLookup.*
