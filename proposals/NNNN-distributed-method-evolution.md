# Distributed Method Evolution

* Proposal: [SE-NNNN](NNNN-distributed-method-evolution.md)
* Authors: [Konrad 'ktoso' Malawski](https://github.com/ktoso), [Pavel Yaskevich](https://github.com/xedin)
* Review Manager: TBD
* Status: **Implementation in progress**
* Implementation: Prototype branches behind experimental features `ABICompatibilityEntryPoints` and `DistributedKindlessTargetMangling` (PR link TBD)
* Review: TBD

> **Draft status:** Compiler prototypes implement the core of this proposal behind experimental features `ABICompatibilityEntryPoints` and `DistributedKindlessTargetMangling`. The prototypes cover `@abi` controlling remote call identifiers on distributed methods and computed properties, multiple `@abi` attributes on one declaration, compatibility entry points for functions, methods, resilient actor methods, distributed methods, and distributed protocol requirements, Embedded Swift dispatch, module interfaces, and kind-erased parameter mangling with the `TypeDecoder.h` runtime update.
>
> Several behaviors specified in this document differ from the current prototypes:
>
> - The prototype matches compatibility `@abi` parameters greedily by argument label without type-aware backtracking for omitted defaulted parameters.
> - The prototype does not yet emit forwarding default-argument generators for matched defaulted parameters on regular resilient functions.
> - For protocol requirement `@abi` attributes, the prototype passes `nil` on the `$Protocol` stub path, whereas on the concrete actor path it uses the witness's default expression when present.
> - The `DistributedKindlessTargetMangling` prototype enables server dual-registration and client erased emission together, without a separate client opt-in flag or a flag to omit kinded records.
>
> Prototype tests cover macOS arm64 tests for these areas and resilient binary-compatibility runs. Other platforms, older shipping runtimes, `@objc` methods, and the full Swift test suite remain untested.

## Introduction

Distributed actors express network APIs as ordinary Swift methods and protocols. The runtime identifies each remote call by Swift's mangled name for that method's distributed thunk. That identifier encodes every parameter label, every parameter type, and the kind of every nominal type in the signature. As a result, adding a defaulted parameter or refactoring a parameter type from a `class` to a `struct` breaks wire compatibility with already-deployed peers.

This proposal extends `@abi` ([SE-0476](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0476-abi-attr.md)) so a single declaration can carry one `@abi` attribute for each shipped signature with fewer parameters. Each attribute emits a *compatibility entry point* that forwards to the current implementation with default values. This proposal also describes an independent mangling change that erases the nominal type kind (`class`, `struct`, or `enum`) from distributed target identifiers. Refactoring a `class` payload to a `struct` then keeps the same identifier on the wire.

## Motivation

Distributed systems rarely upgrade every client and server at the same instant. Older clients keep sending requests to upgraded servers while new clients adopt added parameters. Swift's distributed actor model lets you write remote interfaces directly in Swift without external Interface Definition Languages. Coupling remote call identifiers to Swift's full ABI mangling complicates evolving a published API.

### Adding parameters without accumulating overloads

Suppose you publish a `Greeter` service in v1:

```swift
// API module v1
import Distributed

public struct Greeting: Codable, Sendable {
  public var text: String
}

public protocol Greeter: DistributedActor
  where ActorSystem: DistributedActorSystem<any Codable>
{
  distributed func greet(name: String, greeting: Greeting) -> String
}

public distributed actor HelloGreeter: Greeter {
  public typealias ActorSystem = LocalTestingDistributedActorSystem

  public distributed func greet(name: String, greeting: Greeting) -> String {
    "\(greeting.text), \(name)"
  }
}
```

In v2, you want `greet` to accept an optional `surname` parameter so callers can personalize the response and v1 clients keep working. Changing `greet(name:greeting:)` in place changes its mangled remote call identifier, so calls from v1 clients fail with a missing-target error. Today, you must keep the v1 method and add an overload:

```swift
// API module v2 (today)
import Distributed

public protocol Greeter: DistributedActor
  where ActorSystem: DistributedActorSystem<any Codable>
{
  distributed func greet(name: String, greeting: Greeting) -> String
  distributed func greet(name: String, surname: String?, greeting: Greeting) -> String
}

public distributed actor HelloGreeter: Greeter {
  public typealias ActorSystem = LocalTestingDistributedActorSystem

  public distributed func greet(name: String, greeting: Greeting) -> String {
    greet(name: name, surname: nil, greeting: greeting)
  }

  public distributed func greet(
    name: String,
    surname: String?,
    greeting: Greeting
  ) -> String {
    let fullName = surname.map { "\(name) \($0)" } ?? name
    return "\(greeting.text), \(fullName)"
  }
}
```

Across several releases, every conforming actor accumulates forwarding overloads. Those overloads stay visible in source completion, risk ambiguity if you add default arguments, and force you to maintain boilerplate for every historical version of the API. Libraries built with library evolution face the same problem when you add a defaulted parameter to an ordinary public function. Keeping binary compatibility today requires writing a `@usableFromInline` forwarder annotated with `@abi` by hand.

### Refactoring a parameter type between `class` and `struct`

Swift's mangling encodes whether a nominal type is a `class` (`C`), a `struct` (`V`), or an `enum` (`O`). Suppose v1 declared `Greeting` as a `final class`:

```swift
// API module v1
public final class Greeting: Codable, Sendable {
  public let text: String
  public init(text: String) { self.text = text }
}
```

If v2 changes `Greeting` to a `struct` with the same `Codable` stored properties, the serialized bytes on the wire stay identical. Yet the mangled remote call identifier changes from `...8GreetingC...` to `...8GreetingV...`. A v1 client calling a v2 server fails with a missing-target error even though both peers encode and decode the same bytes.

## Proposed solution

### Evolving methods with relaxed `@abi`

You evolve a method by updating its signature in place and recording each previously shipped signature in an `@abi` attribute ([SE-0476](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0476-abi-attr.md)). The snippets below assume `import Distributed` and `typealias DefaultDistributedActorSystem = LocalTestingDistributedActorSystem` at module scope, and omit the `greeting: Greeting` parameter for brevity where it is not under discussion.

```swift
distributed actor HelloGreeter {
  @abi(distributed func greet(name: String) -> String) // shipped in v1
  distributed func greet(name: String, surname: String? = nil) -> String {
    let fullName = surname.map { "\(name) \($0)" } ?? name
    return "Hello, \(fullName)"
  }
}
```

The method keeps a single implementation. The compiler emits these entry points:

- The declaration `greet(name:surname:)` keeps its own mangled name. Callers compiled against v2 invoke it directly and can pass a `surname`.
- A *compatibility entry point* uses the mangled name of `greet(name:)`. It forwards `name` and the current default value of `surname` to `greet(name:surname:)`.

For a distributed method, each entry point also gets its own remote call identifier. In a module named `M`, the identifiers are:

```text
greet(name:)          $s1M12HelloGreeterC5greet4nameS2S_tYaKFTE
greet(name:surname:)  $s1M12HelloGreeterC5greet4name7surnameS2S_SSSgtYaKFTE
```

A v1 client sends the first identifier with one argument. The server runs the compatibility entry point, which calls `greet(name: name, surname: nil)`. A v2 client sends the second identifier with two arguments and runs the implementation directly.

This proposal relaxes these SE-0476 restrictions:

1. An `@abi` attribute on a function or method may declare fewer parameters than the declaration it attaches to, if every omitted parameter has a default value (or has an `Optional` type on a `distributed` protocol requirement). That `@abi` emits a compatibility entry point under the shipped name. The declaration keeps its own mangled name.
2. A declaration may carry multiple `@abi` attributes, one for each shipped signature. At most one attribute may have the same parameter count as the declaration. That attribute keeps its SE-0476 meaning and replaces the declaration's mangled name.

Each compatibility entry point carries an identifier that describes its own signature exactly. When `executeDistributedTarget` demangles an incoming identifier, the parameter count, parameter types, and return type match the accessor it finds. Compatibility entry points require no changes to `DistributedActorSystem`, invocation decoders, wire formats, or the Distributed runtime.

### Evolving across multiple releases

You keep one `@abi` attribute for every signature that deployed clients may still call. Compatibility entry points match parameters by argument label, so you can insert a new defaulted parameter at any position. The snippet below shows three separate versions of `HelloGreeter`:

```swift
// Version 1
distributed actor HelloGreeter {
  distributed func greet(name: String) -> String {
    "Hello, \(name)"
  }
}

// Version 2
distributed actor HelloGreeter {
  @abi(distributed func greet(name: String) -> String) // shipped in v1
  distributed func greet(name: String, surname: String? = nil) -> String {
    let fullName = surname.map { "\(name) \($0)" } ?? name
    return "Hello, \(fullName)"
  }
}

// Version 3: `title` is inserted before `name`
distributed actor HelloGreeter {
  @abi(distributed func greet(name: String) -> String) // shipped in v1
  @abi(distributed func greet(name: String, surname: String?) -> String) // shipped in v2
  distributed func greet(
    title: String? = nil,
    name: String,
    surname: String? = nil
  ) -> String {
    let parts = [title, name, surname].compactMap { $0 }
    return "Hello, \(parts.joined(separator: " "))"
  }
}
```

On a v3 server, a v1 client calls `greet(name:)` and reaches `greet(title: nil, name: name, surname: nil)`. A v2 client calls `greet(name:surname:)` and reaches `greet(title: nil, name: name, surname: surname)`. A v3 client calls `greet(title:name:surname:)` directly. A v2 client's `surname` argument never decodes into `title`, because every entry point decodes only the arguments in its own signature.

### Renaming distributed methods and computed properties

An `@abi` attribute with the same parameter count as its declaration keeps its SE-0476 meaning and replaces the declaration's mangled name. Under this proposal, it also replaces the remote call identifier on distributed methods and distributed computed properties:

```swift
distributed actor HelloGreeter {
  @abi(distributed func tpoInName() -> String) // shipped in v1
  distributed func typoInName() -> String { "Hello" }

  @abi(distributed var oldTitle: String) // shipped in v1
  distributed var title: String { "Dr" }
}
```

All clients send the identifier of `tpoInName()` or `oldTitle`. The server runs `typoInName()` or `title`.

You can also rename a method and add parameters in the same release. Because the `@abi` attribute below has fewer parameters than the declaration, it adds a compatibility entry point under the old name, and the new declaration keeps its own name:

```swift
// Version 2: renamed from `tpoInName(name:)` and gained `surname`
distributed actor HelloGreeter {
  @abi(distributed func tpoInName(name: String) -> String) // shipped in v1
  distributed func typoInName(name: String, surname: String? = nil) -> String {
    let fullName = surname.map { "\(name) \($0)" } ?? name
    return "Hello, \(fullName)"
  }
}
```

### Evolving regular functions in libraries

Libraries compiled with library evolution face the same boilerplate when you add a defaulted parameter to a public function. Today you must write a hidden forwarding function by hand:

```swift
// Library module v2 (today)
public func greet(name: String, surname: String? = nil) -> String {
  let fullName = surname.map { "\(name) \($0)" } ?? name
  return "Hello, \(fullName)"
}

@abi(func greet(name: String) -> String)
@usableFromInline
internal func __greet_v1(name: String) -> String {
  greet(name: name, surname: nil)
}
```

With this proposal, you declare the compatibility entry point directly on `greet`:

```swift
// Library module v2 (proposed)
@abi(func greet(name: String) -> String)
public func greet(name: String, surname: String? = nil) -> String {
  let fullName = surname.map { "\(name) \($0)" } ?? name
  return "Hello, \(fullName)"
}
```

Binaries built against v1 link against the compatibility entry point exported under the v1 symbol. Binaries built against v2 call `greet(name:surname:)` directly.

### Kind-erased parameter mangling for distributed targets

As an independent change (which could also be proposed separately), the compiler can erase nominal type kinds (`C`, `V`, `O`) to Swift's existing `XY` ("other nominal type") mangling inside distributed target signatures. In module `M`, changing `Greeting` from `final class Greeting` to `struct Greeting` yields the same kind-erased identifier for `HelloGreeter.greet(name:greeting:)`:

```text
class Greeting   $s1M12HelloGreeterC5greet4name8greetingS2S_AA8GreetingCYaKFTE
struct Greeting  $s1M12HelloGreeterC5greet4name8greetingS2S_AA8GreetingVYaKFTE
kind-erased      $s1M12HelloGreeterC5greet4name8greetingS2S_AA8GreetingXYYaKFTE
```

Servers register both the kinded identifier and the kind-erased identifier for the same accessor. Existing clients continue to work. Upgraded clients can adopt kind-erased identifiers once their target servers support them.

## Detailed design

### Grammar and `@abi` roles

The grammar of `@abi` is unchanged from SE-0476. This proposal lifts the parser's single-attribute restriction so a declaration may carry any number of `@abi` attributes.

Using SE-0476's terminology, the compiler classifies each `@abi` attribute on a declaration solely by comparing its parameter count against the API-providing declaration. It ignores argument labels during classification:

- A same-arity `@abi` has the same parameter count as the declaration. At most one same-arity `@abi` is allowed per declaration. It retains its SE-0476 role: it replaces the declaration's mangled name, and for `distributed` methods and computed properties it also determines the remote call identifier.
- A fewer-arity `@abi` has strictly fewer parameters than the declaration. A declaration may carry any number of fewer-arity `@abi` attributes. None of them replaces the declaration's own ABI role. Each one synthesizes an ABI-only compatibility entry point that forwards to the declaration's effective symbol (the same-arity `@abi` symbol if one exists, or the declaration's own symbol otherwise).
- The compiler rejects any `@abi` attribute with more parameters than the declaration.

Attribute order on the declaration does not affect behavior. Suppose v2 placed a same-arity `@abi(distributed func tpoInName(name: String) -> String)` on `typoInName(name:)` so its symbol stayed pinned to `tpoInName`. If v3 adds a defaulted `surname` parameter to `typoInName`, that existing `@abi` now has fewer parameters and becomes a compatibility entry point for v1 and v2 callers, while `typoInName(name:surname:)` takes its own new symbol. If you also want v3's own symbol to stay pinned under `tpoInName`, add a same-arity `@abi(distributed func tpoInName(name: String, surname: String?) -> String)`.

### Matching rules for compatibility entry points

Every fewer-arity `@abi` attribute must follow SE-0476's rules for omitted non-ABI aspects (such as omitting access control, `@available`, and default argument expressions inside `@abi`) plus the rules below.

#### Supported declaration kinds

You can apply fewer-arity `@abi` attributes only to non-accessor `func` declarations: free functions, `struct` and `enum` methods (including `mutating` and `static`), `final` class methods, actor and `distributed actor` methods, protocol extension methods, and `distributed` protocol requirements.

The compiler rejects fewer-arity `@abi` attributes on these declarations:

- Initializers, subscripts, and property accessors, because they use specialized allocator and accessor entry conventions that this proposal does not cover.
- Overridable (non-final) class methods, because a compatibility entry point cannot dispatch through subclass overrides that do not exist for the old signature, and subclasses cannot override an ABI-only declaration.
- Non-distributed protocol requirements, because adding a parameter to a resilient protocol requirement changes the witness table layout for separately compiled conformers unless default witnesses are synthesized.

On `@objc` Swift methods, a compatibility entry point exports only the Swift symbol and does not synthesize an Objective-C selector.

The compiler emits compatibility entry points as non-inlinable ABI symbols inside the defining module. They use the same linkage as the declaration (`public` or `@usableFromInline`). You cannot attach a fewer-arity `@abi` to an `@_alwaysEmitIntoClient` declaration because it has no library symbol to forward to. On a `@backDeployed` declaration, `@backDeployed` applies only to the API declaration, and the compatibility entry point remains a normal library symbol.

#### Base name and parameter matching

The base name of a fewer-arity `@abi` signature may differ from the declaration's base name.

The compiler binds the `@abi` parameter list to the declaration's parameter list using Swift's call-argument matching rules:

1. Each `@abi` parameter matches a distinct declaration parameter with the same argument label (empty label `_` matches `_`) and a call-compatible type under SE-0476.
2. Parameters sharing the same argument label bind in left-to-right order. A defaulted declaration parameter is skipped only when a later required parameter needs that argument, or when the types differ. Parameters with distinct labels may appear in any order.
3. Every declaration parameter left unmatched must have a default value (except on `distributed` protocol requirements; see [Protocol requirements and witnesses](#protocol-requirements-and-witnesses)).

Using Swift's call-argument matching order preserves the common pattern of appending a defaulted unlabeled parameter to a function whose earlier unlabeled parameter also has a default:

```swift
// v1 shipped `greet(_ name: String = "Caplin") -> String`
// v2 appends `_ surname: String = ""`
@abi(func greet(_ name: String) -> String)
public func greet(_ name: String = "Caplin", _ surname: String = "") -> String {
  surname.isEmpty ? "Hello, \(name)" : "Hello, \(name) \(surname)"
}
// ok: `_` binds to `name`, matching source calls like `greet("Caplin")`
```

Because compatibility entry points match parameters by argument label, you cannot rename an argument label and add a parameter in the same fewer-arity `@abi` attribute.

These declarations inside `HelloGreeter` show valid matching and the diagnostics:

```swift
@abi(distributed func greet(name: String, greeting: Greeting) -> String)
distributed func greet(
  name: String,
  surname: String? = nil,
  greeting: Greeting
) -> String {
  let fullName = surname.map { "\(name) \($0)" } ?? name
  return "\(greeting.text), \(fullName)"
}
// ok: `surname` has a default value

@abi(distributed func greet(name: String, greeting: Greeting) -> String)
distributed func greet(
  name: String,
  surname: String,
  greeting: Greeting
) -> String {
  "\(greeting.text), \(name) \(surname)"
}
// error: parameter 'surname' is not part of the signature in '@abi' and needs a default value

@abi(distributed func greet(name: String) -> String)
distributed func greet(fullName: String, surname: String? = nil) -> String {
  "Hello, \(fullName)"
}
// error: parameter 'name' in '@abi' has no matching parameter
```

#### Parameter conventions, ownership, and variadics

Each matched parameter pair must satisfy SE-0476's parameter call-compatibility checks. For regular functions (distributed methods disallow `inout` and require serializable parameters), forwarding imposes these concrete rules:

- `inout` parameters forward by address (`&arg`). An omitted parameter cannot be `inout` because `inout` parameters cannot have default values.
- `@autoclosure` parameters forward by invoking the closure (`arg()`) when passed to an `@autoclosure` declaration parameter. A plain closure parameter in `@abi` matching an `@autoclosure` declaration parameter also forwards `arg()`.
- `borrowing` and `consuming` modifiers may differ only where SE-0476 allows and the parameter type is `Copyable`. For `~Copyable` types, ownership modifiers must match so forwarding introduces no copy.
- A `sending` parameter in `@abi` may forward to a non-`sending` declaration parameter. A non-`sending` parameter in `@abi` cannot forward to a `sending` declaration parameter because the compatibility entry point cannot prove region isolation.
- You cannot use variadic parameters (`T...`) or parameter packs (`each T`) in a compatibility `@abi` signature, nor can a compatibility `@abi` omit a variadic parameter or parameter pack.

#### Default argument restrictions

A compatibility entry point evaluates omitted parameters' default values inside the declaring module using the declaration's current default expressions. Direct calls evaluate default values at the call site. You cannot omit a parameter whose default value is a magic identifier (`#file`, `#fileID`, `#filePath`, `#function`, `#line`, `#column`, `#dsohandle`), `#isolation`, or a freestanding expression macro. This avoids substituting the library's source location or isolation for the caller's. Caller-context defaults stay valid on parameters that the `@abi` signature keeps, because callers supply those arguments themselves.

Default expressions on omitted parameters must also compile in the compatibility entry point's isolation and availability context. The compiler rejects a fewer-arity `@abi` if an omitted parameter's default expression requires actor isolation incompatible with the compatibility entry point (such as a `@MainActor` default evaluated inside a nonisolated entry point under SE-0411), or if an omitted parameter's type or default expression requires newer platform `@available` versions than the declaration's original availability.

#### Return type, effects, isolation, and generics

The return type must satisfy SE-0476 return-type compatibility with the declaration.

The declaration may drop `async` or `throws` relative to the `@abi` signature, because a compatibility entry point can be `async` or `throws` and call a synchronous or non-throwing implementation. The compiler rejects adding `async` or `throws` on the declaration relative to `@abi`. That rule applies to `distributed` methods too, because a `distributed` method also has a local Swift entry point invoked on the actor's isolation with its declared effects. `throws` and `rethrows` remain interchangeable under SE-0476. When both signatures throw, their thrown error types (`throws(E)`) must match.

Actor isolation modifiers (`nonisolated`, `nonisolated(nonsending)`, `@concurrent`, `isolated` parameters, and actor-isolated `self`) must match under SE-0476 so the compatibility entry point uses the same calling convention and isolation boundary as the declaration.

The generic signature must satisfy SE-0476 compatibility. An omitted parameter cannot introduce a new generic parameter or an opaque `some P` parameter, because doing so changes the declaration's generic signature.

#### Redeclaration and collision checking

Each compatibility entry point participates in ABI redeclaration checking in the declaration's context, as SE-0476 checks ABI-only declarations. Colliding with an existing overload, with another `@abi` attribute on the same declaration, or with the declaration's own symbol is a compile-time error.

### Distributed calls and remote identifiers

#### Same-arity `@abi` on distributed declarations

Since SE-0476 (Swift 6.2), placing `@abi` on a `distributed func` changed its native symbol name and left its remote call identifier derived from the API name, and placing `@abi` on a `distributed var` crashed the compiler. Under this proposal, a same-arity `@abi` controls both the native symbol name and the remote call identifier for distributed methods and distributed computed properties.

#### Fewer-arity `@abi` on distributed declarations

For each fewer-arity `@abi` on a distributed method, the compiler synthesizes a local compatibility entry point under the `@abi` signature's mangled name. It also synthesizes the corresponding distributed thunk (`TE` mangling) and accessible-function record (`TEHF`), or in Embedded Swift, a branch in the actor's synthesized `_executeDistributedTarget` dispatch function.

In non-Embedded Swift, `executeDistributedTarget` looks up the incoming remote call identifier in the accessible-function table, demangles the identifier to obtain the parameter and return types, and invokes the accessor. The accessor decodes each argument with `decodeNextArgument()`. Because each compatibility entry point has an identifier matching its own parameter list, the runtime demangles the exact types the accessor expects.

In Embedded Swift, the compiler emits no accessible-function records and performs no runtime demangling. Instead, it synthesizes a length-bucketed dispatch function on each distributed actor with one branch per accepted identifier. Each compatibility entry point adds one branch that decodes its own arguments and passes default values for omitted parameters.

### Protocol requirements and witnesses

You declare evolved protocol methods by placing `@abi` attributes on the `distributed` protocol requirement:

```swift
public protocol Greeter: DistributedActor
  where ActorSystem: DistributedActorSystem<any Codable>
{
  @abi(distributed func greet(name: String, greeting: Greeting) -> String)
  distributed func greet(
    name: String,
    surname: String?,
    greeting: Greeting
  ) -> String
}

public distributed actor HelloGreeter: Greeter {
  public typealias ActorSystem = LocalTestingDistributedActorSystem

  public distributed func greet(
    name: String,
    surname: String? = nil,
    greeting: Greeting
  ) -> String {
    let fullName = surname.map { "\(name) \($0)" } ?? name
    return "\(greeting.text), \(fullName)"
  }
}
```

A remote client addresses a protocol method by one of these identifiers:

- A client holding the concrete actor type (or calling through a generic constraint `<T: Greeter>`) sends the identifier mangled against `HelloGreeter`.
- A client resolving a `@Resolvable` protocol sends the identifier mangled against the generated `$Greeter` stub type. The compiler emits that accessor with the protocol and dispatches through the witness table.

For each fewer-arity `@abi` on a `distributed` protocol requirement, the compiler emits a compatibility entry point on the `$Greeter` stub and on every conforming concrete actor. If a conforming actor already defines an explicit member or a direct `@abi` attribute with the shipped signature, that concrete definition takes precedence and suppresses the requirement-derived entry point.

Because concrete actor entry points are emitted in the conforming actor's module, every conforming module must be rebuilt against the updated protocol to emit concrete-type compatibility entry points. A retroactive conformance declared in a third module cannot add compatibility entry points to an actor compiled elsewhere.

#### Default values on protocol requirements

Protocol requirements in Swift cannot declare default argument expressions, and the `$Greeter` stub's compatibility entry point cannot see a conforming witness's default expression at the protocol declaration site. Every parameter omitted by a fewer-arity `@abi` on a `distributed` protocol requirement must therefore have an `Optional` type (including `T?` for a generic parameter `T`).

All compatibility entry points derived from a protocol requirement pass `nil` for those omitted parameters, so a v1 client gets identical behavior whether it resolves the actor as concrete `HelloGreeter` or as `$Greeter`. If a conforming witness declares a non-`nil` default argument on a parameter omitted by a requirement's `@abi`, the compiler warns that remote calls through the protocol pass `nil` instead of that default.

#### Source compatibility for conforming types

Adding a parameter to a protocol requirement breaks source compatibility for existing conforming types (such as client-side mocks) until they add the new parameter:

```swift
// Client test target written against v1
distributed actor MockGreeter: Greeter {
  typealias ActorSystem = LocalTestingDistributedActorSystem
  distributed func greet(name: String, greeting: Greeting) -> String { "mock" }
}
// After updating to v2:
// error: type 'MockGreeter' does not conform to protocol 'Greeter'
```

[Open questions](#open-questions) discusses whether the compiler should synthesize a forwarding witness from a conformer that still implements one of the requirement's `@abi` signatures.

### Regular functions and library evolution

Outside `distributed` actors, compatibility entry points let libraries built with library evolution add defaulted parameters to public functions and methods without hand-written `@usableFromInline` forwarders.

#### Preserving default-argument generator symbols

In a library built with library evolution, callers evaluate a default argument by invoking a compiler-generated *default-argument generator* symbol (`fA<index>_`). The symbol is mangled with the callee's full signature and the parameter's 0-based index among all parameters in that signature. Consider v2 and v3 of a public library function:

```swift
// Version 2
public func greet(name: String, surname: String? = nil) -> String {
  let fullName = surname.map { "\(name) \($0)" } ?? name
  return "Hello, \(fullName)"
}

// Version 3
@abi(func greet(name: String) -> String)
@abi(func greet(name: String, surname: String?) -> String)
public func greet(
  title: String? = nil,
  name: String,
  surname: String? = nil
) -> String {
  let parts = [title, name, surname].compactMap { $0 }
  return "Hello, \(parts.joined(separator: " "))"
}
```

A binary compiled against v2 that called `greet(name: "Caplin")` compiled references to two library symbols: v2's default-argument generator for `greet(name:surname:)` at index 1 (`surname`), and `greet(name:surname:)` itself. In v3, `greet`'s own default-argument generator for `surname` has a new mangled name under `greet(title:name:surname:)` at index 2.

To keep v2 binaries linking and running against v3, for every parameter in a fewer-arity `@abi` whose matched parameter on the declaration has a default value, the compiler emits a forwarding default-argument generator under the `@abi` signature's mangled name and the parameter's 0-based index in that `@abi` signature. That generator delegates to the declaration's current default-argument generator for the matched parameter, so v2 binaries receive the declaration's current default value at runtime (standard Swift library-evolution behavior). Emitting a generator for a parameter that gained a default only in a later release is ABI-additive. It participates in normal redeclaration collision checking.

Because SE-0476 forbids default expressions inside `@abi`, removing a previously shipped default argument on a kept parameter (or replacing it with a caller-side default such as `#fileID`, which has no generator symbol) stops the compiler from emitting that forwarding generator. Doing so breaks existing binaries that reference the old generator symbol. Library authors must keep defaults on kept parameters that shipped with defaults (unless a future extension adds syntax to mark shipped defaults inside `@abi`).

#### Resilient actors and dispatch thunks

Overridable class methods cannot carry fewer-arity `@abi` attributes, and `final` class methods are devirtualized without vtable entries. Public methods on resilient actors are non-overridable reference-type methods with resilient metadata that external clients call through dispatch thunks (`Tj`) and method descriptors (`Tq`). For a resilient actor method that has a vtable entry, each compatibility entry point receives its own method descriptor, dispatch thunk, and vtable entry under the shipped name.

The compiler appends compatibility entry points after all regular class or actor members in the vtable. Clients that do not synthesize compatibility entry points therefore compute the same vtable offsets for every regular member. External resilient clients bind through method descriptors, so inserting new regular members before the trailing compatibility entries in later releases preserves binary compatibility.

#### Module interfaces

Clients never call a compatibility entry point directly in source code; they compile calls against the current API declaration. In `.swiftinterface` files, the compiler prints all `@abi` attributes behind a `#if compiler(>=5.3) && $<FeatureName>` guard, falls back to printing only the same-arity `@abi` (if present) behind SE-0476's feature guard for compilers supporting SE-0476 only, and falls back to `@_silgen_name` for earlier compilers where SE-0476 allows it. A compiler that drops fewer-arity `@abi` attributes while reading a `.swiftinterface` still builds valid client code.

### Forward compatibility and rolling upgrades

When a v2 client calls a v1 server, the v2 client sends the identifier of the v2 signature. The v1 server has no entry point for that identifier, so its `DistributedActorSystem` reports a missing-target error, identical to calling any method introduced in v2. The server never silently discards arguments the client sent.

During a rolling deployment, upgrade servers before clients start calling a newly evolved signature. Systems that need mixed-version interoperability can avoid calling the new signature until the server fleet upgrades, negotiate a peer version at the actor-system layer, or adopt client-side fallback if added later (see [Future directions](#future-directions)).

### Code size

Each fewer-arity `@abi` attribute adds these artifacts to the declaring module:

- It adds a forwarding function, and for resilient actors, a dispatch thunk and method descriptor.
- For regular resilient functions with matched defaulted parameters, it adds one small forwarding default-argument generator per defaulted parameter.
- For distributed methods outside Embedded Swift, it adds a distributed thunk, a distributed accessor with its async function pointers, an accessible-function record, and an identifier string literal. A `@Resolvable` protocol requirement emits a second set for the `$Protocol` stub.
- For distributed methods in Embedded Swift, it adds a branch and argument-decoding code in the actor's synthesized dispatch function.

You can remove an `@abi` attribute once no deployed client or binary relies on that signature. Dropping a shipped `@abi` prematurely causes runtime missing-target errors (or dynamic link failures for regular libraries), because the compiler has no history of previously released modules. An API digester rule comparing a module against its previous release can catch accidental removals (see [Open questions](#open-questions)).

### Kind-erased parameter type mangling

This component is independent of `@abi` and could be separated into its own proposal. `@abi` cannot express changing a parameter type from a `class` to a `struct`, because the `class` and the `struct` are the same declaration at different points in time.

#### Mangling rule

When kind-erased target mangling is enabled, the mangler emits Swift's existing `XY` (`OtherNominalType`) mangling instead of `C` (`class`), `V` (`struct`), or `O` (`enum`) for nominal types inside the signature of a distributed method or computed property. This covers parameter types, return types, generic arguments, and enclosing parent types of nested types. It includes standard-library and SDK nominal types that lack a dedicated short mangling substitution, such as `Duration`, `Span`, `Foundation.UUID`, and `Foundation.Date`.

These types keep their existing mangling:

- The enclosing distributed actor's own type keeps `C`, because a distributed actor is always a class and erasing it would change every identifier even when no parameter uses a non-substituted nominal type.
- Types with dedicated Swift standard mangling substitutions (`String`, `Int`, `Array`, `Optional`, `UnsafeRawPointer`, and others) keep their standard substitutions (`SS`, `Si`, `Sa`, `Sg`, `SV`), so methods using only those types keep identical identifiers.

Protocols keep `P` (so changing a `class` to `any P` still changes the identifier), type aliases follow their underlying type, and Clang-imported types (such as `NSDate` and `CGPoint`) keep their Clang mangling (so refactoring between a Clang type and a Swift struct does not unify their identifiers).

#### Wire-format caveat

Erasing the nominal kind ensures that two peers compute the same remote call identifier. Wire compatibility still requires compatible serialization formats on the wire. Refactoring a `final class` to a `struct` with the same `Codable` stored properties preserves wire compatibility for standard `Codable` encoders. Refactoring a `class` or `struct` to an `enum` or a `distributed actor` breaks wire decoding at `decodeNextArgument()`, because an `enum` encodes a case discriminator and a `distributed actor` encodes its `ID`.

#### Runtime update and dual registration

In non-Embedded Swift, `executeDistributedTarget` demangles identifiers through `TypeDecoder.h`. `MetadataLookup.cpp` already accepts `NodeKind::OtherNominalType` regardless of whether the resolved type is a `class`, `struct`, or `enum`. Today's shipping `TypeDecoder.h` handles `NodeKind::OtherNominalType` only inside bound generic types (`BoundGenericOtherNominalType`). Decoding top-level `XY` nominal types requires adding `case NodeKind::OtherNominalType:` in `decodeMangledType` (included in the prototype's `include/swift/Demangling/TypeDecoder.h`). On older runtimes without that change, any incoming erased identifier containing an `XY` type fails with `invalidParameterCount`.

Embedded Swift has no runtime `TypeDecoder` and matches identifier strings directly in its synthesized dispatch function, so it needs no runtime change.

On servers, the compiler emits an accessible-function record for the kinded identifier and a second record for the kind-erased identifier whenever the two differ. Both records point to the same distributed accessor function. In Embedded Swift, the dispatch function adds a branch for the second identifier string. Combined with N `@abi` signatures on a method containing a non-substituted nominal type, a concrete actor registers up to 2N identifier records, and a `@Resolvable` protocol actor registers up to 2N records on the actor plus up to 2N records on the `$Protocol` stub.

#### Two-phase rollout

A client sending erased identifiers fails against any server built without the feature or running an older runtime. Safe deployment in a mixed fleet therefore requires you to separate server acceptance from client emission:

1. Servers built with the new compiler and updated runtime register both kinded and erased identifiers, and clients continue sending kinded identifiers by default.
2. Once all target servers accept erased identifiers, clients opt in through a compiler flag or upcoming feature flag to send erased identifiers.
3. A separate compiler flag lets servers omit the kinded identifier record once no older clients remain.

| Client identifier | Server build and runtime | Result |
| --- | --- | --- |
| Kind-erased (`XY`) | Built with feature, updated runtime | Works across compatible `class`/`struct` refactorings |
| Kind-erased (`XY`) | Built with feature, older runtime | Fails with `invalidParameterCount` for signatures containing `XY` |
| Kind-erased (`XY`) | Built without feature | Fails with target not found |
| Kinded (current) | Built with feature, any runtime | Works, because the server also registers the kinded identifier |
| Kinded (current) | Built without feature | Unchanged from today |

## Source compatibility

Adding fewer-arity `@abi` attributes to functions, concrete actor methods, or properties is source-additive. Existing code without these attributes compiles identically.

These cases affect source compatibility:

- Adding a parameter to a `distributed` protocol requirement requires existing conforming types to update their witnesses when rebuilt against the new protocol (unless compatibility witness synthesis is adopted; see [Open questions](#open-questions)).
- Kind-erased mangling itself is source-additive. Refactoring a `class` parameter type to a `struct` still carries normal Swift source-compatibility implications around reference semantics, identity (`===`), and subclassing.

## ABI compatibility

Fewer-arity `@abi` attributes are ABI-additive. The declaration keeps its own mangled name (or its single same-arity `@abi` name), and each fewer-arity `@abi` exports an additional compatibility entry point with the same linkage as the declaration (plus a dispatch thunk, method descriptor, and forwarding default-argument generators where applicable) under the shipped mangled name. Existing exported symbols and regular vtable entry offsets remain unchanged.

## Wire compatibility

Each part of this proposal has its own wire-compatibility profile:

1. Fewer-arity `@abi` compatibility entry points require no change to the wire format, `DistributedActorSystem`, decoders, or runtime. Clients built with any previous Swift compiler send the same identifiers and arguments they send today.
2. Making same-arity `@abi` control the remote call identifier on `distributed` declarations is a wire-visible behavior change for any existing code that placed an SE-0476 `@abi` attribute on a `distributed func` in Swift 6.2. Swift 6.2 changed only the native symbol name, left the remote call identifier derived from the API name, and crashed on `distributed var`. Aligning remote call identifiers with `@abi` fixes that inconsistency, though deployed systems that already used `@abi` on a `distributed func` would see their identifier change unless the compiler registers the old API-derived identifier during a transition or gates the change behind an upcoming feature flag.
3. Kind-erased parameter mangling requires the `TypeDecoder.h` runtime update on servers and the two-phase rollout described in [Two-phase rollout](#two-phase-rollout).

## Implications on adoption

You can adopt `@abi` compatibility entry points in a module without new runtime entry points, because the compiler emits all compatibility entry points directly into the declaring module. Servers built with a compiler implementing this proposal should accept calls from clients built with earlier Swift versions and run on older Distributed runtimes; compatibility with older shipping runtimes must be verified before review. Removing a previously shipped `@abi` attribute breaks older clients and binaries.

Adopting kind-erased parameter mangling requires updating the Swift runtime on servers (outside Embedded Swift) before clients emit kind-erased identifiers. You must complete server rollout before turning on client-side erased emission, or remote calls to older servers will fail.

## Future directions

### Client-side fallback to an older entry point

A v3 client calling `greet(name: "Caplin")` passes default values for `title` and `surname`. If the compiler could detect when every argument omitted by an older `@abi` signature equals its default value, the client could send the oldest matching `@abi` identifier so v1 and v2 servers could still answer. Checking equality with an arbitrary default expression at runtime works only for trivial defaults like `nil`, or at call sites where the caller omitted the argument in source.

### Removing obsolete parameters

Sometimes a parameter becomes obsolete after another parameter replaces it, such as replacing `name: String?` with `firstName: String` and `secondName: String?`. Today you can document that `name` is ignored, yet new clients still transmit it. A future extension could allow an opt-in `@abi` attribute to list a parameter that the current declaration removed; the compatibility entry point would accept and discard it for old clients, and new clients would stop sending it. Because silently ignoring a caller's argument changes behavior, this requires explicit opt-in syntax.

### Widening parameter types

A future proposal could permit widening a parameter type between `@abi` and the declaration (for example, `Int32` to `Int64`) by synthesizing the widening conversion in the compatibility entry point.

### Evolving a distributed computed property into a method

This proposal restricts fewer-arity `@abi` attributes to `func` declarations. Allowing `@abi(distributed var oldTitle: String)` on a `distributed func` whose parameters all have default values would let you evolve a computed property into a parameterized method without breaking existing clients.

### Compatibility witnesses for evolved protocols

When a `distributed` protocol requirement gains a parameter with `@abi`, the compiler could accept a conforming type that still implements one of the requirement's `@abi` signatures, emit a warning, and synthesize the newer requirement witness by ignoring the newly added parameters. That would preserve source compatibility for existing conformers (such as client mock actors) when upgrading an API module.

### `@export(implementation)` for regular library functions

For regular functions in resilient libraries, marking the newest declaration `@export(implementation)` ([SE-0497](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0497-definition-visibility.md)) could avoid accumulating a new exported symbol for each intermediate release. The body would have to satisfy `@inlinable` restrictions, and compatibility entry points would still need an internal implementation symbol to forward to (or inline the body). For distributed methods, `@export(implementation)` does not remove any compatibility entry point, because remote clients still send the identifier of the signature they compiled against.

### API digester support

Extending `swift-api-digester` to record remote call identifiers and `@abi` compatibility entry points would let CI flag any release that accidentally drops a previously shipped signature.

## Alternatives considered

### A separate `@Evolving` attribute

The initial revision of this proposal introduced `@Evolving(<baseline signature>)`, where every version of a method sent the baseline's remote call identifier. That approach has these drawbacks compared to relaxing `@abi`:

- The runtime demangles parameter counts and types from the remote call identifier, so sharing one identifier across versions forces runtime and decoder changes. The runtime would have to read parameter metadata from the target accessor instead, and decoders would need a way to report end-of-arguments.
- Sharing one identifier decodes arguments by position, so inserting a parameter before an existing parameter silently decodes the wrong argument unless you stack attributes for every intermediate version and enforce append-only rules.
- An older server receiving a call from a newer client silently discards extra arguments without signaling an error.
- It introduces a new attribute whose syntax and purpose overlap with `@abi`.

### One identifier for every version, spelled with `@abi`

A variation spells the baseline with `@abi` instead of `@Evolving` while still sending one identifier for every version. It keeps the runtime, decoder, positional-decoding, and silent-argument-dropping drawbacks of `@Evolving`. It also gives `@abi` a special meaning on `distributed` declarations that conflicts with native Swift ABI, because a native symbol cannot share one mangling across different parameter counts.

### Hidden forwarding overloads or macros

Libraries can already keep old entry points by writing separate `@available(*, unavailable)` or `@_disfavoredOverload` forwarding functions, or by generating them with an attached peer macro. Manual forwarders scale poorly across multiple releases and clutter source code. Peer macros cannot inspect protocol requirements from a conforming type across modules, cannot participate cleanly in SE-0476 ABI role checking, and cannot generate resilient default-argument generator forwarding symbols or actor vtable entries without compiler support.

### Sidecar ABI history files

The compiler could read previously shipped signatures from an API digester JSON baseline file and synthesize compatibility entry points automatically. That hides ABI commitments outside source code, complicates single-file builds and SwiftPM workflows, and makes intentional removal of obsolete signatures harder to review in code diffs.

### Stable names

A distributed method could declare a short manual name, such as `@StableName("greet")`, as its remote call identifier (as implemented with macros in the [Swift Erlang actor system](https://github.com/otp-interop/swift-erlang-actor-system)). Stable names shorten wire identifiers and help cross-language interoperability. They cannot distinguish overloads and do not solve adding parameters to an existing method. Stable names are complementary and can be proposed independently.

### Requiring Request/Response message structs

Some RPC frameworks (such as gRPC with Protocol Buffers) enforce a single message-object parameter per method and delegate all evolution to the serialization format:

```swift
// Signature fragment
distributed func greet(request: GreetRequest) -> GreetResponse

struct GreetRequest: Codable { var name: String }
struct GreetResponse: Codable { var text: String }
```

Actor systems and developers can already adopt this style today by constraining `SerializationRequirement` or wrapping arguments in structs. Requiring it as the only evolution mechanism forces boilerplate wrapper types onto every distributed method and sacrifices Swift's native multi-parameter call syntax, especially on resource-constrained targets where extra wrapper types and external IDLs add overhead.

### Identifying distributed methods by base name only and disabling overloads

Disallowing overloaded distributed methods and using only the base name as the remote call identifier would simplify identifiers, similar to Apache Thrift's evolution model where trailing optional parameters default to `nil`:

```swift
// Caller sends ("greet", ["Caplin"])
// Server v2 signature fragments:
distributed func greet(name: String, surname: String = "") -> String
// uses default for surname
distributed func greet(name: String, surname: String) -> String
// fails at runtime decoding surname
```

This alternative breaks source compatibility for existing overloaded distributed methods, breaks wire compatibility unless servers keep emitting full mangled identifiers as well, and still suffers from positional decoding fragility when parameters are inserted before existing ones.

### Tagged parameters (`@FieldID`)

Assigning explicit numeric tags to each parameter allows reordering, removing optional parameters, and discarding unknown fields for forward compatibility:

```swift
// Signature fragment
distributed func greet(
  name: @FieldID(1) String,
  surname: @FieldID(2) String? = nil
) -> String
```

Methods without tags cannot evolve retroactively. You would have to annotate every distributed method up front in anticipation of future changes, and every `DistributedActorSystem` wire format would have to carry field IDs.

### Server-side runtime overload resolution

Sending argument labels and types on the wire so the server performs overload resolution at runtime adds wire overhead and runtime complexity to every call without eliminating the need to maintain multiple method implementations.

### Versioned APIs and per-instance `#available`

Extending `#available` to check a remote actor's API version (such as `if #available(greeter, version: 2)`) only guards calls to avoid missing-target errors and does not evolve a method signature. Supporting it requires knowing a remote peer's version before sending a call, which forces a costly design such as:

- Exchanging version metadata for every distributed actor eagerly during connection setup, which adds handshake round trips and fails for actor systems that establish connections lazily on first call.
- Making `#available` asynchronous (`if try await #available(...)`), which adds a network round trip on first contact with each actor type and increases latency on latency-sensitive transports.

In distributed systems, receiving a missing-target error (analogous to HTTP 404) is a normal failure mode that actor systems already handle through `throws`. Inspecting a server's capabilities belongs to optional server reflection (such as [gRPC Reflection](https://grpc.io/docs/guides/reflection/), which gRPC disables by default for security reasons).

## Open questions

- Does the Language Steering Group agree with extending SE-0476 `@abi` to support multiple attributes per declaration and synthesized compatibility entry points?
- Should kind-erased parameter mangling (`XY`) be split into a separate proposal so the zero-runtime-change `@abi` proposal can proceed independently?
- For `distributed` protocol requirements, should Swift keep the `Optional`-with-`nil` restriction (aligned across both `$Protocol` and concrete paths), or should Swift allow default argument values directly on protocol requirements?
- Should the compiler accept a conforming type that implements an older `@abi` signature of a protocol requirement (with a warning) and synthesize the new witness to preserve source compatibility for conformers?
- Should existing SE-0476 `@abi` attributes on `distributed func` switch their remote call identifier immediately, or require an upcoming feature flag or dual registration during transition?
- Should this proposal specify an `api-digester` check that flags dropped distributed signatures and `@abi` attributes, or leave that as tooling follow-up?

## Revisions

- 1.0
  - This revision introduced `@Evolving` and kind-erased mangling.
- 1.1
  - This revision replaced `@Evolving` with relaxations of `@abi` for fewer-parameter compatibility entry points and multiple `@abi` attributes per declaration.
  - This revision added sections covering protocols, renaming, forward compatibility, code size, and regular functions.
- 1.2
  - This revision split `Proposed solution` and `Detailed design` to follow the Swift Evolution template and unified the running example and prose style across all sections.
  - This revision specified call-argument parameter matching, forwarding default-argument generators for resilient libraries, concrete and `$Protocol` default agreement, ownership and availability rules, and a two-phase rollout for kind-erased mangling.
  - This revision documented the wire-visible change for existing SE-0476 `@abi` attributes on `distributed` declarations, corrected the `Codable` wire-compatibility claim for kind-erased mangling, and trimmed `Alternatives considered`.
