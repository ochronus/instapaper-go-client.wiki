# Basics, authentication and conventions

[Instapaper's API](https://www.instapaper.com/api) uses OAuth v1a.
If you want to access the full API, you need two things:
1. OAuth client credentials (a client ID and a client secret) - you need to request them [here](https://www.instapaper.com/main/request_oauth_consumer_token).
2. Your username (usually your email address) and password for Instapaper.

You can instantiate a new client like this:
```go
apiClient, err := instapaper.NewClient("YOUR CLIENT ID", "YOUR CLIENT SECRET", 
                                       "YOUR INSTAPAPER EMAIL ADDRESS", "YOUR INSTAPAPER PASSWORD")
```