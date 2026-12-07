# \MarketplaceItemsAPI

All URIs are relative to *https://stage-api.azion.com/v6*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ListMarketplaceItems**](MarketplaceItemsAPI.md#ListMarketplaceItems) | **Get** /marketplace/items | List Items
[**RetrieveMarketplaceItem**](MarketplaceItemsAPI.md#RetrieveMarketplaceItem) | **Get** /marketplace/items/{publisher}/{item} | Retrieve details of an Item



## ListMarketplaceItems

> PaginatedItemList ListMarketplaceItems(ctx).Acquired(acquired).Catalog(catalog).Category(category).CreatedAtGte(createdAtGte).CreatedAtLte(createdAtLte).Featured(featured).Fields(fields).ItemType(itemType).Name(name).NewRelease(newRelease).Ordering(ordering).Page(page).PageSize(pageSize).Pricing(pricing).Publisher(publisher).Search(search).Execute()

List Items



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID"
)

func main() {
	acquired := true // bool | Only items the account already acquired (optional)
	catalog := "catalog_example" // string | Filter by catalog slug (optional)
	category := []string{"Inner_example"} // []string | Filter by category slug (up to 20) (optional)
	createdAtGte := time.Now() // time.Time | Filter by creation date greater than or equal (ISO-8601) (optional)
	createdAtLte := time.Now() // time.Time | Filter by creation date less than or equal (ISO-8601) (optional)
	featured := true // bool | Filter by the featured flag (optional)
	fields := "fields_example" // string | Comma-separated list of field names to include in the response. (optional)
	itemType := "itemType_example" // string | Filter by item type slug (optional)
	name := "name_example" // string | Filter by item name (case-insensitive substring match) (optional)
	newRelease := true // bool | Filter by the new release flag (optional)
	ordering := "ordering_example" // string | Which field to use when ordering the results. (Valid fields: name, created_at, last_modified, id) Unknown names answer 400. (optional)
	page := int64(789) // int64 | A page number within the paginated result set. (optional)
	pageSize := int32(56) // int32 | A numeric value that indicates the number of items per page. (optional)
	pricing := []string{"Inner_example"} // []string | Filter by pricing model (optional)
	publisher := "publisher_example" // string | Filter by publisher slug (optional)
	search := "search_example" // string | A search term to filter results. Searches across the following fields: name, slug. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MarketplaceItemsAPI.ListMarketplaceItems(context.Background()).Acquired(acquired).Catalog(catalog).Category(category).CreatedAtGte(createdAtGte).CreatedAtLte(createdAtLte).Featured(featured).Fields(fields).ItemType(itemType).Name(name).NewRelease(newRelease).Ordering(ordering).Page(page).PageSize(pageSize).Pricing(pricing).Publisher(publisher).Search(search).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MarketplaceItemsAPI.ListMarketplaceItems``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListMarketplaceItems`: PaginatedItemList
	fmt.Fprintf(os.Stdout, "Response from `MarketplaceItemsAPI.ListMarketplaceItems`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListMarketplaceItemsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **acquired** | **bool** | Only items the account already acquired | 
 **catalog** | **string** | Filter by catalog slug | 
 **category** | **[]string** | Filter by category slug (up to 20) | 
 **createdAtGte** | **time.Time** | Filter by creation date greater than or equal (ISO-8601) | 
 **createdAtLte** | **time.Time** | Filter by creation date less than or equal (ISO-8601) | 
 **featured** | **bool** | Filter by the featured flag | 
 **fields** | **string** | Comma-separated list of field names to include in the response. | 
 **itemType** | **string** | Filter by item type slug | 
 **name** | **string** | Filter by item name (case-insensitive substring match) | 
 **newRelease** | **bool** | Filter by the new release flag | 
 **ordering** | **string** | Which field to use when ordering the results. (Valid fields: name, created_at, last_modified, id) Unknown names answer 400. | 
 **page** | **int64** | A page number within the paginated result set. | 
 **pageSize** | **int32** | A numeric value that indicates the number of items per page. | 
 **pricing** | **[]string** | Filter by pricing model | 
 **publisher** | **string** | Filter by publisher slug | 
 **search** | **string** | A search term to filter results. Searches across the following fields: name, slug. | 

### Return type

[**PaginatedItemList**](PaginatedItemList.md)

### Authorization

[TokenAuth](../README.md#TokenAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RetrieveMarketplaceItem

> ItemResponse RetrieveMarketplaceItem(ctx, item, publisher).Fields(fields).Execute()

Retrieve details of an Item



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
	fields := "fields_example" // string | Comma-separated list of field names to include in the response. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MarketplaceItemsAPI.RetrieveMarketplaceItem(context.Background(), item, publisher).Fields(fields).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MarketplaceItemsAPI.RetrieveMarketplaceItem``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RetrieveMarketplaceItem`: ItemResponse
	fmt.Fprintf(os.Stdout, "Response from `MarketplaceItemsAPI.RetrieveMarketplaceItem`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**item** | **string** | A unique value identifying the item. | 
**publisher** | **string** | A unique value identifying the publisher. | 

### Other Parameters

Other parameters are passed through a pointer to a apiRetrieveMarketplaceItemRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **fields** | **string** | Comma-separated list of field names to include in the response. | 

### Return type

[**ItemResponse**](ItemResponse.md)

### Authorization

[TokenAuth](../README.md#TokenAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

