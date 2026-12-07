<!-- DRAFT for github.com/sinch/sinch-sdk-dotnet (main @ 86a9a77). Proposed path: /AGENTS.md. Not written to the repo. -->
# AGENTS.md: Sinch .NET SDK

Instructions for AI coding agents that use or change this SDK. For the Sinch documentation map, read https://developers.sinch.com/llms.txt. For rules that apply to every Sinch API, read https://developers.sinch.com/AGENTS.md.

## What this SDK covers

The `Sinch` NuGet package is the .NET client for the Sinch REST APIs: Conversation API, Voice API (v1), Numbers API, Verification API and Fax API. It also includes the SMS API, which has reached end of sale. Use the Conversation API for SMS in new work. This SDK doesn't support Voice API v2 yet; for new voice builds, call the Voice API v2 REST API directly.

## Install and create a client

```bash
dotnet add package Sinch
```

```csharp
using Sinch;

var sinch = new SinchClient(
    Environment.GetEnvironmentVariable("SINCH_PROJECT_ID"),
    Environment.GetEnvironmentVariable("SINCH_KEY_ID"),
    Environment.GetEnvironmentVariable("SINCH_KEY_SECRET"),
    options => { options.ConversationRegion = ConversationRegion.Eu; }); // required for the Conversation API
```

- `SinchClient` is thread-safe. Register it once as a singleton (`ISinchClient`).
- Never hard-code, print or log the key secret. Verification and Voice use application credentials (see the README).

## Lists and pagination

Paginated resources have two methods:

- `List(...)` returns **one page** (`...Response` with a `NextPageToken` or page fields).
- `ListAuto(...)` returns an `IAsyncEnumerable<T>` that fetches the next pages as you iterate. Use it when you need every item.

```csharp
await foreach (var number in sinch.Numbers.ListAuto(new ListActiveNumbersRequest { RegionCode = "US", Type = Types.Local }))
    Console.WriteLine(number.PhoneNumber);
```

`ListAuto` exists for Numbers (active numbers), Conversation contacts, conversations and events, and Fax (faxes, services, emails, numbers). Conversation `Messages.List` has no `ListAuto` yet. For messages, pass `NextPageToken` as `PageToken` until it is empty.

## Enum-like parameters

Enum-like values are `EnumRecord` types with static members, for example `Types.Mobile`, `Types.Local`, `Types.TollFree` and `SearchPattern.Start`. Use the static members. The string constructor exists only so that new API values keep working.

## Errors, rate limits and retries

- Failed calls throw `SinchApiException` (an `HttpRequestException`). Check its status code and details.
- On HTTP 429, wait and retry with exponential backoff. If the response has a `Retry-After` header, wait at least that long.
- Don't retry other 4xx errors unchanged.

## Rules

- Ask the user before any call that sends a message, places a call, rents or releases a number, or may cost money.
- Start with a read-only call (for example `ListAuto` on active numbers) to check the credentials.

## Working on this repo

- Library code is in `src/Sinch`, tests in `tests/`, examples in `examples/` and `snippets/`.
- Adding a member to a public `ISinch...` interface affects third-party implementations. Don't change existing signatures without a major version.
