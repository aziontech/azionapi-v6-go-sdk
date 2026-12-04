# PublishVersionRequestResourcesInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ResourceType** | **string** | Kind of resource the version points at | 
**ResourceId** | **string** | Resource id | 
**ResourceVersion** | **string** | The version_id of the resource version, as its owner lists it. Required: a reference without one cannot enter a release. | 

## Methods

### NewPublishVersionRequestResourcesInner

`func NewPublishVersionRequestResourcesInner(resourceType string, resourceId string, resourceVersion string, ) *PublishVersionRequestResourcesInner`

NewPublishVersionRequestResourcesInner instantiates a new PublishVersionRequestResourcesInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPublishVersionRequestResourcesInnerWithDefaults

`func NewPublishVersionRequestResourcesInnerWithDefaults() *PublishVersionRequestResourcesInner`

NewPublishVersionRequestResourcesInnerWithDefaults instantiates a new PublishVersionRequestResourcesInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetResourceType

`func (o *PublishVersionRequestResourcesInner) GetResourceType() string`

GetResourceType returns the ResourceType field if non-nil, zero value otherwise.

### GetResourceTypeOk

`func (o *PublishVersionRequestResourcesInner) GetResourceTypeOk() (*string, bool)`

GetResourceTypeOk returns a tuple with the ResourceType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceType

`func (o *PublishVersionRequestResourcesInner) SetResourceType(v string)`

SetResourceType sets ResourceType field to given value.


### GetResourceId

`func (o *PublishVersionRequestResourcesInner) GetResourceId() string`

GetResourceId returns the ResourceId field if non-nil, zero value otherwise.

### GetResourceIdOk

`func (o *PublishVersionRequestResourcesInner) GetResourceIdOk() (*string, bool)`

GetResourceIdOk returns a tuple with the ResourceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceId

`func (o *PublishVersionRequestResourcesInner) SetResourceId(v string)`

SetResourceId sets ResourceId field to given value.


### GetResourceVersion

`func (o *PublishVersionRequestResourcesInner) GetResourceVersion() string`

GetResourceVersion returns the ResourceVersion field if non-nil, zero value otherwise.

### GetResourceVersionOk

`func (o *PublishVersionRequestResourcesInner) GetResourceVersionOk() (*string, bool)`

GetResourceVersionOk returns a tuple with the ResourceVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceVersion

`func (o *PublishVersionRequestResourcesInner) SetResourceVersion(v string)`

SetResourceVersion sets ResourceVersion field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


