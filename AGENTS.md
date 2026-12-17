# Working on CoinGecko.Net

## Repository layout

- [REST interfaces](CoinGecko.Net/Interfaces/) define public signatures and XML documentation. [Clients](CoinGecko.Net/Clients/) implement them.
- [Models](CoinGecko.Net/Objects/Models/), [options](CoinGecko.Net/Objects/Options/) and [enums](CoinGecko.Net/Enums/) define response types and configuration.
- [Unit tests](CoinGecko.Net.UnitTests/) cover REST requests, responses and interface consistency.

## Build and validation

Run these commands from the repository root. Enable all frameworks so the .NET 10 tests can reference the [library project](CoinGecko.Net/CoinGecko.Net.csproj) in Debug builds.

```sh
dotnet restore CoinGecko.Net.sln -p:BuildAllFrameworks=true
dotnet build CoinGecko.Net.sln --no-restore -p:BuildAllFrameworks=true
dotnet test CoinGecko.Net.UnitTests/CoinGecko.Net.UnitTests.csproj --no-build
```

Use fixture tests for routine validation. Keep [interface tests](CoinGecko.Net.UnitTests/InterfacesTests.cs) aligned with both REST clients.

## Implementation conventions

Use `Api` for CoinGecko market data and `DexApi` for on-chain endpoints. Keep coin IDs, ticker symbols, network IDs, pool addresses and token addresses distinct.

- Use CRLF line endings.
- Use `IEnumerable<T>` for collection inputs and arrays (`T[]`) for collection outputs and model properties. Preserve existing public signatures.
- Update public interfaces, XML documentation and implementations together. Preserve request metadata, signing, rate limits, cancellation and compatibility across target frameworks.
- Register new wire types in [CoinGeckoSourceGenerationContext](CoinGecko.Net/Converters/CoinGeckoSourceGenerationContext.cs).
- Extend [RestRequestTests](CoinGecko.Net.UnitTests/RestRequestTests.cs) and the matching [endpoint fixtures](CoinGecko.Net.UnitTests/Endpoints/) when REST behavior changes.

## Naming

Use these terms for new public C# names when they describe the same concept. Preserve CoinGecko's exact field names and values in JSON mappings, requests, and XML documentation.

| CoinGecko term | Library term |
| --- | --- |
| Trading pair or Instrument | Symbol |
| Currency | Asset |
| Amount or Size (when Size denotes a quantity) | Quantity |
| Chain | Network |
| Execution or Fill | Trade |
| Commission | Fee |

## Enums

- Use an enum for a bounded set of strings or integers that represent categories or states.
- Use `string` for open-ended network names in parameters and models. Preserve the exact spelling and casing because supported networks change frequently.
- Annotate the enum with `[JsonConverter(typeof(EnumConverter<ENUMTYPE>))]`, replacing `ENUMTYPE` with the enum's name.
- Map each member with `[Map("STRINGORINTVALUE")]`. Quote integer codes too, for example `[Map("1")]`.
- Write each member's XML summary as `["<c>JSONVALUE</c>"] VALUEDESCRIPTION`. Use the exact mapped value, including casing.

## Models

- Use `int` or `long` for whole numbers. Choose the type that covers the field's maximum range.
- Use `DateTime` for timestamps, including those encoded as integers.
- Use `decimal` for any numeric field that can have a fractional part, even when the API sends it as a JSON string.
- Use nullable annotations (`?`) for response properties that may be null, omitted, or empty. A count can usually be non-nullable because zero is a valid count. Use `decimal?` for `LastTradePrice` when no trade price is available, since zero would represent an actual price.
- Use `ArrayConverter<T>` when a JSON array represents a single C# object. Map each position with `[ArrayProperty(index)]`, as in [CoinGeckoOhlc.cs](CoinGecko.Net/Objects/Models/CoinGeckoOhlc.cs).
- Write each property's XML summary as `["<c>JSONVALUE</c>"] VALUEDESCRIPTION`, using the JSON field name for `JSONVALUE`.

## Endpoints

Keep API-wide serialization defaults in [CoinGeckoApi](CoinGecko.Net/CoinGeckoApi.cs). Build parameters with `new Parameters(CoinGeckoApi._parameterSerializationSettings)`. The default boolean format is a string.

Pass typed values directly to `parameters.Add`. Override serialization when adding a field only if its wire format differs from the applicable defaults.

Make optional API parameters nullable and default them to `null`. End every endpoint signature with `CancellationToken ct = default` and forward `ct` to the underlying call.

Keep parameters in this order, skipping groups that do not apply.

1. Asset or product category
2. Symbol or coin ID
3. ID filters
4. Other value filters
5. Timestamp filters
6. Limit, offset, and other pagination filters
7. Cancellation token

Use `/// <inheritdoc />` on the concrete method. Document the REST interface method with the following template. Include one `<param>` per parameter in signature order, using the C# parameter name in `name` and the exact API field name in `<c>`.

```csharp
/// <summary>
/// ENDPOINT DESCRIPTION
/// <para>
/// Docs:<br />
/// <a href="ENDPOINTDOCUMENTATIONURL" /><br />
/// Endpoint:<br />
/// ENDPOINTMETHOD ENDPOINTPATH<br />
/// </para>
/// </summary>
/// <param name="page">["<c>JSONFIELDNAME</c>"] PARAMETERDESCRIPTION</param>
/// <param name="ct">Cancellation token</param>
```
