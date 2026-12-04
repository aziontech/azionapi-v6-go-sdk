# \MarketplaceAcquisitionsAPI

All URIs are relative to *https://stage-api.azion.com/v6*

Method | HTTP request | Description
------------- | ------------- | -------------
[**AcquireMarketplaceItem**](MarketplaceAcquisitionsAPI.md#AcquireMarketplaceItem) | **Post** /marketplace/items/{publisher}/{item}/acquisitions | Acquire an item



## AcquireMarketplaceItem

> AcquisitionResponse AcquireMarketplaceItem(ctx, item, publisher).AcquireItemRequest(acquireItemRequest).Execute()

Acquire an item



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
	acquireItemRequest := *openapiclient.NewAcquireItemRequest() // AcquireItemRequest |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MarketplaceAcquisitionsAPI.AcquireMarketplaceItem(context.Background(), item, publisher).AcquireItemRequest(acquireItemRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MarketplaceAcquisitionsAPI.AcquireMarketplaceItem``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `AcquireMarketplaceItem`: AcquisitionResponse
	fmt.Fprintf(os.Stdout, "Response from `MarketplaceAcquisitionsAPI.AcquireMarketplaceItem`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**item** | **string** | A unique value identifying the item. | 
**publisher** | **string** | A unique value identifying the publisher. | 

### Other Parameters

Other parameters are passed through a pointer to a apiAcquireMarketplaceItemRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **acquireItemRequest** | [**AcquireItemRequest**](AcquireItemRequest.md) |  | 

### Return type

[**AcquisitionResponse**](AcquisitionResponse.md)

### Authorization

[TokenAuth](../README.md#TokenAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

