<!-- novolis-pkg-brand:start -->
[![Novolis](https://raw.githubusercontent.com/Novolis-Platform/.github/main/brand/logo-icon.png)](https://novolis-platform.github.io/.github/novolis-messaging/)

[Novolis](https://github.com/Novolis-Platform) · [Docs](https://novolis-platform.github.io/.github/novolis-messaging/) · [Source](https://github.com/Novolis-Platform/novolis-messaging)
<!-- novolis-pkg-brand:end -->

# Novolis.Testing.ServiceBus

TUnit fixture for [AlmostServiceBus](https://github.com/gkinsman/AlmostServiceBus) via `Novolis.Messaging.ServiceBus.Broker.Almost` + `.Client`.

## Install

```bash
dotnet add package Novolis.Testing.ServiceBus
```

**Prerequisites:** [.NET 11 SDK](https://dotnet.microsoft.com/download) (`net11.0`).

## Quick start

```csharp
await using var bus = await ServiceBusTestHost.StartAsync();
await using var admin = bus.CreateAdministration();
await admin.EnsureQueueAsync("orders");

await using var client = bus.CreateClient();
await using var sender = client.CreateSender("orders");
await using var receiver = client.CreateReceiver("orders");

await sender.SendAsync(new Message<string>("hello"));
var received = await receiver.ReceiveAsync<string>(TimeSpan.FromSeconds(5));
await receiver.CompleteAsync(received!);
```

## Related

| Package | Role |
|---------|------|
| `Novolis.Messaging.ServiceBus.Client` | Azure SDK adapter |
| `Novolis.Messaging.ServiceBus.Broker.Almost` | Almost broker host |
| `Novolis.Testing.TestBases` | General TUnit host bases |
