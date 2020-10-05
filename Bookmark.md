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
This returns a `BookmarkListResponse` instance:
```go
type BookmarkListResponse struct {
	Bookmarks   []Bookmark
	Highlights  []Highlight
	RawResponse string
}
```

The `RawResponse` field contanins the unmodified response from Instapaper in case you want to decode it yourself or debug what's happening.
You can use a `BookmarkListRequestParams` instance to define what you want returned:
```go
type BookmarkListRequestParams struct {
	Limit           int
	Skip            []Bookmark
	CustomHaveParam string
	Folder          string
}
```
`Limit` is the maximum number of bookmarks the API should return - the maximum is 500.

You can optionally pass a slice of bookmarks for `Skip` so the response won't contain them. Instapaper has a more intricate way of filtering out bookmarks, so you can pass your custom filtering string with `CustomHaveParam` - if this field is not empty, `Skip` will not be passed in the API call. The weird name is related to how it's called in the API itself. [Read more at the official Instapaper API docs page](https://www.instapaper.com/api)

Finally, you can get bookmarks from a specific folder by filling out the `Folder` parameter.

There's also a default set of parameters defined: `DefaultBookmarkListRequestParams` - this does no filtering and maxes out the number of returned items to 500.

### GetText
Returns the specified bookmark's processed text-view HTML, which is always text/html encoded as UTF-8.
```go
txt, err := svc.GetText(bookmarkList.Bookmarks[0].ID)
```

### Star and Unstar
Stars or un-stars the specific bookmark
```go
err := svc.Star(bookmarkList.Bookmarks[0].ID)
err = svc.UnStar(bookmarkList.Bookmarks[0].ID)
```

### Archive and UnArchive
Archives or un-archives the specific bookmark
```go
err := svc.Archive(bookmarkList.Bookmarks[0].ID)
err = svc.UnArchive(bookmarkList.Bookmarks[0].ID)
```

### DeletePermanently
WARNING this permanently deletes the specific bookmark!!!
```go
err := svc.DeletePermanently(bookmarkList.Bookmarks[0].ID)
```

### Move
Moves the bookmark to a specific folder
```go
err := svc.Move(bookmarkList.Bookmarks[0].ID, instapaper.FolderIDArchive) // equivalent to archiving in this case
err = svc.Move(bookmarkList.Bookmarks[0].ID, "12345") // Folder IDs are strings. I know, weird API :)
```

### UpdateReadProgress
Updates the read progress percentage on a specific bookmark
```go
err := svc.UpdateReadProgress(bookmarkList.Bookmarks[0].ID, 0.5, 0)
```
The first parameter is a float32 between 0.0 and 1.0 representing the read progress percentage.

The second parameter is an optional Unix timestamp of when the update happened. If 0 is given, the current Unix timestamp is passed to the API call.

