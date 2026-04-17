# Notifications

## Purpose
Email / Push / In-app alerts.

## Flow

1. Event triggered
2. Queue message
3. Worker processes
4. Delivery provider

## Risks

- duplicates
- provider downtime
- rate limits

## Related Issues

- #145
- #201