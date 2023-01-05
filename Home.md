This wiki currently just serves as a staging space for notes and remarks to aid implementation.

# Notes on USD

## Resolver Resolution
As far as determining which resolver to use, the USD documentation is pretty straitforward.

In the USD implementation, a resolve call will look like this 

```cpp
ArGetResolver().Resolve("assetIdentifier")
```

`ArGetResolver()` (on first call), will attempt to create an `ArResolver` subclass that satisfies the identifier.
 - First, via checking for URI scheme registrars
 - Then by using `PreferredPrimaryResolver` if it's been set
 - Then, but using the first custom primary resolver that's registered, sorted by typename
 - Then, the default resolver (which is just a path resolver)

If any of the custom resolves fail, the resolve immediately falls back to using a default resolver.

URI resolvers, are pretty interesting, they're defined by setting a uriScheme when registering a custom resolver,
it might be pleasant to have a custom OpenAssetIO uri scheme, something like this.

```json
{
    "Plugins": [
        {
            "Info": {
                "Types": {
                    "OAIOResolver": {
                        "bases": ["ArResolver"],
                        "uriSchemes": ["openassetio", "oaio"]
                    }
                }
            },
            ...
        }
    ]
}
```

Then an asset might be referenced in a USD document as

```
#usda 1.0
(
    defaultPrim = "ACoolAsset"
)

def "ACoolAsset" (
   payload = @openassetio:ACoolAsset
)
{
}
```

> **Note**
>
> It's a tad ambiguous to me whether the preferred primary resolver, or a valid URI resolver, are given precendence.
> The docs [here](https://graphics.pixar.com/usd/dev/api/ar_page_front.html) seem to indicate that a valid URI resolver
> will always be chosen first. However, the docs for `ArSetPreferredResolver` state that it allows users to override USDs
> plugin discovery entirely. I suspect URI resolvers are still given precedence, but it's something to check.

It may be important to note that whilst the USD documentation asserts that our resolver instance may be constructed at any time, 
generally the resultant object from `ArGetResolver()` is cached, so it won't neccesarily be constructed for each `Resolve` call into it.
Seems to me like we'd want to make sure our resolver is stateless, and rely on USD caching as much as we can.

references : 
- https://graphics.pixar.com/usd/dev/api/ar_page_front.html
- https://graphics.pixar.com/usd/dev/api/ar_2resolver_8h.html#ab0913ebfd579684add6b59b44983a633

## Implementing a Plugin

Json file + PXR_PLUGINPATH_NAME, search paths for library
Structure, (Methods and extension)
Contexts
Debugging

## When is the resolver invoked?
The clearest piece of documentation I've come across on this is from the URI resolver section : 
> When Ar encounters an asset path or resolved path of the form "<scheme>:...", it will check if any [ArResolver](https://graphics.pixar.com/usd/dev/api/class_ar_resolver.html) subclasses have been registered for the scheme. If so, it will dispatch the path to that subclass for handling. If not, it will dispatch the path to the primary resolver for handling.

However, this is not very clear. The real question here is, does AR perform a deep resolve when it resolves references to other USD documents, causing a lot of redundant calls into a custom resolver as recursive structures get unfolded.

I get the sense it doesn't, and will bypass even calling through to the resolver redundantly if there's a correctly configured cache. However, this is something we should check up on with our first prototype, with both cached and non-cached formulations.

## Performance

USD does some work to avoid resolving the same reference more than once.

From [AR2 docs](https://graphics.pixar.com/usd/dev/api/ar_page_front.html), referring to [ARResolverScopedCache](https://graphics.pixar.com/usd/dev/api/class_ar_resolver_scoped_cache.html)
 
> Resolving asset paths may be expensive and a [UsdStage](https://graphics.pixar.com/usd/dev/api/class_usd_stage.html) may need to resolve hundreds to thousands of asset paths (or more) depending on the complexity of the scene, many of which may be repeated. A scoped cache helps to minimize that expense. A scoped cache also ensures that resolving a given asset path multiple times returns the same result, which is important for consistency and correctness.

I suspect we can assume most implementations will use this, but needs more research.