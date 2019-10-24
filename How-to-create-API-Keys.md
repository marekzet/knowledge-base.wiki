# Creating API Keys
## API Key Generation
Because the API key itself is an identity by which to identify the application or the user, it needs to be unique, random and non-guessable. API keys that are generated must also use Alphanumeric and special characters. An example of such an API key is `zaCELgL.0imfnc8mVLWwsAawjYr4Rx-Af50DDqtlx`.

## API Key Storage
Since the API key provides direct access to data, it’s pretty much like a password that a user of a web or mobile app provides to gain access to the same data.

We don’t need to know the raw API key, but just need to validate that the key is correct. So instead of storing the key in plain text (bad) or encrypting it, we should store it as a hashed value within our database.

## Presenting the API Key to users
API key should be shown only once to the user, at the time of creation. If he forget to copy key and store it safely he'd need to generate a new token. In this case previous token gets revoked and cannot be used anymore.

Example message to the user:
```
New API Key created: zaCELgL.0imfnc8mVLWwsAawjYr4Rx-Af50DDqtlx

For security reasons, this will be the only time you see your user API token. 
Please save this token somewhere. You will have to regenerate it if you lose it.
```

## Control Access
Control access level with scopes. For example:
* if you need an API key to just send emails, you can generate an API key with the scope as “email.send”
* if the end user has multiple servers and each carries out a specific action, then a separate API key can be generated with a specific scope.

## Rate limiting API keys
Protect your API from DDoS like attacks and performance issues by limiting number of requests and/or quantity of data clients can consume.

If a user sends too many requests, API rate limiting can throttle client connections instead of disconnecting them immediately. Throttling lets clients still use your services while still protecting your API.

## References
* [Best practices for building secure API Keys](https://www.freecodecamp.org/news/best-practices-for-building-api-keys-97c26eabfea9/)
* [Everything You Need To Know About API Rate Limiting](https://nordicapis.com/everything-you-need-to-know-about-api-rate-limiting/)