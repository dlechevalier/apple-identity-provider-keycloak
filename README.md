# Apple Identity Provider for Keycloak :apple:

This repository represents an extension for [Keycloak](https://www.keycloak.org), which
enables [Sign in with Apple](https://developer.apple.com/documentation/sign_in_with_apple) for web-based and native
applications (via `token-exchange`).

### Apple vs. the rest of the world

Since Apple does not comply 100% to the existing `OpenID Connect` standard, some customizations are necessary in order to make the _Apple
way_
compatible to Keycloak. Differences are as follows:

- If scopes were requested, Apple sends the `TokenResponse` as a `POST` request
- There's no `userinfo` endpoint. `email`, `firstName` and `lastName` are transmitted only the first time the user signs in with Apple.
- The `/token`-request must contain a client-secret (JWT) which is signed using a specific private key (`.p8` file).

## Installation

1. Make sure you have a copy of the latest [JAR](https://github.com/klausbetz/apple-identity-provider-keycloak/releases/latest) or include
   it as a Maven dependency <a href="https://jitpack.io/#klausbetz/apple-identity-provider-keycloak">
   <img src="https://jitpack.io/v/klausbetz/apple-identity-provider-keycloak.svg" alt="Release"></a>.
2. Deploy the JAR file to keycloak (by placing it in `/opt/keycloak/providers` inside your docker container; alternatively see
   this [guide](https://www.keycloak.org/docs/latest/server_development/index.html#registering-provider-implementations))
3. Keycloak might need a restart (or a fresh container when using docker)

See a [`Dockerfile` example](docs/README_docker_installation.md).

## Upgrading your existing installation

Please refer to [UPGRADE.md](UPGRADE.md). In rare cases, you are required to perform some steps to make the extension work again after an
upgrade.

## Compatibility

Since this package implements internal Keycloak SPIs, there's a chance this extension breaks with a new major version of Keycloak.

See [COMPATIBILITY.md](COMPATIBILITY.md) for the detailed, up-to-date compatibility matrix.
KC 26.7.3 and 26.8.3 are verified automatically by the integration test CI on every PR.
Older versions are verified manually.

**Which SPI version to use:**

| Keycloak Version | SPI Version | Notes |
|---|---|---|
| `>= 26.7.0` | `2.1.0` | ✅ This fork — CI-verified on KC 26.7.3 and 26.8.3 |
| `26.5.0 – 26.6.x` | `2.0.0` | This fork. On KC >= 26.7 its Apple token exchange is never called |
| `>= 26.7.0` | `1.18.0` | Last upstream klausbetz release |
| `26.5.0 – 26.6.x` | `1.17.0` | |
| `26.3.0 – 26.4.x` | `1.15.0 – 1.16.0` | |
| `25.0.0 – 26.2.x` | `1.13.0 – 1.14.0` | |
| `23.0.0 – 24.0.x` | `1.9.0 – 1.12.0` | |
| `22.0.0 – 22.0.x` | `1.7.0 – 1.8.0` | |
| `21.0.0 – 21.1.x` | `1.5.0 – 1.6.0` | :information_source: Admin UI does not display SPI properties |
| `20.0.0 – 20.0.x` | `1.3.0 – 1.4.1` | :information_source: Old Admin UI required |
| `17.0.0 – 19.0.x` | `1.2.0` | :information_source: Old Admin UI required |

See [COMPATIBILITY.md](COMPATIBILITY.md) for the full per-patch verification details.

:information_source: For Keycloak `v19` and `v20` you have to switch to the old Admin UI to use this extension (see this
paper [Keycloak 19.0.0 release](https://www.keycloak.org/2022/07/keycloak-1900-released.html#_new_admin_console_is_now_the_default_console))

## Configuration

Log into your Keycloak admin console and add `Apple` as new `Identity Provider` and get comfortable with the configuration options:

| Option                                  | Description                                                                                                                                                                                                    |
|-----------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Client ID (= Service ID)                | Your Service ID from your Apple Developer Account.                                                                                                                                                             |
| Client Secret                           | Raw content of p8 key file you get from your Apple Developer Account. **Keep this value secret** — it is a private key that grants the ability to authenticate users on your behalf.                           |
| Team ID                                 | Your Team ID obtained from your Apple Developer Account.                                                                                                                                                       |
| Key ID                                  | A key identifier obtained from your Apple Developer Account.                                                                                                                                                   |
| p8 Key                                  | (replaced by Client Secret since `v1.14.0`) Raw content of p8 key file you get from your Apple Developer Account.                                                                                              |
| Default Scopes                          | Scopes to request from Apple (for web-based logins). Defaults to `name%20email`                                                                                                                                |
| Token-Exchange links existing accounts  | Since `1.16.0`. If enabled, accounts are automatically linked to existing keycloak accounts (since the flow `first broker login` is not invoked for token exchanges that would take care of that automatically |

:raising_hand: If you are unsure where you get these values from your Apple Developer Account, you may want to check out
this [guide](https://github.com/klausbetz/apple-identity-provider-keycloak/wiki/Configuration-within-Apple-Developer-portal).

:warning: Make sure to add the keycloak broker-URL (`https://<keycloak-url>/realms/<realm>/broker/apple/endpoint`) to your valid redirect
URLs in your Apple Developer Account.

## E-Mail configuration for private relay
In case a user registers using a hidden email address from Apple (private relay) the sending mail address of your Keycloak realm needs to be whitelisted in the Apple Developer account. Otherwise users with private relay addresses will not receive any emails from Keycloak.
[See this documentation](https://developer.apple.com/help/account/capabilities/configure-private-email-relay-service/)

## Development

### Running tests

```bash
# Unit tests + coverage gate (65% line & branch)
./gradlew test jacocoTestCoverageVerification

# Integration tests — requires KC 26.6.0+ embedded test framework
./gradlew integrationTest

# Against a specific KC version
./gradlew integrationTest -PkcVersion=26.6.1
```

### Code style

This project uses [Spotless](https://github.com/diffplug/spotless) with Google Java Format.
Run `./gradlew spotlessApply` before committing.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full contribution guide.

## Troubleshooting

Please refer to the [wiki](https://github.com/klausbetz/apple-identity-provider-keycloak/wiki/Troubleshooting-the-configuration-from-Apple)
to figure out what's wrong.

## Token exchange

:point_right: If you are unsure whether you need token-exchange or not, check out
the [wiki](https://github.com/klausbetz/apple-identity-provider-keycloak/wiki/Do-you-need-token%E2%80%90exchange%3F).

Token exchange can be used to trade Apple tokens for Keycloak access- and refresh-tokens.  
This flow is mostly interesting for native applications like iOS apps, to provide native login options.

:point_right: For enabling token-exchange in Keycloak there is some configuration necessary (
see [Configure token-exchange](docs/CONFIGURE_TOKEN_EXCHANGE.md))

### 1. Using Apple ID-Token (recommended)

You want to use the `/token` endpoint of your realm to exchange an Apple ID-Token for Keycloak tokens.  
`<keycloak server url>/realms/<realm>/protocol/openid-connect/token`  
`application/x-www-form-urlencoded`

| Parameter            | Description                                                                                                                                                                                                       |
|----------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `client_id`          | the client id of your Keycloak client                                                                                                                                                                             |
| `grant_type`         | `urn:ietf:params:oauth:grant-type:token-exchange`                                                                                                                                                                 |
| `subject_token`      | ID-Token from Apple                                                                                                                                                                                               |
| `subject_issuer`     | `apple` (the name of the social provider in keycloak)                                                                                                                                                             |
| `subject_token_type` | `urn:ietf:params:oauth:token-type:id_token`                                                                                                                                                                       |
| `user_profile`       | `{ "name": { "firstName": string, "lastName": string }, "email": string }` optional. The JSON string that Apple sends on the first login (only required for the first login if you want to store the user's name) |

### 2. Using Apple `authorization_code`

![token exchange](docs/token_exchange.png)

#### Details

Looking at `3` from the image above, you want to use the `/token` endpoint of your realm to exchange an Apple `authorizationCode` for
Keycloak tokens.  
`<keycloak server url>/realms/<realm>/protocol/openid-connect/token`  
`application/x-www-form-urlencoded`

| Parameter          | Description                                                                                                                                                                                                        |
|--------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `client_id`        | the client id of your Keycloak client                                                                                                                                                                              |
| `grant_type`       | `urn:ietf:params:oauth:grant-type:token-exchange`                                                                                                                                                                  |
| `subject_token`    | `authorizationCode` from Apple                                                                                                                                                                                     |
| `subject_issuer`   | `apple` (the name of the social provider in keycloak)                                                                                                                                                              |
| `user_profile`     | `{ "name": { "firstName": string, "lastName": string }, "email": string }` optional. The JSON string that Apple sends on the first login (only required for the first login  if you want to store the user's name) |
| `app_identifier`   | the ServiceID/BundleID the authorization was invoked with. You can omit this field if the ServiceID in Keycloak is the same as the BundleID                                                                        |
| `app_redirect_uri` | the Redirect URI the authorization was invoked with (since `1.16.0`)                                                                                                                                               |

