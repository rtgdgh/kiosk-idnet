# Passport kiosk check, ID reader .NET version

Confirms the traveller in front of a self-service kiosk. This is the ID reader .NET version, written in C#.

Kiosk takes a photo, matches it, and calls a staff member if the check fails.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Quick start

1. Start the document service on port 8082.
2. Run `dotnet run` and open the address the console shows.
3. Use flat, evenly lit photos of documents when you test.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Gotchas

The document service returns raw JSON, not a wrapper. Check `errorCode` first.

Thanks for reading. Pull requests with small fixes are fine.
