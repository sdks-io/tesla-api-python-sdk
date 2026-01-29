
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | `Environment` | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| http_client_instance | `Union[Session, HttpClientProvider]` | The Http Client passed from the sdk user for making requests |
| override_http_client_configuration | `bool` | The value which determines to override properties of the passed Http Client from the sdk user |
| http_call_back | `HttpCallBack` | The callback value that is invoked before and after an HTTP call is made to an endpoint |
| timeout | `float` | The value to use for connection timeout. <br> **Default: 60** |
| max_retries | `int` | The number of times to retry an endpoint call if it fails. <br> **Default: 0** |
| backoff_factor | `float` | A backoff factor to apply between attempts after the second try. <br> **Default: 2** |
| retry_statuses | `Array of int` | The http statuses on which retry is to be done. <br> **Default: [408, 413, 429, 500, 502, 503, 504, 521, 522, 524]** |
| retry_methods | `Array of string` | The http methods on which retry is to be done. <br> **Default: ["GET", "PUT"]** |
| proxy_settings | [`ProxySettings`](../doc/proxy-settings.md) | Optional proxy configuration to route HTTP requests through a proxy server. |
| logging_configuration | [`LoggingConfiguration`](../doc/logging-configuration.md) | The SDK logging configuration for API calls |
| bearer_auth_credentials | [`BearerAuthCredentials`](auth/oauth-2-bearer-token.md) | The credential object for OAuth 2 Bearer token |
| thirdpartytoken_credentials | [`ThirdpartytokenCredentials`](auth/oauth-2-authorization-code-grant.md) | The credential object for OAuth 2 Authorization Code Grant |

The API client can be initialized as follows:

## Code-Based Client Initialization

```python
import logging

from teslafleetmanagementapi.configuration import Environment
from teslafleetmanagementapi.http.auth.bearer_auth import BearerAuthCredentials
from teslafleetmanagementapi.http.auth.thirdpartytoken import ThirdpartytokenCredentials
from teslafleetmanagementapi.logging.configuration.api_logging_configuration import LoggingConfiguration
from teslafleetmanagementapi.logging.configuration.api_logging_configuration import RequestLoggingConfiguration
from teslafleetmanagementapi.logging.configuration.api_logging_configuration import ResponseLoggingConfiguration
from teslafleetmanagementapi.models.o_auth_scope_thirdpartytoken import OAuthScopeThirdpartytoken
from teslafleetmanagementapi.teslafleetmanagementapi_client import TeslafleetmanagementapiClient

client = TeslafleetmanagementapiClient(
    bearer_auth_credentials=BearerAuthCredentials(
        access_token='AccessToken'
    ),
    thirdpartytoken_credentials=ThirdpartytokenCredentials(
        o_auth_client_id='OAuthClientId',
        o_auth_client_secret='OAuthClientSecret',
        o_auth_redirect_uri='OAuthRedirectUri',
        o_auth_scopes=[
            OAuthScopeThirdpartytoken.OPENID,
            OAuthScopeThirdpartytoken.OFFLINE_ACCESS
        ]
    ),
    environment=Environment.PRODUCTION,
    logging_configuration=LoggingConfiguration(
        log_level=logging.INFO,
        request_logging_config=RequestLoggingConfiguration(
            log_body=True
        ),
        response_logging_config=ResponseLoggingConfiguration(
            log_headers=True
        )
    )
)
```

## Environment-Based Client Initialization

```python
from teslafleetmanagementapi.teslafleetmanagementapi_client import TeslafleetmanagementapiClient

# Specify the path to your .env file if it’s located outside the project’s root directory.
client = TeslafleetmanagementapiClient.from_environment(dotenv_path='/path/to/.env')
```

See the [Environment-Based Client Initialization](../doc/environment-based-client-initialization.md) section for details.

## Tesla Fleet Management API Client

The gateway for the SDK. This class acts as a factory for the Controllers and also holds the configuration of the SDK.

## Controllers

| Name | Description |
|  --- | --- |
| charging | Gets ChargingController |
| energy | Gets EnergyController |
| partner | Gets PartnerController |
| user | Gets UserController |
| vehicles | Gets VehiclesController |
| vehicle_commands | Gets VehicleCommandsController |
| o_auth_authorization | Gets OAuthAuthorizationController |

