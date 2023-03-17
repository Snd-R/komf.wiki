use komga or kavita in place of {media-server}

`GET /{media-server}/providers` - list of enabled metadata providers. Optional `libraryId` parameter can be used for library providers

`GET /{media-server}/search?name=...` - search results from enabled metadata providers. Optional `libraryId` parameter can be used for
library providers

`POST /{media-server}/identify` - set series metadata from specified provider

```json
{
  "libraryId": "09TDSWK3Q0XRA",
  "seriesId": "07XF6HKAWHHV4",
  "provider": "MANGA_UPDATES",
  "providerSeriesId": "1"
}
```

`POST /{media-server}/match/library/{libraryId}/series/{seriesId}`try to match series

`POST /{media-server}/match/library/{libraryId}` try to match series of a library

`POST /{media-server}/reset/library/{libraryId}/series/{seriesId}` reset all metadata of a series

`POST /{media-server}/reset/library/{libraryId}` reset metadata of all series in a library
