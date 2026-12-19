# VRChatAPI for Swift

This Swift package ships a typed client and models generated from [`Sources/VRChatAPI/openapi.yaml`](Sources/VRChatAPI/openapi.yaml) with Apple's Swift OpenAPI Generator. The OpenAPI document is the source of truth; generated client code is not maintained by hand or generated during app builds.

The full, spec-derived endpoint reference is in [Endpoints.md](Endpoints.md). It groups all 314 operations by API area and lists each operation's purpose, path/query/header/cookie inputs, request-body model, documented responses, and authentication requirements.

## Add the package to an app

In Xcode, add this repository using **File > Add Package Dependencies**, then add the `VRChatAPI` product to your app target. Add the `OpenAPIURLSession` product from Apple's `swift-openapi-urlsession` package too if your app uses the URLSession transport shown below.

The package requires Swift tools 6.4 or newer and supports macOS 12+, Mac Catalyst 15+, iOS 15+, tvOS 15+, watchOS 9+, and visionOS 1+. The generated API is public and available by importing `VRChatAPI`.

## Create a client and call an endpoint

The API server is `https://api.vrchat.cloud/api/1`. Construct one client and reuse it for requests. Endpoint methods, input types, response cases, and model types are generated from the operation IDs and schemas in the OpenAPI document.

```swift
import Foundation
import OpenAPIURLSession
import VRChatAPI

func fetchUser(userID: String) async throws {
    guard let serverURL = URL(string: "https://api.vrchat.cloud/api/1") else {
        throw URLError(.badURL)
    }

    let client = Client(
        serverURL: serverURL,
        transport: URLSessionTransport(),
        middlewares: []
    )

    let result = try await client.getUser(.init(path: .init(userId: userID)))
    if case let .ok(response) = result {
        let user = try await response.body.json
        print(user)
    }
}
```

Replace `getUser` with the generated operation method you need. Supply path and query values through the operation's generated `Input` type; for JSON endpoints, create the named `Components.Schemas` request model and pass it as `.json(request)` in the input body. Check the operation's output enum for documented status-code cases. HTTP error statuses are returned as response cases rather than thrown as transport errors; `try await` can still throw for transport or request/response encoding failures. Generated names and model fields are visible through Xcode autocomplete and in the endpoint reference.

## Authentication and request behavior

- Follow the Authentication operations in [Endpoints.md](Endpoints.md) for login and two-factor flows. The OpenAPI definition describes the `auth` and `twoFactorAuth` cookies and the authorization header; the generated client does not provide a separate VRChat login/session abstraction. Make sure your chosen transport or middleware sends and retains the required cookies between requests.
- Identify your application on every request with the required `User-Agent` format: `<application-name>/<application-version> <contact_url>`. Configure this using suitable client middleware or transport configuration.
- If the API returns HTTP 429, back off before making more requests; do not retry immediately.
- Use the API only in ways allowed by VRChat's [Terms of Service](https://hello.vrchat.com/legal), Community Guidelines, and Creator Guidelines. This community-maintained specification can be incomplete or differ from live API behavior; report discrepancies to the [upstream specification project](https://github.com/vrchatapi/specification).

## Regenerating the client

After changing the OpenAPI document or generator configuration, use a checkout of `apple/swift-openapi-generator` at version `1.14.4` and run from this repository's root:

```sh
swift run --package-path /path/to/swift-openapi-generator swift-openapi-generator generate \
  Sources/VRChatAPI/openapi.yaml \
  --config Sources/VRChatAPI/openapi-generator-config.yml \
  --output-directory Sources/VRChatAPI/Generated
```

Review and commit the regenerated Swift sources along with the OpenAPI changes. Update the generator version in these instructions when intentionally upgrading it.

## Keeping the endpoint reference current

After changing the OpenAPI document, regenerate the endpoint reference from the repository root with Ruby (standard library only):

```sh
ruby generate-endpoint-docs.rb
```

Do not edit `Endpoints.md` by hand; update the OpenAPI source and regenerate it instead.
