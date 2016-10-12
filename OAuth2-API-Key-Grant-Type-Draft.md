Please be aware that this document is work in progress and not done by any means. Please be aware that any implementation of this draft in fosite is subject to change and should not be used in a production environment.

# API Key Credentials Grant

API Keys are used to identify and authorize API calls, for quota checking or other logic. Google Maps for example requires An API Key in order to be able to display the data. An API Key is issued as an access token so it can be revoked using RFC 7009. An API Key is issued on behalf of an OAuth 2.0 Client and SHOULD have a subset of the Client's capabilities, that can be set using the scope parameter.

An API key can be updated by providing an `access_token` parameter and it SHOULD contain an whitelist of allowed urls, allowed android namespaces or allowed ios namespaces.

# Authorization Request and Response

## Access Token Request

```
POST /token HTTP/1.1
Host: server.example.com
Authorization: Basic czZCaGRSa3F0MzpnWDFmQmF0M2JW
Content-Type: application/x-www-form-urlencoded

grant_type=api_key
access_token=AIzaSyDpoRrKVcfWXvUAvUrJ3k2JYLT-4PatY5s
scope=foo bar baz
allowed_urls=*.host.com/* www.host.com/path/* www.host.com/with%20spaces
allowed_ios_namespaces=com.example.MyApp
allowed_android_namespaces=<tbd>
```

## Access Token Response

If the access token request is valid and authorized, the authorization server issues an access token as described in RFC6749 Section 5.1.  A refresh token SHOULD NOT be included.  If the request failed client authentication or is invalid, the authorization server returns an error response as described in RFC6749 Section 5.2.

```
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
Cache-Control: no-store
Pragma: no-cache

{
  "access_token":"AIzaSyDpoRrKVcfWXvUAvUrJ3k2JYLT-4PatY5s",
  "token_type":"api_key"
}
```

# Introspection

RFC 7662 (OAuth 2.0 Token Introspection) specifies that the authorization server can either require additional parameters at the endpoint or choose a validation method of it's choosing. This implies, that we can add custom logic to API Key introspection, verifying the namespace, for example. The challenge is to determine wether an access token is an API Key or not. This could be done by looking up the grant type of the access token.