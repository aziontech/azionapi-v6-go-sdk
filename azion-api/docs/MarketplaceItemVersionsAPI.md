# \MarketplaceItemVersionsAPI

All URIs are relative to *https://stage-api.azion.com/v6*

Method | HTTP request | Description
------------- | ------------- | -------------
[**PublishMarketplaceItemVersion**](MarketplaceItemVersionsAPI.md#PublishMarketplaceItemVersion) | **Post** /marketplace/items/{publisher}/{item}/versions | Publish a version
[**UpdateMarketplaceItemTag**](MarketplaceItemVersionsAPI.md#UpdateMarketplaceItemTag) | **Put** /marketplace/items/{publisher}/{item}/tags/{tag} | Point a named tag



## PublishMarketplaceItemVersion

> VersionResponse PublishMarketplaceItemVersion(ctx, item, publisher).PublishVersionRequest(publishVersionRequest).Execute()

Publish a version



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID"
)

func main() {
	item := "item_example" // string | A unique value identifying the item.
	publisher := "publisher_example" // string | A unique value identifying the publisher.
	publishVersionRequest := *openapiclient.NewPublishVersionRequest([]openapiclient.PublishVersionRequestResourcesInner{*openapiclient.NewPublishVersionRequestResourcesInner("network_list", "9988", "AT001001")}) // PublishVersionRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MarketplaceItemVersionsAPI.PublishMarketplaceItemVersion(context.Background(), item, publisher).PublishVersionRequest(publishVersionRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MarketplaceItemVersionsAPI.PublishMarketplaceItemVersion``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PublishMarketplaceItemVersion`: VersionResponse
	fmt.Fprintf(os.Stdout, "Response from `MarketplaceItemVersionsAPI.PublishMarketplaceItemVersion`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**item** | **string** | A unique value identifying the item. | 
**publisher** | **string** | A unique value identifying the publisher. | 

### Other Parameters

Other parameters are passed through a pointer to a apiPublishMarketplaceItemVersionRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **publishVersionRequest** | [**PublishVersionRequest**](PublishVersionRequest.md) |  | 

### Return type

[**VersionResponse**](VersionResponse.md)

### Authorization

[TokenAuth](../README.md#TokenAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateMarketplaceItemTag

> TagResponse UpdateMarketplaceItemTag(ctx, item, publisher, tag).MoveTagRequest(moveTagRequest).Execute()

Point a named tag



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID"
)

func main() {
	item := "item_example" // string | A unique value identifying the item.
	publisher := "publisher_example" // string | A unique value identifying the publisher.
	tag := "tag_example" // string | Name of the tag: lowercase words joined by single hyphens.
	moveTagRequest := *openapiclient.NewMoveTagRequest("1.1.0") // MoveTagRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MarketplaceItemVersionsAPI.UpdateMarketplaceItemTag(context.Background(), item, publisher, tag).MoveTagRequest(moveTagRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MarketplaceItemVersionsAPI.UpdateMarketplaceItemTag``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateMarketplaceItemTag`: TagResponse
	fmt.Fprintf(os.Stdout, "Response from `MarketplaceItemVersionsAPI.UpdateMarketplaceItemTag`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**item** | **string** | A unique value identifying the item. | 
**publisher** | **string** | A unique value identifying the publisher. | 
**tag** | **string** | Name of the tag: lowercase words joined by single hyphens. | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateMarketplaceItemTagRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



 **moveTagRequest** | [**MoveTagRequest**](MoveTagRequest.md) |  | 

### Return type

[**TagResponse**](TagResponse.md)

### Authorization

[TokenAuth](../README.md#TokenAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

