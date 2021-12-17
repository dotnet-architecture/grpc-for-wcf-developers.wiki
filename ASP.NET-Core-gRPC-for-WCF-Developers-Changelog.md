## eBook -  ASP.NET Core gRPC for WCF Developers

### Release 6.0 (2021-12-17)

*Reference commits :* [f805f52](https://github.com/dotnet/docs/pull/27521/commits/f805f524cc79161c70426116d55c6fe41791e230), [d5cf5ae](https://github.com/dotnet/docs/pull/27521/commits/d5cf5aead5dab635973ae3a5bfee7773dc6d3979), [d6e93d3](https://github.com/dotnet/docs/pull/27521/commits/d6e93d38b1bacb0d33e099cc4b06d30f7fa6a684), [ecaf5e5](https://github.com/dotnet/docs/pull/27521/commits/ecaf5e541897c7a49a3f7c31e53369f221648091), [42c3e17](https://github.com/dotnet/docs/pull/27521/commits/42c3e17e0d1dcf7797bc6760ab9253548650ec28), [297bffb](https://github.com/dotnet/docs/pull/27521/commits/297bffbebab1eebbd57838a32f523080b5fb4088), [6a0c76e](https://github.com/dotnet/docs/pull/27521/commits/6a0c76e89d092d53c36eb115166878c5c6318b58)

- Updates .NET 6 related content in the following pages :
    
    - `ASP.NET Core gRPC for WCF Developers`
    - `Migrate a WCF solution to gRPC`
    - `Create a new ASP.NET Core gRPC project`
    - `Migrate a WCF request-reply service to a gRPC unary RPC`
    - `Migrate WCF duplex services to gRPC`
    - `Application Performance Management`
    - `Add authentication and authorization to the server`
    - `gRPC in production`
    - `Create Docker images`
    - `Run services on Kubernetes`

### Release 1.0.2 (2021-07-12)

*Reference commits :* [4cb0a9e](https://github.com/dotnet/docs/commit/4cb0a9e21de75658e7c9b6ca31bab71a72d94642#diff-50119a5ac0ad79262d5a525340451f74efcce0546eb1177794e58b291fa9a121), [eb05af3](https://github.com/dotnet/docs/commit/eb05af3be4391bd09e353e5f7f8562571d6dd83b#diff-50119a5ac0ad79262d5a525340451f74efcce0546eb1177794e58b291fa9a121),[c16301d](https://github.com/dotnet/docs/commit/c16301dc12a6b1d6c1ab9c1a2e9e8f7f02b74d4c#diff-50119a5ac0ad79262d5a525340451f74efcce0546eb1177794e58b291fa9a121), [db0a68a](https://github.com/dotnet/docs/commit/db0a68af78dfc5e5b7d7651495f5e396092c7d56#diff-50119a5ac0ad79262d5a525340451f74efcce0546eb1177794e58b291fa9a121)

*Contains following changes:*

- Fixes build warnings.
- Updates client library.
- Updates channel credential.
- Fixes typo.

*Contributions :*

We’d like to acknowledge and thank the following community members for their valuable contributions !

[@Gimly](https://github.com/Gimly), [@Youssef1313](https://github.com/Youssef1313), [@stebet](https://github.com/stebet)

### Release 1.0.1 (2021-01-06)

*Reference commits :* [60aa2d5](https://github.com/dotnet/docs/pull/21984/commits/60aa2d586bc0d94dcbbc577a8d8dcec256abdf69), [ab5b64c](https://github.com/dotnet/docs/pull/21984/commits/ab5b64cb1631eacb4b340873ca7ad18b66293ebb), [8f6efd1](https://github.com/dotnet/docs/pull/21984/commits/8f6efd1ff72fdb5f6e2961893b9b93dc0cead081), [b6e478b](https://github.com/dotnet/docs/pull/21984/commits/b6e478b308f992c50a5ca628808cbc223c1cfbda), [00ac734](https://github.com/dotnet/docs/pull/21984/commits/00ac734513c56d419474d5ea7733955cc8ee2044), [08404c6](https://github.com/dotnet/docs/pull/21984/commits/08404c67e163eaf1930ebe36530c65f3becd5864), [d859546](https://github.com/dotnet/docs/pull/21984/commits/d8595461d6b1bcdc72cb7a71def016f2374a0c07)

- Updates .NET 5 related content in the following pages :
    
    - `SimpleStockTickerSample\grpc\SimpleStockTicker`
    - `TraderSys.SimpleStockTickerServer.csproj` project related updates
        - Updates project file.
        - Updates `Grpc.AspNetCore` package version to `2.34.0-pre1`
        - Updates `Grpc.Tools` package to version `2.34.0`
    - `TraderSys.SimpleStockTickerServer.Client.csproj` project related updates
        - Updates project file. 
        - Updates `Google.Protobuf` package version to `3.14.0`
        - Updates `Grpc.Net.ClientFactory` package version to `2.34.0-pre1`
        - Updates `Grpc.Tools` package version to `2.34.0`
    - `TraderSys.SimpleStockTickerServer.ClientConsole.csproj` project related udpates
        - Updates project file. 
        - Updates `Grpc.Net.Common` package version to `2.34.0-pre1`
- `FullStockTickerSample\grpc\FullStockTicker`
    - `TraderSys.FullStockTicker.Client.csproj` project related updates
        - Updates project file. 
        - Updates `Google.Protobuf` package version to `3.14.0`
        - Updates `Grpc.Auth` package version to `2.34.0`
        - Updates `Grpc.Net.ClientFactory` package version to `2.34.0-pre1`
        - Updates `Grpc.Net.Common` package version to `2.34.0-pre1`
        - Updates `Grpc.Tools` package version to `2.34.0`
    - `TraderSys.FullStockTickerClientApp.csproj` project related updates 
        - Updates project file. 
        - Updates `Microsoft.Extensions.DependencyInjection` package version to `5.0.0`
    - `TraderSys.FullStockTickerServer.csproj` project related updates
        - Updates project file. 
        - Updates `Grpc.AspNetCore` package version to `2.34.0-pre1`
        - Updates `Grpc.Net.Common` package version to `2.34.0-pre1`
        - Updates `Grpc.Tools` package version to `2.34.0`
        - Updates `Microsoft.AspNetCore.Authentication.Certificate` package version to `5.0.0`
- `FullStockTickerSample\grpc\FullStockTickerAuth` - specific updates
    - `TraderSys.FullStockTicker.Client.csproj` project related updates
        - Updates project file. 
        - Updates `Google.Protobuf` package version to `3.14.0`
        - Updates `Grpc.Auth` package version to `2.34.0`
        - Updates `Grpc.Net.ClientFactory` package version to `2.34.0-pre1`
        - Updates `Grpc.Net.Common` package version to `2.34.0-pre1`
        - Updates `Grpc.Tools` package version to `2.34.0`
- `PortfoliosSample\grpc\TraderSys` project related updates
    - `TraderSys.Portfolios.csproj` project related updates
        - Updates project file. 
        - Updates `Grpc.AspNetCore` package version to `2.32.0`
        - Updates `Grpc.Tools` package version to `2.34.0`
        - Updates `Microsoft.AspNetCore.Authentication.JwtBearer` package version to `5.0.0`        
    - `TraderSys.Portfolios.ClientConsole.csproj` project related updates
        - Updates project file.
        - Updates `Google.Protobuf` package version to `3.14.0`
        - Updates `Grpc.Net.ClientFactory` package version to `2.34.0-pre1`
        - Updates `Grpc.Tools` package version to `2.34.0`
- `PortfoliosSample\grpc\TraderSysAuth` project related updates
    - `TraderSys.Portfolios.csproj` project related updates
        - Updates project file. 
        - Updates `Grpc.AspNetCore` package version to `2.32.0`
        - Updates `Grpc.Tools` package version to `2.34.0`
        - Updates `Microsoft.AspNetCore.Authentication.JwtBearer` package version to `5.0.0`
    - `TraderSys.Portfolios.Client.csproj` project related updates
        - Updates project file. 
        - Updates `Google.Protobuf` package version to `3.14.0`
        - Updates `Grpc.Net.ClientFactory` package version to `2.34.0-pre1`
        - Updates `Grpc.Tools` package version to `2.34.0`
    - `TraderSys.Portfolios.ClientConsole.csproj` project related updates
        - Updates project file. 
        - Updates `Google.Protobuf` package version to `3.14.0`
        - Updates `Grpc.Net.ClientFactory` package version to `2.34.0-pre1`
        - Updates `Grpc.Tools` package version to `2.34.0`
- `KubernetesSample` 
    - `StockData.csproj` project related updates
        - Updates project file.
        - Updates `Grpc.AspNetCore` package version to `2.34.0-pre1`
        - Updates `Dockerfile`
        - Corrects StockData API address
    - `StockWeb.csproj` project related updates
        - Updates project file. 
        - Updates `Google.Protobuf` to version `3.14.0`
        - Updates `Grpc.Net.ClientFactory` package to version `2.34.0-pre1`
        - Updates `Grpc.Tools` package to version `2.34.0`
        - Updates `Dockerfile`
