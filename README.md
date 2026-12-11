# Windows .NET example: onboarding identity check

Here is a Windows .NET project in C# that handles this case. Matches a new hire to the ID they uploaded during onboarding.

HR runs the check once, during the first week, and files the result.

Face matching is done by the FaceOnLive engine. This project only wires it up.

## Getting it running

1. Start the recognition service on port 8092.
2. Point `Reference:ImagePath` at a reference photo in `appsettings.json`, or set `Reference__ImagePath`.
3. Run `dotnet run` and open the URL it prints.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Notes

Keep the engine files next to the built executable, or the service can't find them.

The engine docs are in the linked SDK repo. Start there if the output looks odd.
