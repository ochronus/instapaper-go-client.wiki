# Instapaper's bookmark API
[Read more at the official Instapaper API docs page](https://www.instapaper.com/api)

## Operations
### List

```go
svc := instapaper.BookmarkServiceOp{
			Client: apiClient,
		}
		bookmarkList, err := svc.List(instapaper.BookmarkListRequestParams{
			Limit: 5,
		})
```