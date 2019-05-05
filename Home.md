This page describes the extension methods for use with `IAsyncEnumerator<T>` provided by the `ElasticBytes.AsyncEnumerable` package.

C# 8 [does not support](https://github.com/dotnet/corefx/issues/32640) `await foreach` on `IAsyncEnumerator<T>`. However, `IAsyncEnumerator<T>` is often semantically preferable to `IAsyncEnumerable<T>`, because not all async streams can be enumerated repeatedly. One example is an asynchronous parser that reads a `Stream` and parses it into MIME parts: the stream can usually only be consumed once. Having the parser implement `IAsyncEnumerator<T>` rather than `IAsyncEnumerable<T>` makes its once-through nature explicit.

This package provides four extension methods on `IAsyncEnumerator<T>` that enable enumerating it like `IAsyncEnumerable<T>` by wrapping it into a lightweight struct that implements the C# 8 async stream pattern:

    EnumerateAndDispose()
    EnumerateAndKeepAlive()
    ConfigureEnumerateAndDispose(bool)
    ConfigureEnumerateAndKeepAlive(bool)

The `AndDispose` methods make `await foreach` dispose the enumerator, while `AndKeepAlive` methods prevent `await foreach` from disposing it; it is then the user's responsibility to ensure that the enumerator is disposed. This is useful if one needs to enumerate the sequence in stages, e.g.

    await using (var enumerator = ...)
    {
        await foreach (var item in enumerator.EnumerateAndKeepAlive ())
        {
            if (item.IsFrobbed)
                break ;

            // process items in unfrobbed context
        }

        // frob the context

        await foreach (var item in enumerator.EnumerateAndKeepAlive ())
            // process rest of items in frobbed context
    }

The `Configure` methods prevent the synchronization context from flowing to `MoveNextAsync` and are the counterparts of the `ConfigureAwait` method used with tasks and `IAsyncEnumerable<T>`.

In addition to these methods, the package provides extension methods that convert regular `IEnumerable<T>`/`IEnumerator<T>` into their asynchronous counterparts:

    ToAsyncEnumerable<T> (this IEnumerable<T>)
    ToAsyncEnumerator<T> (this IEnumerable<T>, CancellationToken)
    ToAsyncEnumerator<T> (this IEnumerator<T>, CancellationToken)

and a helper class that provides an empty async enumerator, `AsyncEnumerator<T>.Empty`.

For convenience, these extension methods reside in the same `System.Collections.Generic` namespace as `IAsyncEnumerator<T>`.