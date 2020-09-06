We are going to create a Vapor project that integrates `SecureCommunicationsVapor` library. If you want to create an iOS app that uses this example, please, go to [SecureCommunications](https://github.com/supakonoha/SecureCommunications) and its Wiki.

# Previous steps

We need a private and a public key for our server. This is an example, but in your server, please, manage them in a secure way, adding them to secrets and sharing the public key in a secure way like `CloudKit` if you need to allow communications only from your app.

On Terminal execute this:

```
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
        .package(url: "https://github.com/vapor/vapor.git", from: "4.0.0"),
        // SecureCommunicationsVapor
        .package(url: "https://github.com/supakonoha/SecureCommunicationsVapor", from: "1.0.0")
    ],
```

