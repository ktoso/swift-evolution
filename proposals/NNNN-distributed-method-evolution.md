# Distributed Method Evolution

* Proposal: [SE-NNNN](NNNN-distributed-method-evolution.md)
* Author: [Konrad 'ktoso' Malawski](https://github.com/ktoso), [Pavel Yaskevich](https://github.com/xedin)
* Review Manager: TBD
* Status:  **Implementation in progress**
* Implementation: TODO
* Review: TODO
* Discussion threads:
  * TBD

> **Draft status:** A compiler prototype makes `@abi` decide the remote call identifier of a distributed method or computed property. With that prototype, a hand-written forwarder that carries `@abi` accepts calls from clients built against the old signature. We have not implemented anything else in this proposal. We have not built or tested `@abi` with fewer parameters, more than one `@abi` per declaration, or generated forwarders, and we have not tested older runtimes.

## Introduction

Distributed actors offer a way for Swift programs to communicate with other (primarily implemented in Swift) programs using distributed actor and protocol declarations to express the API between different processes or nodes in a network.

The use of the Swift language to express these network protocols is a powerful abstraction which removes users of distributed actor systems from the specific details of networking and serializing data as it crosses the process boundary. The serialization and IO mechanisms used by a distributed actor system are entirely pluggable, and system developers are free to use any mechanism they see fit.

One place where the abstraction falls short is in how the remote calls are _identified_. While remote calls can be made using any IO and any serialization system, the accessor to the target function to be invoked is using Swift's normal mangling mechanism. This un-necessarily ties the distributed actor system to Swift's internal implementation details, and makes API evolution more difficult.

Another implication of using plain Swift protocols for API boundary declarations is that they are now the source of truth for which methods a remote peer can accept. This is both a feature, and a challenge. By design Swift distributed actors enable the use of plain Swift to express these API contracts – instead of reaching for external Interface Definition Languages – like some other RPC systems do. This means that evolution of these APIs became un-necessarily entangled with Swift's strict ABI needs which don't necessarily apply equally for a distributed system where only the wire compatibility of sent messages should actually matter.

Protocol evolution is the defining feature of any RPC system. It is crucial for Swift to provide a well-defined, and pleasant to use way to evolve APIs, in order to give developers the confidence and peace of mind when adopting distributed actors in their long-term projects.

This proposal offers a comprehensive set of tools to approach API evolution of distributed methods aimed at solving the above challenges.

## Motivation

Today, the distributed actor system runtime uses Swift's default mangling scheme for identifying distributed calls. This was a simple default, however we knew we'd have to revisit it at some point in order to provide more flexible API evolution semantics, which are of utmost importance to systems spanning multiple processes and versions of the application code.

The problem space can be split into two general areas:

- un-wanted effects of the mangling on remote call identifiers,
- limitations in API evolution mechanisms.

### Un-wanted effects of the default mangling 

The first problem is the "accidental" and un-wanted effect of re-using Swift's default mangling scheme for distributed call identifiers is exemplified by the following situation: A distributed method parameter of type `Greeting`, of an actor using `Codable` as its serialization requirement is at-first, declared as follows:

```swift
// API module @ v1
final class Greeting: Codable { ... }

protocol Greeter: DistributedActor where ActorSystem: DistributedActorSystem<any Codable> {
  distributed func greet(_: Greeting) -> String
}
```

The first problem stemming from the naive reuse of Swift's mangling is that it includes the kind of nominal type that the `Greeting` is in the method's mangling, and therefore if the "client code" were to use this API, but the server application were to update its `Greeting` declaration to be a `struct` (as perhaps it should have been to begin with):

```swift
// API module @ v2
struct Greeting: Codable { ... } // (!) accidental identifier break

protocol Greeter: DistributedActor where ActorSystem: DistributedActorSystem<any Codable> {
  distributed func greet(_: Greeting) -> String
}
```

A call made from a client which has a `class Greeting` declaration, making a call to a server implementation which has a `struct Greeting` would result in different remote call identifier manglings and therefore fail to "find" the remote invocation target, forcing the actor system to throw an error that the method was "not found". This is very subtle and unexpected, because remote call arguments are serialized into some form of bytes, and then back again, the fact that the type changed from a class to struct should not matter as long as the serialized bytes can still be used to deserialize the type on the recipient process.

### No ability to evolve APIs

A common requirement for published APIs is to be able to evolve them, most commonly by adding new parameters. This is possible with distributed actors, however only in a limited fashion. Let us consider the previous `greet(_:)` method, and how now a new requirement forces the API to also accept _who_ we should greet. Implementation wise this could be moving from saying `"Hello!"` to `"Hello \(name)"`. 

The change in business logic is simple, however because we had published our API surface without this name parameter, we still need to keep supporting the "old version" of the method:

```swift
// API module @ v2

protocol Greeter: DistributedActor where ActorSystem: DistributedActorSystem<any Codable> {
  // available since v1
  distributed func greet(_: Greeting) -> String
  
  // available since v2
  distributed func greet(name: String, _: Greeting) -> String
}
```

A naive and supported today way of handling this is to just keep adding new methods overloading the existing greet method and adding the new functionality, like this:

```swift
// Server module @ v2
distributed actor HelloGreeter: Greeter {
  distributed func greet(_: Greeting) -> String { "Hello!" }
  distributed func greet(name: String, _: Greeting) -> String { "Hello \(name)!"}
}
```

In simple examples this is still manageable, but as the number of overloads and versions grow, this can become hard to maintain.

We'd prefer to be able to have one "latest" version of a distributed method, and have "legacy APIs" that can forward to the new implementation. 

## Proposed solution

### Evolving a distributed method with `@abi`

You evolve a distributed method by changing its signature and keeping each signature you have already shipped in an `@abi` attribute ([SE-0476](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0476-abi-attr.md)). The snippets in this proposal assume `typealias DefaultDistributedActorSystem = LocalTestingDistributedActorSystem` at module scope.

```swift
import Distributed

distributed actor HelloGreeter {
  @abi(distributed func greet(name: String) -> String) // the signature shipped in v1
  distributed func greet(name: String, surname: String? = nil) -> String {
    "Hello \(name) \(surname ?? "")"
  }
}
```

The method keeps a single implementation. The compiler gives it these entry points:

- `greet(name:surname:)` keeps its own mangled name. Code compiled against this version of `HelloGreeter` calls it and can pass a `surname`.
- A *compatibility entry point* uses the mangled name of `greet(name:)`. It calls `greet(name:surname:)` with the `name` it received and the default value of `surname`.

For a distributed method, each entry point also has its own remote call identifier. In a module named `M`, the identifiers are:

```
greet(name:)          $s1M12HelloGreeterC5greet4nameS2S_tYaKFTE
greet(name:surname:)  $s1M12HelloGreeterC5greet4name7surnameS2S_SSSgtYaKFTE
```

A client built against v1 sends the first identifier with one argument. The server runs the compatibility entry point, which calls `greet(name: name, surname: nil)`. A client built against v2 sends the second identifier with two arguments and reaches the implementation directly.

This proposal relaxes these rules of the SE-0476 implementation:

1. An `@abi` declaration may have fewer parameters than its declaration, if every parameter it leaves out has a default value. Such an `@abi` adds a compatibility entry point, and the declaration keeps its own mangled name.
2. A declaration may have more than one `@abi` attribute, one for each signature you have shipped. At most one of them may have the same parameters as the declaration. That one keeps its SE-0476 meaning and replaces the declaration's mangled name.

Today the compiler rejects both: a different number of parameters, and a second `@abi` as a duplicate attribute. SE-0476 itself only says that you never need more than one `@abi`.

The rules apply to all functions, because a library that evolves an ordinary function has the same problem. [Evolving regular functions](#evolving-regular-functions) describes that case.

### Remote calls need no runtime or wire changes

Today, `executeDistributedTarget` finds the target by its identifier and demangles the identifier to get the parameter count, the parameter types and the return type. The distributed accessor it finds then decodes one argument for each of its own parameters, in declaration order.

Each compatibility entry point has an identifier that describes exactly its own signature. The demangled types therefore always match the accessor that the lookup finds. As a result, nothing changes for distributed actor systems:

- The client side records exactly the arguments of the signature it was compiled against.
- The server side decodes generic substitutions and then arguments with `decodeNextArgument()`, as it does today.
- The runtime, the `DistributedActorSystem` protocols and the wire format stay the same.

Compatibility entry points are ordinary compiled code. The runtime looks up their accessor records the same way it looks up any distributed method, so the feature should also work on platforms whose Distributed runtime predates this proposal. We have not tested this.

Embedded Swift emits no accessor records. Instead, the compiler synthesizes one dispatch function for each distributed actor, with a branch for each identifier. Each compatibility entry point needs its own branch that decodes its own arguments.

### Evolving across several releases

You keep one `@abi` for every signature that clients may still use. The compatibility entry points pass arguments to the implementation by argument label, so you can add a new parameter at any position:

```swift
// v1
distributed actor HelloGreeter {
  distributed func greet(name: String) -> String {
    "Hello \(name)"
  }
}

// v2
distributed actor HelloGreeter {
  @abi(distributed func greet(name: String) -> String)
  distributed func greet(name: String, surname: String? = nil) -> String {
    "Hello \(name) \(surname ?? "")"
  }
}

// v3: `title` goes first
distributed actor HelloGreeter {
  @abi(distributed func greet(name: String) -> String)
  @abi(distributed func greet(name: String, surname: String?) -> String)
  distributed func greet(title: String? = nil, name: String, surname: String? = nil) -> String {
    "Hello \(title ?? "") \(name) \(surname ?? "")"
  }
}
```

On a v3 server, a v1 client sends `greet(name:)`. Its compatibility entry point calls `greet(title: nil, name: name, surname: nil)`. A v2 client sends `greet(name:surname:)`, and its compatibility entry point calls `greet(title: nil, name: name, surname: surname)`. A v3 client sends `greet(title:name:surname:)` and reaches the implementation directly.

A v2 client's `surname` never decodes as `title`, because every entry point decodes only the arguments its own signature declares. You can insert a parameter anywhere without changing how older clients' arguments decode.

If v3 drops the `@abi` for `greet(name:surname:)`, calls from v2 clients fail with "not found". The compiler cannot detect this, because it does not know which signatures you have shipped.

> **Open:** An API digester rule that compares a module against its previous release could report a distributed signature that disappeared without a matching `@abi`.

### Renaming methods and properties

An `@abi` with the same parameters as its declaration keeps its SE-0476 meaning. It replaces the mangled name, and with this proposal it also replaces the remote call identifier. You can use it to rename a distributed method or computed property without breaking clients:

```swift
distributed actor HelloGreeter {
  @abi(distributed func tpoInName() -> String) // the name shipped in v1
  distributed func typoInName() -> String { "hello" }

  @abi(distributed var oldTitle: String)
  distributed var title: String { "Dr" }
}
```

Clients built against v1 send the identifier of `tpoInName()`, and the server runs `typoInName()`. Clients built against v2 send the same identifier, because the renamed method has no other entry point.

> **Note:** With Swift 6.5, `@abi` on a distributed method changes its symbol name, but the remote call identifier still uses the method's own name. `@abi` on a distributed computed property crashes the compiler. This proposal makes `@abi` decide the remote call identifier in both cases.

You can rename a method and add parameters in the same release. The `@abi` below adds a compatibility entry point under the old name, because it has fewer parameters. The new declaration keeps its own name:

```swift
@abi(distributed func tpoInName(name: String) -> String)
distributed func typoInName(name: String, surname: String? = nil) -> String {
  "Hello \(name) \(surname ?? "")"
}
```

### Matching rules

The compiler checks every `@abi` attribute that has fewer parameters than its declaration against these rules:

- Every parameter of the `@abi` signature must match a parameter of the declaration with the same argument label and the same type. The compiler matches parameters with the same label in order.
- Every parameter of the declaration that the `@abi` signature leaves out must have a default value.
- The return type must be the same.
- The declaration may not add `async` or `throws`, because the compatibility entry point could not call it with the effects of the shipped signature.
- The generic signature must be the same.
- The declaration kind must be the same: a `func` evolves from a `func`, and a `var` evolves from a `var`.

These rules are stricter than SE-0476, which lets argument labels differ and lets the effects and the generic signature vary in compatible ways. The compatibility entry point matches parameters by label, so labels must stay the same.

These declarations, inside `HelloGreeter`, show the two new diagnostics:

```swift
@abi(distributed func greet(name: String, age: Int) -> String)
distributed func greet(name: String, surname: String? = nil, age: Int) -> String { "Hello \(name)" }
// ✅ ok, 'surname' has a default value

@abi(distributed func greet(name: String, age: Int) -> String)
distributed func greet(name: String, surname: String, age: Int) -> String { "Hello \(name)" }
// ❌ error: parameter 'surname' is not part of the signature in '@abi' and needs a default value

@abi(distributed func greet(name: String) -> String)
distributed func greet(fullName: String, surname: String? = nil) -> String { "Hello \(fullName)" }
// ❌ error: parameter 'name' in '@abi' has no matching parameter
```

When the number of parameters is the same, the existing SE-0476 checks already reject a changed parameter type, return type or generic signature.

> **Note:** This proposal does not support widening a parameter's type, for example from `Int32` to `Int64`. A future proposal could add this.

> **Open:** This proposal does not allow evolving a distributed computed property into a method with parameters. That would need a `var` in `@abi` on a `func` declaration.

### Protocols

You put the `@abi` attributes on the protocol requirement:

```swift
protocol Greeter: DistributedActor where ActorSystem: DistributedActorSystem<any Codable> {
  @abi(distributed func greet(name: String) -> String)
  distributed func greet(name: String, surname: String?) -> String
}

distributed actor HelloGreeter: Greeter {
  distributed func greet(name: String, surname: String? = nil) -> String {
    "Hello \(name) \(surname ?? "")"
  }
}
```

A client can call `greet` through two identifiers today. A client that knows the concrete type uses the identifier mangled against `HelloGreeter`. A client that resolves a `@Resolvable` protocol uses the identifier mangled against the generated `$Greeter` stub type. The compiler emits that accessor with the protocol, and it calls the witness through the witness table. Each `@abi` on the requirement needs a compatibility entry point in both places.

At the protocol level, the compiler cannot see the default value that the witness declares, and a protocol requirement cannot declare default arguments.

> **Open:** Where should the compatibility entry point at the protocol level get its default value? One option is to allow only Optional parameters, with `nil` as the default, in requirements. Another is to let the requirement declare the default.

### Source compatibility for conforming types

When a protocol requirement gains a parameter, existing conforming types no longer satisfy it:

```swift
// Client library, written against API library v1
distributed actor MockGreeter: Greeter {
  distributed func greet(name: String) -> String { "mock!" }
}

// After updating to API library v2:
// ❌ error: type 'MockGreeter' does not conform to protocol 'Greeter'
```

> **Open:** The compiler could accept a witness that matches one of the requirement's `@abi` signatures, with a warning, and synthesize the new signature from it. The synthesized witness would ignore any argument that the old signature does not have.

### Forward compatibility

A client built against a newer version can call a server that runs an older version. The client sends the identifier of the newest signature. The older server does not have that identifier, so the actor system reports a missing target. This is the same failure as calling a method that the server does not implement at all, and the server does not drop any argument without telling the client.

An actor system that wants to avoid these failures can version itself as a whole. It can refuse to connect to peers that are too old, or reject calls to them with a compatibility error.

### Code size

Each `@abi` with fewer parameters adds a forwarding function and the distributed thunk for it. Outside Embedded Swift it also adds a distributed accessor with its async function pointers, an accessor record and the identifier string. In Embedded Swift it adds a branch and its decoding code to the actor's dispatch function. You can remove an `@abi` once no client uses that signature anymore.

### Evolving regular functions

The same relaxation helps libraries built with library evolution. Today, adding a parameter to a public function breaks binaries that call the old signature, unless you write a forwarding function by hand:

```swift
// MyLibrary v2, today
public func greet(name: String, surname: String? = nil) -> String {
  "Hello \(name) \(surname ?? "")"
}

@abi(func greet(name: String) -> String)
@usableFromInline
func __greet_v1(name: String) -> String {
  greet(name: name, surname: nil)
}
```

With this proposal, you write:

```swift
// MyLibrary v2, with this proposal
@abi(func greet(name: String) -> String)
public func greet(name: String, surname: String? = nil) -> String {
  "Hello \(name) \(surname ?? "")"
}
```

An app built against v1 calls the symbol of `greet(name:)`, which v2 now exports as the compatibility entry point. An app built against v2 calls `greet(name:surname:)` and can pass a `surname`.

A compatibility entry point evaluates default values inside the library. A call to the function itself evaluates them in the caller, as it does today.

> **Open:** Default values such as `#fileID` or `#line` would report the library's location when a compatibility entry point evaluates them. The compiler could reject such defaults on parameters that an `@abi` leaves out.

> **Open:** SE-0476 prints `@abi` in module interfaces, with a `@_silgen_name` fallback for older compilers. Compatibility entry points need an equivalent.

> **Open:** The newest declaration could be `@export(implementation)` ([SE-0497](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0497-definition-visibility.md)). The library would then export only the original symbol, and each new release would not add a symbol that later releases must keep. The body would have to meet the `@inlinable` restrictions, and clients would keep the copy they compiled until you rebuild them. For distributed methods, this would not remove any compatibility entry point, because a client still sends the remote call identifier of the signature it was compiled against.

### Changing the mangling of parameter types in remote call identifiers

We also propose to fix a few minor yet easy to run into weaknesses of the currently used mangling scheme. These often show up _during development_ and hinder quick iteration with distributed actors while developing an app or service while keeping the other side of the communication running. This is often the case when e.g. developing a client/server system where we continue refactoring one of the sides and restarting the process (e.g. the client app), and while we refactor it, we notice that we made some mistake in a distributed method signature. It is nice to be resilient against such changes when possible, in order not to interrupt the developer's workflow with a full client _and_ service restart whenever such situation happens.

This change is independent of the `@abi` relaxation, and we could propose it on its own. `@abi` cannot express a class-to-struct change, because `@abi` requires parameter types to match, and here the class and the struct are the same declaration at different points in time.

#### Remove the parameter type kind information from the remote target identifier mangling

> **Note: This may have to be opt-in with a flag. Or we make it configurable using which mangling scheme we should use?**

In order to address the accidental breaking of wire protocol by changing a kind of a nominal type involved in a distributed method, we will drop the class/struct information from the mangling used by the runtime. This also matters in long term development, when some type was accidentally a reference type but should not have been, however one would hope these situations appear less frequently because, one would hope, the development team having a chance to review the code. Either way though, the ability to fix such mistakes on service boundaries is very important and we must provide support for it:

For example, if we have a greet accepting a `class` parameter:

```swift
// v1 API
final class Target: Codable {} 

protocol Greeter: DistributedActor where ActorSystem: DistributedActorSystem<any Codable> {
  distributed func greet(target: Target)
}
```

It should be possible to change this parameter type to a `struct` or perhaps an enum or even a `distributed actor` without breaking remote calls on this service boundary:

```swift
// v2 API
struct Target: Codable {} 

protocol Greeter: DistributedActor where ActorSystem: DistributedActorSystem<any Codable> {
  distributed func greet(target: Target)
}
```

Clients which issue calls using the `v1` declaration against servers hosting `v2`, as well as clients using a `v2` declaration making calls against a server hosting a `v1` declaration both are supported, because the extra information on the kind of the parameter's nominal type will be erased from the mangling.

In order to support previous Swift versions, it must be possible to accept a client using either version of API, compiled with an older version of Swift which _will include_ the type kind in the mangling, distributed method accessors are _still_ always emitted using both manglings, and we will provide a compiler flag to disable the "legacy support" when it is known that both sides of the communication are guaranteed to be on new-enough versions of Swift which can save some space in the binary.

##### Compatibility analysis

- Wire compatibility
  - Client "new" distributed runtime / Server "old" distributed runtime
    - :white_check_mark: mangling does not include class/struct information, server runtime retains 
  - Client "old" distributed runtime / Server "new" distributed runtime
    -  :warning: cannot use new mangling scheme, would result in not found methods
- Source compatibility
  - Client "new Swift" :arrow_right: Server "old Swift"
  - Client "old Swift" :arrow_right: Server "new Swift"
    - :white_check_mark: plain Swift semantics, changing class/struct usually has no impact on source
      - `inout` parameters are not allowed in `distributed` methods

## Open questions

- The SE-0476 implementation allows a single `@abi` per declaration and requires the same number of parameters. Both relaxations need agreement from the Language Steering Group.
- We have not yet changed SIL and IRGen to emit more than one entry point for a declaration, or the Embedded dispatch function to add a branch for each compatibility entry point.
- [Protocols](#protocols) leaves open where a compatibility entry point at the protocol level gets its default value.
- [Source compatibility for conforming types](#source-compatibility-for-conforming-types) leaves open whether the compiler should accept a witness that matches an older signature.
- [Evolving across several releases](#evolving-across-several-releases) leaves open whether the API digester should report a shipped signature that lost its `@abi`.
- [Evolving regular functions](#evolving-regular-functions) leaves open how to handle defaults such as `#fileID`, how module interfaces print compatibility entry points, and whether the newest declaration should be `@export(implementation)`.
- [Matching rules](#matching-rules) leaves open whether a computed property can evolve into a method.
- We have not checked whether a compatibility entry point's mangled name can collide with a real overload.

## Source compatibility

This proposal is purely source additive. Existing uses of `@abi` keep their meaning.

## ABI compatibility

This feature is intended to give libraries additional options to evolve APIs without breaking the corresponding ABIs.

A declaration with an `@abi` that has fewer parameters keeps its own mangled name. Each such `@abi` adds an entry point under the shipped name. Existing symbols stay, and the feature only adds new ones.

## Wire compatibility

Evolving a method with `@abi` needs no change to the wire format, the runtime or the actor system. Clients send the same identifiers and arguments they send today.

The mangling change for parameter types does affect wire compatibility. Switching outright to a mangling without class or struct information would break calls between processes built with older Swift versions and processes built with this proposal. The compiler therefore emits accessors under both manglings, as described above.

## Implications on adoption

The compiler emits the compatibility entry points into the module that declares the method. They need no new runtime support. A server built with a compiler that implements this proposal should accept calls from clients built with any earlier compiler.

## Future directions

### Falling back to an older entry point on the client

A client built against v3 that calls `greet(name:)` passes default values for `title` and `surname`. It could send the identifier of the oldest `@abi` signature that covers the arguments it supplies, so that older servers can still answer. The client would have to compare each argument with its default value, and that check is only cheap for `nil`.

### Consider support for removing optional parameters

Today you cannot stop sending a parameter that another parameter replaces. You can document that `name` is no longer used, but clients still send it:

```swift
distributed actor HelloGreeter {
  distributed func greet(name: String?, age: Int) -> String { "Hello" }
}
```

A compatibility entry point could accept a parameter that the declaration no longer has and ignore it:

```swift
distributed actor HelloGreeter {
  @abi(distributed func greet(name: String?, age: Int) -> String)
  distributed func greet(age: Int, firstName: String = "", secondName: String? = nil) -> String {
    "Hello \(firstName)"
  }
}
```

Clients built against the old signature keep working, and new clients no longer send `name`. Ignoring an argument without telling the caller changes behavior, so the declaration would need to opt in explicitly.

## Alternatives considered

### A separate `@Evolving` attribute

The previous revision of this proposal introduced `@Evolving(<baseline signature>)`, and every version of a method sent the baseline's remote call identifier. That design needs more changes than the one proposed here:

- The runtime takes the parameter count and types from the identifier, so it would decode the baseline's arguments only. It would need to read them from the target accessor instead. The decoder would also need a way to report that the client sent no more arguments.
- Every version shares one identifier, so a parameter inserted in the wrong position decodes into the wrong parameter without an error. Stacking several `@Evolving` attributes was the only way to let the compiler check the order.
- A server running an older version ignores arguments that a newer client sends, without an error.
- It adds an attribute that overlaps with `@abi`.

### One identifier for every version, with relaxed `@abi`

A variation of the previous alternative spells the baseline with `@abi` instead of `@Evolving`, and keeps a single identifier for every version. It still needs the runtime and decoder changes, and it still decodes by position. It also gives `@abi` a different meaning for distributed declarations only, because the native symbol could not use the baseline's mangling when the parameter counts differ.

### Stable names

A distributed method could declare a short name, such as `@StableName("greet")`, to use as its remote call identifier. The [Swift Erlang actor system](https://github.com/otp-interop/swift-erlang-actor-system) implements this with macros today. Stable names shorten identifiers and help with interoperability. They cannot express overloads, and they do not help when you add parameters. A separate proposal could add them.

### Force "Request/Response" message style as only way of evolving remote calls

We could do nothing and just document how very fragile the remote call identifiers are. Once published, a distributed method can never change in any way.

We could encourage developers to adopt an RequestObject / ResponseObject style, similar to other messaging systems which fully embrace their *message* based nature (e.g. Akka, gRPC) rather than a more *procedure* based nature (e.g. Thrift, Orleans), which would force developers to alway adopt the following shape for distributed calls:

```swift
distributed func hello(request: HelloRequest) -> HelloResponse { ... }

struct HelloRequest: Codable { ... } 
struct HelloResponse: Codable { ... } 
```

Such shape reverts the expressive nature of 

This is not acceptable because versioning and API evolution is just a fundamental problem of distributed system programming, on however small or large scale, and as a core language feature aiming to simplify this problem space for developers distributed actors _must_ provide a good story for api evolution and versioning.

The necessity of this can be witnessed when comparing to any other popular RPC library where API evolution often are at the forefront of the library's design philosophy. E.g. protocol buffers handle this via an "[all fields are optional](https://protobuf.dev/programming-guides/dos-donts/)" approach which makes it possible to easily drop not-used-anymore values and keep evolving messages this way. Other actor runtimes such as Akka leave the versioning to the [underlying serialization layer](https://doc.akka.io/docs/akka/current/serialization.html) (e.g. protocol buffers), or choose to version the entire DistributedActor which is [how Grains are versioned in Orleans](https://learn.microsoft.com/en-us/dotnet/orleans/grains/grain-versioning/grain-versioning).

In theory we could say distributed actors don't offer any evolution mechanisms and force developers to adopt other message serialization mechanisms such as Google Protocol Buffers and force developers to only write distributed methods which have a single parameter which is "the message" that is then defined using an external IDL file and source generate the message. This goes against the goal of distributed actors' seamless integration into the developer workflow without breaking out of the Swift-first workflow.

If a developer and actor system implementation wanted to make this the way they handle messaging, this is possible to do today, and a system can require that a distributed method has only a single parameter, and have an `SerializationRequirement` that enforces e.g. the use of protocol buffers. Other than this providing a less than optimal developer experience -- reducing distributed actors to prior legacy systems like with bad usability, this is not a viable route if distributed actors are to become more widely adopted on platforms with specific code-size and serialization requirements and thus we cannot say this is the only route.

### Disable overloads of distributed methods entirely & use basic name mangling

This would be a source breaking and quite disruptive change, however it would mean that we could for example use just the base name of a distributed method as its identifier, and then for example special-treat any optional parameter as being allowed to be "missing" from incoming calls.

This is somewhat similar to Thrift's method of evolution, where one may add `optional` parameters and if they are missing they are simply defaulted to nil on the recipient server.

This change would be wire protocol breaking, or we would have to maintain both identifiers for the foreseeable future, as we would only identify methods using their base name. It would make distributed methods limited and unable to provide overloads which may or may not be acceptable.

As for API evolution, the same mechanisms as discussed above would have to be employed. Only adding optional fields would be supported and we could special handle `Value?` optionals specifically, however any other new parameter must have a defaulted value or we would have to fail at runtime when receiving an invocation that is missing a value:

```swift
// caller
dist.hello(name: "Caplin")

// recipient "v2" declaration
distributed func hello(name: String, surname: String)
// ❌ fail at runtime, attempt to 'decodeNextArgument' for surname and fail

distributed func hello(name: String, surname: String = "")
// ✅ don't provide value for surname, use the default

distributed func hello(name: String, surname: String, age: Int = 23)
// ❌ problematic, on one hand, this can fail with "not enough arguments"
// but 
```

This is similar to Thrift's versioning style, without the ability to remove fields and being order sensitive.

### Tagged fields

Some RPC systems choose to "tag" fields which are then used to transfer the numbered identifiers rather than names of fields. A number may not be repeated and fields may be removed if they were optional. For forward compatibility, it is possible to ignore incoming parameters if their ID are not known, such are simply discarded.

This idea would result in the following syntax:

```swift
distributed func hello(
  name: @FieldID(1) String, 
  surname: @FieldID(2) String
) -> String
```

Functions without tags cannot be backwards compatible, so you'd have to opt-in immediately expecting future evolution of an API which is a problematic downside of this approach.

### Server-side distributed method resolution

In this way we send over all labels and types, and based on that we perform RUNTIME overload resolution...

Seems too hardcore and overhead on the wire protocol.

### Version and per-instance-#availability

Some form of negotiating library version along with metadata on every distributed method would be possible, but after considering the implications we find that it does not help in actual evolution of APIs.

If we were to extend availability with feature to allow arbitrary version numbers, we could "version" APIs like this:

```swift
protocol Greeter: DistributedActor where ActorSystem: DistributedActorSystem<any Codable> {
  // "always available if you have the Greeter protocol"
  // Implicitly "version 1" / "baseline"
  distributed func greet() -> String

  @available(version: 2)
  distributed func greet(name: String) -> String
}
```

This approach attempts to prevent calling "not found" methods, and comes at a large cost of pre-exchanging information about available versions.

Client code utilize an extended version of availability checking that is instance specific:

```swift
if #available(greeter, version: 2) { // problematic (!)
  try await greeter.greet(name: "Caplin") // was available from "v2"
} else {
  // fallback
  try await greeter.greet() // baseline / "v1" is always available
}
```

Which is a pattern familiar to anyone who has worked with _platform availability_ (i.e. "if on macOS version higher than ..."). Implementing such check, however, is most difficult in a distributed system: it assumes prior knowledge **before** we attempt to send the message (!). This requires us to pre-exchange information between the server and the client. 

This is problematic in practice, because how and *when* would we obtain this "available versions" information?

#### Option 1) During actor system start and connection establishment exchange _all_ available version information

We could, in theory, force an actor system which intends to use versioning in this scheme, to eagerly send all information about available actors and versions upon first connection. A naive implementation could be entirely eager during actor system creation:

```swift
let system = try await MyActorSystem("localhost:7337") // forced to eagerly connect
//  [client] ----------------------> [server]
//           HELLO
//           <---------------------- ACK HELLO
//           Greeter @ v2
//           Another @ v3
//           SomethingElse @ v1
//           AnotherSomethingElse @ v4
//           ...

let resolved = try $Greeter.resolve(id, using: system) // create proxy
```

This approach would effectively force implementations into a "heavy handshake" before any communication can take place. And this would be forced to transfer _all_ distributed actor versions it knows about in the server (!). Aside from the tricky implementation: we'd have to offer an API to the system that effectively inspects runtime information and offers this information back to the system, for it to include it in the handshake (this is possible to implement).

A heavy handshake is something many systems are actively working to avoid – it adds an extra roundtrip and therefore delays time-to-interactive of the network communication. For some systems, which aim to minimize the time-to-interactive initial delay of communication such additional handshake might be unacceptable.

For some systems this might not be possible to implement. because connections are established *lazily* depending on identifiers. A typical identifier can include the host or process identifier of the target we want to communicate with:

```swift
let resolved = try $Greeter.resolve(id: "<host|pid>/Greeter", using: system) // create proxy
try await resolved.test() // connection established HERE, lazily (!)
```

Connections are frequently established lazily, on first message exchange, and such systems do not even know the number of connections they will maintain until the IDs are resolved, in other words: not during ActorSystem creation time. This is on purpose, to keep system setup "light" and only activate resource usage once they are required.

This means that the following check this alternative would rely on, cannot be reliably implemented unless we force it to be asynchronous:

```swift
// ❌ cannot reliably work, we may not have enough information to answer this question *synchronously*
if #available(greeter, version: 2) { 
  try await greeter.greet(name: "Caplin") // connection establishment COULD happen here
}
```

#### Option 2) Asynchronous per-instance #available

We could make this model work if we made the `#available` asynchronous, and it would work as follows:

```swift
// works, but forces pre-flight message
if try await #available(greeter, version: 2) { // forces connection, and pre-flight message on "first time" per actor type
  try await greeter.greet(name: "Caplin")
}
```

For completeness, the `#available` effectively would be a macro that takes the shape of something like:

```swift
protocol PerInstanceAvailabilityChecking { 
  associatedtype Base: DistributedActor
  // FIXME: 🫣 Our friend the problematic "protocol requirement with associatedtype"
  func checkAvailability<Instance: Base>(instance: Base, version: Int) async throws -> Bool
}

extension MyActorSystem { 
  func checkAvailability<Instance: Base>(instance: Instance, version: Int) async throws -> Bool {
    if let connection = self.connections(instance) {
      if let remoteVersion = self.versionsCache[(connection, Base.self)] {
        return version <= remoteVersion
      } else {
        // need to make a remote roundtrip to get the information
        let v = try await connection.getVersion(Base.self) // ⚠️ distributed call
        self.versionsCache[(connection, Base.self)] = v
        return version <= v
      }
    } else {
      let connection = try await self.connect(instance.id) // force connection establishment
      // need to make a remote roundtrip to get the information (could be in handshake)
      let v = try await connection.getVersion(Base.self) // ⚠️ distributed call
      self.versionsCache[(connection, Base.self)] = v
      return version <= v
    }
  }
}
```

So it is implementable, however again, we'd be forcing first-message per connection/type to make an roundtrip to just check if we're able to communicate at all – in order to complete the `#available()` check.

#### Semantics Discussion

We should discuss if this provides enough value, and how it relates to versioning and protocol evolution to decide if it's worth implementing or not.

This feature would **not** provide any support in evolving APIs. It only extends availability guards to remote calls, and effectively can prevent calls to not-implemented on remote side methods. In distributed systems, RPC or just plain HTTP in general, making a call and getting a "404 Not Found" equivalent response is not uncommon, nor is it catastrophic. Unlike guarding @availability within the same address space, attempting to call a non existent method is not a dramatic problem that _must_ be avoided at any cost. 

Implementation approaches to enable this compiler assisted "is this method available?" semantics would necessarily force before-remote-call message exchanges, which forces additional roundtrip messages (which may, depending on transport and network conditions account for hundreds of milliseconds of delays). Such additional delays are often not acceptable for many systems, where most effort is spent on minimizing the number of round trips (RTT, Round Trip Time) in order to minimize time-to-interactive delays. 

We conclude that *forcing* systems into additional round trips is not a viable direction.

#### Necessary features for this approach are enabling Server Reflection, but not Evolution

This feature however does seem more similar to a different useful but optional capability of RPC systems which is "server reflection" (e.g. [gRPC Reflection](https://grpc.io/docs/guides/reflection/)), which gives a client the ability to inspect the capabilities of a server. The Option 1) approach effectively requires a server to be able to list all distributed actors and their versions; this is a building block for server reflection.

Reflection is useful in debugging services, but cannot be used in public facing APIs, quoting gRPC:

> Reflection is *not* automatically enabled on a gRPC server. The server author must call a few additional functions to add a reflection service. 
>
> If your gRPC API is accessible to public users, you may *not* want to expose the reflection service, as you may consider this a security issue. 

#### Compatibility Analysis Table

| Client    | API                                                          | Server                                                       | Compatibility |
| --------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------- |
| Client@v1 | v1: <br />greeter(name: String)                              | API@v1: greeter(name: String)                                | ✅ Baseline    |
|           | v2: <br />greeter(name: String)<br />greeter(name: String, surname: String) | greeter(name: String)<br />@available(2) greeter(name: String) |               |
|           |                                                              |                                                              |               |


## Revisions

- 1.0
  - Initial revision
- 1.1
  - This revision replaces `@Evolving` with two relaxations of `@abi`. An `@abi` may have fewer parameters, which adds a compatibility entry point, and a declaration may have more than one `@abi`.
  - It describes protocols, renaming, forward compatibility, code size and regular functions under the new design, and it lists the open questions.
  - It moves the parameter type mangling change into its own section.