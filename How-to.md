We are going to create a Vapor project that integrates `SecureCommunicationsVapor` library. If you want to create an iOS app that uses this example, please, go to [SecureCommunications](https://github.com/supakonoha/SecureCommunications) and its Wiki.

# Previous steps

We need a private and a public key for our server. This is an example, but in your server, please, manage them in a secure way, adding them to secrets and sharing the public key in a secure way like `CloudKit` if you need to allow communications only from your app.

On Terminal execute this:

```
$ openssl ecparam -name prime256v1 -genkey -noout -out key.pem
```

These keys will be formatted as follows:

```
-----BEGIN EC PRIVATE KEY-----
MHcCAQEEIDybxqT9ou9uDS5dPxS8mvmPjOaHjkL79ZC/UCAXtcY4oAoGCCqGSM49
AwEHoUQDQgAE2qk3lQHFQ0PEp8/TcKAnD3VmGXOrbpi8VRLHlfbq/yDTm32AOAtV
Q7rF7dsKen0d+sRJxQIMG3Q+/wejozGhvA==
-----END EC PRIVATE KEY-----
```

And to obtain the public key:

```
$ openssl ec -in key.pem -pubout -out public.pem
```

These keys will be formatted as follows:

```
-----BEGIN PUBLIC KEY-----
MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAE2qk3lQHFQ0PEp8/TcKAnD3VmGXOr
bpi8VRLHlfbq/yDTm32AOAtVQ7rF7dsKen0d+sRJxQIMG3Q+/wejozGhvA==
-----END PUBLIC KEY-----
```

# Getting Started

We are going to use [Vapor](https://vapor.codes) for this example. Please, follow the instructions on [Vapor site](https://docs.vapor.codes/4.0/) to install Vapor on your machine. Once you are ready you can start with this command to create your project:

```
vapor new hello -n
```

Once it's created type:

```
cd hello
```

and open Xcode:

```
vapor xcode
```

# Add SecureCommunicationsVapor

Open the `Package.swift` file and add the library to `dependencies` section:

```swift
dependencies: [
    // 💧 A server-side Swift web framework.
    .package(url: "https://github.com/vapor/vapor.git", from: "4.29.1"),
    // SecureCommunicationsVapor
    .package(url: "https://github.com/supakonoha/SecureCommunicationsVapor", from: "1.0.0")
],
```

Add `SecureCommunicationsVapor` to your target's dependencies:

```swift
dependencies: [
    .product(name: "Vapor", package: "vapor"),
    .product(name: "SecureCommunicationsVapor", package: "SecureCommunicationsVapor")
],
```

The full `Package.swift` file should be:

```swift
// swift-tools-version:5.3
import PackageDescription

let package = Package(
    name: "hello",
    platforms: [
       .macOS(.v11)
    ],
    dependencies: [
        // 💧 A server-side Swift web framework.
        .package(url: "https://github.com/vapor/vapor.git", from: "4.29.1"),
        // SecureCommunicationsVapor
        .package(url: "https://github.com/supakonoha/SecureCommunicationsVapor", from: "1.0.0")
    ],
    targets: [
        .target(
            name: "App",
            dependencies: [
                .product(name: "Vapor", package: "vapor"),
                .product(name: "SecureCommunicationsVapor", package: "SecureCommunicationsVapor")
            ],
            swiftSettings: [
                // Enable better optimizations when building in Release configuration. Despite the use of
                // the `.unsafeFlags` construct required by SwiftPM, this flag is recommended for Release
                // builds. See <https://github.com/swift-server/guides#building-for-production> for details.
                .unsafeFlags(["-cross-module-optimization"], .when(configuration: .release))
            ]
        ),
        .target(name: "Run", dependencies: [.target(name: "App")]),
        .testTarget(name: "AppTests", dependencies: [
            .target(name: "App"),
            .product(name: "XCTVapor", package: "vapor"),
        ])
    ]
)
```

# Configuration

If you want to do calls from devices on the same network, you need to change the `configure.swift` file and add `hostname` and `port` properties:

```swift
import Vapor

// configures your application
public func configure(_ app: Application) throws {
    // uncomment to serve files from /Public folder
    // app.middleware.use(FileMiddleware(publicDirectory: app.directory.publicDirectory))
    app.http.server.configuration.hostname = "0.0.0.0"
    app.http.server.configuration.port = 8080

    // register routes
    try routes(app)
}
```

# Encrypt `hello` endpoint

We want to encrypt the `hello` endpoint. For that we need to:
* receive the public key from the client. For example on the headers of the request (We are going to use `X-PublicKey`. "X-" prefixed headers are not officially recommended anymore but this is just an example). We are waiting to receive a PEM representation of the public key.
* use a salt that both parts know.
* encrypt the response using the private key we are created on the previous step.

Your `routes.swift` file should be something like:

```swift
import Vapor
import SecureCommunicationsVapor

func routes(_ app: Application) throws {
    let privateKey = """
-----BEGIN EC PRIVATE KEY-----
MHcCAQEEIDybxqT9ou9uDS5dPxS8mvmPjOaHjkL79ZC/UCAXtcY4oAoGCCqGSM49
AwEHoUQDQgAE2qk3lQHFQ0PEp8/TcKAnD3VmGXOrbpi8VRLHlfbq/yDTm32AOAtV
Q7rF7dsKen0d+sRJxQIMG3Q+/wejozGhvA==
-----END EC PRIVATE KEY-----
"""
    let salt = "This is our salt"

    app.get { req in
        return "It works!"
    }

    app.get("hello") { req -> String in
        guard let publicKeyHeaderBase64 = req.headers["X-PublicKey"].first  else {
            throw Abort(.badRequest)
        }

        guard let publicHeaderData = Data(base64Encoded: publicKeyHeaderBase64) else {
            throw Abort(.badRequest)
        }

        guard let publicHeader = String(data: publicHeaderData, encoding: .utf8) else {
            throw Abort(.badRequest)
        }

        guard let publicKey = try? KeyStore.publicKey(
                pemRepresentation: publicHeader)  else {
            throw Abort(.badRequest)
        }

        guard let privateKey = try? KeyStore.privateKey(pemRepresentation: privateKey) else {
            throw Abort(.internalServerError)
        }

        guard let encryptedMessage = "Hello, world!".sealAES(
                senderPrivateKey: privateKey,
                recipientPublicKey: publicKey,
                salt: salt) else {
            throw Abort(.internalServerError)
        }

        return encryptedMessage
    }
}
```

# Testing our endpoint

On Xcode click on `Run` button. On the console you should see:

```
[ NOTICE ] Server starting on http://127.0.0.1:8080
```

Go to the Terminal and execute:

```
$ curl http://127.0.0.1:8080/hello
```

You will receive a 400 response:

```
{"error":true,"reason":"Bad Request"}
```

We need the public key on the header encoded on Base64. Now execute this:

```
curl -H 'X-PublicKey: LS0tLS1CRUdJTiBQVUJMSUMgS0VZLS0tLS0KTUZrd0V3WUhLb1pJemowQ0FRWUlLb1pJemowREFRY0RRZ0FFazExWVh3ajZrUTg4eFFiQzdUOW9VNUsvZGNWYQpsL1c4Zys2Z3hqejh3N1ZEbDlCWnBxZ3RGOGpKdUMydk01WW1LSzNuWEQ4REIrT1Z1Q2ZQQjEvbHFnPT0KLS0tLS1FTkQgUFVCTElDIEtFWS0tLS0t' http://127.0.0.1:8080/hello
```

And you will receive the encoded message:

```
bBT3wNGTIvQ99/WT/ZA8AaI9XbDrsMzj6IdtJ6oSl6E8S9QPHsZRx+k=
```