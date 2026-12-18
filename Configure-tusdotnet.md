tusdotnet is simply configured by running either `UseTus` or `MapTus` on your application builder, depending on whether you want to use endpoint routing or not (see [differences further down](#endpoint-routing-or-middleware)). You can also handle tus requests directly from your own controllers or minimal API endpoints using [`ITusProtocolHandler`](#using-tusdotnet-from-your-own-endpoints).

```csharp

// Use endpoint routing (only available for .NET Core 3.1 and later)
app.MapTus("/files", context => new DefaultTusConfiguration {... });

// OR the tusdotnet middleware

app.UseTus(context => new DefaultTusConfiguration {... });

```

The "configuration factory" (`context => new ...`) will run on each request. Different configurations can be returned for different clients by examining the incoming `HttpContext` or `IOwinRequest`. This makes the factory the right place to inject scoped services, access the current user, or return different configurations per tenant. See [Common patterns](Common-patterns) for practical examples.

The return value of the factory is a single `DefaultTusConfiguration` instance which contains the following properties. Return null from the factory to disable tusdotnet for the current request.

```csharp
public class DefaultTusConfiguration
{
    /// <summary>
    /// The url path to listen for uploads on (e.g. "/files").
    /// If the site is located in a subpath (e.g. https://example.org/mysite) it must also be included (e.g. /mysite/files)
    /// This property is not used when using endpoint routing.
    /// </summary>
    public virtual string UrlPath { get; set; }

    /// <summary>
    /// The store to use when storing files.
    /// </summary>
    public virtual ITusStore Store { get; set; }

    /// <summary>
    /// Lock provider to use when locking to prevent files from being accessed while the file is still in use.
    /// Defaults to using in-memory locks.
    /// </summary>
    public virtual ITusFileLockProvider FileLockProvider { get; set; }

    /// <summary>
    /// Callbacks to run during different stages of the tusdotnet pipeline.
    /// </summary>
    public virtual Events Events { get; set; }

    /// <summary>
    /// The maximum upload size to allow. Exceeding this limit will return a "413 Request Entity Too Large" error to the client.
    /// Set to null to allow any size. The size might still be restricted by the web server or operating system.
    /// This property will be preceded by <see cref="MaxAllowedUploadSizeInBytesLong" />.
    /// </summary>
    public virtual int? MaxAllowedUploadSizeInBytes { get; set; }

    /// <summary>
    /// The maximum upload size to allow. Exceeding this limit will return a "413 Request Entity Too Large" error to the client.
    /// Set to null to allow any size. The size might still be restricted by the web server or operating system.
    /// This property will take precedence over <see cref="MaxAllowedUploadSizeInBytes" />.
    /// </summary>
    public virtual long? MaxAllowedUploadSizeInBytesLong { get; set; }

    /// <summary>
    /// Use the incoming request's PipeReader instead of the stream to read data from the client.
    /// This is only available on .NET Core 3.1 or later and if the store supports it through the ITusPipelineStore interface.
    /// </summary>
    public virtual bool UsePipelinesIfAvailable { get; set; }

    /// <summary>
    /// Set an expiration time where incomplete files can no longer be updated.
    /// This value can either be <c>AbsoluteExpiration</c> or <c>SlidingExpiration</c>.
    /// Absolute expiration will be saved per file when the file is created.
    /// Sliding expiration will be saved per file when the file is created and updated each time the file is updated.
    /// Setting this property to null will disable file expiration.
    /// </summary>
    public virtual ExpirationBase Expiration { get; set; }

    /// <summary>
    /// Set the strategy to use when parsing metadata. Defaults to <see cref="MetadataParsingStrategy.AllowEmptyValues"/> for better compatibility with tus clients.
    /// Change to <see cref="MetadataParsingStrategy.Original"/> to use the old format.
    /// </summary>
    public virtual MetadataParsingStrategy MetadataParsingStrategy { get; set; }

    /// <summary>
    /// Tus extensions allowed to use by the client. Defaults to <see cref="TusExtensions.All" />.
    /// In addition to being in this list the extension must also be supported by the store provided in <see cref="DefaultTusConfiguration.Store"/> to be accessible for the client.
    /// </summary>
    public TusExtensions AllowedExtensions { get; set; }

    /// <summary>
    /// Timeout to wait for data from the client. 
    /// The timeout is applied from the moment the store starts reading from the client until it has filled its internal read buffer.
    /// Once the buffer is filled, the timeout is reset and restarted on the next read.
    /// When <see cref="UsePipelinesIfAvailable" /> is enabled, the internal read buffer is always 4 KiB. When false, it is determined by the store.
    /// A higher value will make tusdotnet wait longer for data, but will also result in locks not being released as fast which can be an issue if the client abruptly disconnects due to network loss or similar.
    /// The default value is 60 seconds.
    /// </summary>
    public TimeSpan ClientReadTimeout { get; set; }
}
```

# Events

tusdotnet is event based which means that the developer will set up event handlers that will fire during different phases of the upload. These are all set using the `Events` property of the `DefaultTusConfiguration` instance.

For each request, the events will be called in the following order:
1. `<configuration factory>`
2. `OnAuthorize`
3. `OnBeforeX`
4. `OnXComplete`

Once the file is completely uploaded the `OnFileComplete` event will fire.

Each event is described below:
* [OnAuthorize](OnAuthorizeAsync-event)
* [OnFileComplete](Processing-a-file-once-the-file-upload-is-complete)
* [OnBeforeCreate](OnBeforeCreate-event)
* [OnCreateComplete](OnCreateComplete-event)
* [OnBeforeWrite](OnBeforeWrite-event)
* [OnBeforeDelete](OnBeforeDelete-event)
* [OnDeleteComplete](OnDeleteComplete-event)

# Store

The store is the heart of how the data is stored by tusdotnet. Please refer to the store's documentation to find options and how to use it.

* [TusDiskStore](Configure-TusDiskStore)

# Allowed extensions

The tus protocol consists of a core protocol and multiple extensions that add support for various things such as deleting a file, using checksum verification and others.

tusdotnet will support extensions based on what the store supports and what extensions have been enabled using the `AllowedExtensions` property on the configuration object. By default all extensions are available if the store supports them.

To enable all extensions except for termination (deletion of a file):

```csharp
AllowedExtensions = TusExtensions.All.Except(TusExtensions.Termination)
```

To only allow creation and termination (a.k.a creating files and deleting files):
```csharp
AllowedExtensions = new TusExtensions(TusExtensions.Creation, TusExtensions.Termination)
```

To only enable a single extension:
```csharp
AllowedExtensions = TusExtensions.Creation
```

To disable all extensions:
```csharp
AllowedExtensions = TusExtensions.None
```

# Locking

tusdotnet uses file locks to prevent concurrent operations on the same file.

* [Custom file lock](Custom-File-Lock) - Learn how use the built-in lock providers and how to implement a custom file lock provider
* [Leased file locks](Leased-File-Locks) - Learn how to implement lease-based locking, handling lost leases, and protecting storage from writes by requests that have lost their lease.

# Endpoint routing or middleware?

tusdotnet supports running both as an endpoint and as a middleware. Which one to choose depends on the use case. 
For most use cases it is recommended to use endpoint routing (`app.MapTus`). This requires that the runtime is .NET Core 3.1 or later.

Advantages to using endpoint routing (`app.MapTus`):
* Integration with the template engine in ASP.NET Core
* Integration with authorization and other endpoint conventions in ASP.NET Core

Advantages to using the middleware (`app.UseTus`):
* Hybrid upload solutions can be created, i.e. the server can handle non tus requests on the same endpoint.
* Works on older frameworks than .NET Core 3.1

# Using tusdotnet from your own endpoints

Instead of `UseTus` or `MapTus` the tus protocol can be handled directly from your own controller
or minimal API endpoint using `ITusProtocolHandler` (.NET Core 3.1 and later):

```csharp
using tusdotnet;
using tusdotnet.Extensions;
using tusdotnet.Interfaces;
using tusdotnet.Models;

builder.Services
    .AddTus()
    .WithConfiguration(provider => new DefaultTusConfiguration
    {
        // The configuration is created once per scope so scoped services can be resolved here.
        Store = provider.GetRequiredService<ITusStore>(),
    });
```

`HandleAsync` returns a `TusHandleRequestResult` describing the response. Convert it to the
response type of your integration using `ToResult()` (minimal APIs, .NET 6 and later) or
`ToActionResult()` (MVC). Create the `TusEndpointConfiguration` where the route is defined so
that it matches the endpoint:

```csharp
// Minimal API
// The HTTP methods used by the tus protocol.
var tusMethods = new[] { "POST", "PATCH", "HEAD", "DELETE", "OPTIONS" };
var filesEndpoint = new TusEndpointConfiguration("/files");

app.MapMethods("/files/{fileId?}", tusMethods,
    async (HttpContext context, ITusProtocolHandler handler) =>
    {
        var result = await handler.HandleAsync(context, filesEndpoint);
        return result.ToResult();
    });
```

```csharp
// MVC controller
[ApiController]
[Route("files")]
public class TusController : ControllerBase
{
    private readonly ITusProtocolHandler _handler;
    private readonly TusEndpointConfiguration _endpoint = new("/files");

    public TusController(ITusProtocolHandler handler)
    {
        _handler = handler;
    }

    // No HTTP verb restriction is needed as non-tus requests are ignored by ITusProtocolHandler.
    [Route("{fileId?}")]
    public async Task<IActionResult> Handle()
    {
        var result = await _handler.HandleAsync(HttpContext, _endpoint);
        return result.ToActionResult();
    }
}
```

The `fileId` route parameter is not passed to the action as the file id is read from the request
URL by `ITusProtocolHandler` itself.

The `TusEndpointConfiguration` describes the base path of the endpoint and the `UrlPath` must
match the route the handler is mapped to. The url path in `DefaultTusConfiguration` is not used by
`ITusProtocolHandler`. Requests that are not valid tus requests are returned with `IsHandled` set
to `false` and are answered with 404 Not Found when written to the response.

For multiple tus endpoints, create one `TusEndpointConfiguration` for each endpoint where its
route is defined. No DI registration is needed:

```csharp
// The HTTP methods used by the tus protocol.
var tusMethods = new[] { "POST", "PATCH", "HEAD", "DELETE", "OPTIONS" };
var filesEndpoint = new TusEndpointConfiguration("/files");
var avatarsEndpoint = new TusEndpointConfiguration("/avatars");

app.MapMethods("/files/{fileId?}", tusMethods,
    async (HttpContext context, ITusProtocolHandler handler) =>
        (await handler.HandleAsync(context, filesEndpoint)).ToResult());

app.MapMethods("/avatars/{fileId?}", tusMethods,
    async (HttpContext context, ITusProtocolHandler handler) =>
        (await handler.HandleAsync(context, avatarsEndpoint)).ToResult());
```