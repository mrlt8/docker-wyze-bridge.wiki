> [!IMPORTANT]
> As of April 2024, it is strongly recommended to create and use an API Key and ID for compatibility with changes to the Wyze Authentication API ([#1163](https://github.com/mrlt8/docker-wyze-bridge/issues/1163)).

# Developer API Authentication

A free API Key and API Key ID can be obtained from the developer portal: https://developer-api-console.wyze.com/#/apikey/view

For more information, please see the official [documentation](https://support.wyze.com/hc/en-us/articles/16129834216731-Creating-an-API-Key) on creating an API key.

## Docker compose

```yaml
environment:
    - WYZE_EMAIL=me@email.com
    - WYZE_PASSWORD=myPassword
    - API_ID=My-Unique-KeyID-From-WYZE
    - API_KEY=MySecretApiKeyFromWyze
```

## Docker run

```
docker run \
  -e WYZE_EMAIL=me@email.com \
  -e WYZE_PASSWORD=myPassword \
  -e API_ID=My-Unique-KeyID-From-WYZE \
  -e API_KEY=MySecretApiKeyFromWyze \
  -p 8554:8554 -p 8888:8888 -p 5000:5000 \
  mrlt8/wyze-bridge
```

## WebUI login

To enter your credentials and API key/ID using the webUI, simply start the container without defining your credentials, and you'll be prompted to enter your credentials through the WebUI:

<img width="626" alt="webui" src="https://github.com/mrlt8/docker-wyze-bridge/assets/67088095/de3ca714-cefa-4581-8aea-9445cad796c8">


# Token Based Authentication

The bridge can also use an active `refresh` or `access` token even if you don't have a developer key.
> [!TIP] 
> You can view your access token by logging into `https://my.wyze.com` and visiting `https://services.wyze.com/api/v2/santa/refresh?tag=webview`

## Docker compose

```yaml
environment:
    - REFRESH_TOKEN=myRefreshToken

or 

environment:
    - ACCESS_TOKEN=myAccessToken
```
## Docker run

```
docker run -e REFRESH_TOKEN=myRefreshToken -p 8554:8554 -p 8888:8888 -p 5000:5000 mrlt8/wyze-bridge

or

docker run -e ACCESS_TOKEN=myAccessToken -p 8554:8554 -p 8888:8888 -p 5000:5000 mrlt8/wyze-bridge
```

## WebUI
> [!TIP]
> The access token field supports JSON, so you can copy and paste the response from wyze directly into the WebUI and have it parse out the token.

<img width="636" alt="webui" src="https://github.com/mrlt8/docker-wyze-bridge/assets/67088095/0e665777-e7a0-4ff8-b42d-149a00d37053">
