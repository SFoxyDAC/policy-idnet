# Policy signup check on ID reader .NET

Verifies the applicant during an insurance signup. Built for ID reader .NET in C#.

The applicant records a selfie that is matched to their ID before the policy is bound.

The face matching runs through the FaceOnLive SDK, so photos never leave your device or server.

## Build and run

1. Start the document service on port 8082.
2. Run `dotnet run` and open the address the console shows.
3. Use flat, evenly lit photos of documents when you test.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Worth knowing

The document service returns raw JSON, not a wrapper. Check `errorCode` first.

## Full pipeline

A fuller orchestrated version (doc scan, match, liveness) is at https://github.com/faceonlive/idv-agent.

Happy to take fixes — open an issue if something looks off.
