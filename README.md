[Acuity Scheduling API Appointments Booking Data Access](https://apify.com/alizarin_refrigerator-owner/acuity-scheduling-api-appointments-booking-data-access?fpr=data)

# Acuity Scheduling API - Appointments & Booking Data

Access Acuity Scheduling data for appointments, clients, calendars, availability, and packages. Perfect for consultants, coaches, salons, and service businesses using Acuity (Squarespace Scheduling) for online booking.

**BYOK (Bring Your Own Key)** -- you provide your own API credentials.

---

## Before You Start

This actor requires your own API credentials to fetch real data.

**Where to get your key:** Acuity User ID

You can test with **Demo Mode** first (free, no key needed) to see the output format before committing.

---

## Quick Start

### Test with Demo Mode (free, no API key needed)

```
{
  "demoMode": true
}
```

### Run with real data

```
{
  "demoMode": false,
  "task": "get_appointments",
  "userId": "YOUR_API_KEY_HERE",
  "apiKey": "YOUR_API_KEY_HERE",
  "canceled": false,
  "limit": 100
}
```

---

## Input Parameters

| Parameter | Type | Default | Required | Description |
| --- | --- | --- | --- | --- |
| `task` | string | `"get_appointments"` | Yes* | Operation to perform |
| `userId` | string | - | Yes* | Acuity User ID |
| `apiKey` | string | - | Yes* | Acuity API Key |
| `appointmentId` | string | - | No | Specific appointment ID |
| `clientId` | string | - | No | Specific client ID |
| `calendarId` | string | - | No | Filter by calendar |
| `appointmentTypeId` | string | - | No | Filter by appointment type |
| `startDate` | string | - | No | Start date for queries (YYYY-MM-DD) |
| `endDate` | string | - | No | End date for queries (YYYY-MM-DD) |
| `email` | string | - | No | Filter appointments by client email |
| `canceled` | boolean | `false` | No | Include canceled appointments |
| `month` | string | - | No | Month for availability check (YYYY-MM) |
| `limit` | integer | `100` | No | Maximum records to return |
| `webhookUrl` | string | - | No | URL to send results to (Zapier, Make, n8n, etc.) |
| `demoMode` | boolean | `true` | No | Run with sample data (no API credentials required) |

*Required when Demo Mode is off.

---

## Pricing

This actor uses **pay-per-event** billing:

| Event | Description | Price |
| --- | --- | --- |
| API Request | Each Acuity Scheduling API request processed | $0.01 |

**Demo mode is free** -- no charges for sample data.

---

## Troubleshooting

### "API key is required"

You have Demo Mode turned **off** but didn't provide an API key. Either:

- Turn Demo Mode **on** to test with sample data
- Add your API key in the input

### "API error 403" or "Unauthorized"

Your API key is invalid, expired, or doesn't have access to this specific API endpoint. Double-check your key and account permissions.

### "API error 429" or "Rate limit"

Too many requests. Wait a minute and try again, or reduce the number of items per run.

### No results or empty dataset

Check the run log for error messages. Common causes:

- Invalid input format (check the examples above)
- API key without proper permissions
- The target data doesn't exist or is too small to track

### How do I test without an API key?

Enable **Demo Mode** in the input. This returns realistic sample data so you can verify the output format works for your workflow.

---

**Built by John Rippy | [Actor Arsenal](https://actorarsenal.com)**