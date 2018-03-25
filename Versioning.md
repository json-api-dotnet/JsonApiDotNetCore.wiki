The goal for future versioning is to follow ASP.Net Core's major version. This should help ease the upgrade process for users when they plan on upgrading Microsoft's packages. We did not have the foresight to implement this prior to v3, so below is a table that should help communicate our intent.

| JADNC Version   | AspNetCore Version | Operations Support | LTS |
|-----------------|--------------------|--------------------|-----|
| 2.1.10 (current)| 1.1.*              | -                  |     |
| 2.2.0           | 2.0.*              | beta               |     |
| 2.2.1           | 2.0.*              | ✓                  | TBD |
| 2.2.0           | 2.0.*              | ✓                  |     |
| 3.0.*           | 3.0.*              | ✓                  |     |
| 3.1.*           | 3.1.*              | ✓                  |     |

## Breaking changes
 - [2.1 → 2.2](https://github.com/json-api-dotnet/JsonApiDotNetCore/issues/216)
 - [2.x → 3.0](https://github.com/json-api-dotnet/JsonApiDotNetCore/issues/198)