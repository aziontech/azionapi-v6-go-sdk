# ReleaseCreateRequestResourcesInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ResourceId** | **int64** |  | 
**ResourceType** | **string** |  | 
**VersionId** | [**ReleaseCreateRequestResourcesInnerVersionId**](ReleaseCreateRequestResourcesInnerVersionId.md) |  | 

## Methods

### NewReleaseCreateRequestResourcesInner

`func NewReleaseCreateRequestResourcesInner(resourceId int64, resourceType string, versionId ReleaseCreateRequestResourcesInnerVersionId, ) *ReleaseCreateRequestResourcesInner`

NewReleaseCreateRequestResourcesInner instantiates a new ReleaseCreateRequestResourcesInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewReleaseCreateRequestResourcesInnerWithDefaults

`func NewReleaseCreateRequestResourcesInnerWithDefaults() *ReleaseCreateRequestResourcesInner`

NewReleaseCreateRequestResourcesInnerWithDefaults instantiates a new ReleaseCreateRequestResourcesInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetResourceId

`func (o *ReleaseCreateRequestResourcesInner) GetResourceId() int64`

GetResourceId returns the ResourceId field if non-nil, zero value otherwise.

### GetResourceIdOk

`func (o *ReleaseCreateRequestResourcesInner) GetResourceIdOk() (*int64, bool)`

GetResourceIdOk returns a tuple with the ResourceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceId

`func (o *ReleaseCreateRequestResourcesInner) SetResourceId(v int64)`

SetResourceId sets ResourceId field to given value.


### GetResourceType

`func (o *ReleaseCreateRequestResourcesInner) GetResourceType() string`

GetResourceType returns the ResourceType field if non-nil, zero value otherwise.

### GetResourceTypeOk

`func (o *ReleaseCreateRequestResourcesInner) GetResourceTypeOk() (*string, bool)`

GetResourceTypeOk returns a tuple with the ResourceType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceType

`func (o *ReleaseCreateRequestResourcesInner) SetResourceType(v string)`

SetResourceType sets ResourceType field to given value.


### GetVersionId

`func (o *ReleaseCreateRequestResourcesInner) GetVersionId() ReleaseCreateRequestResourcesInnerVersionId`

GetVersionId returns the VersionId field if non-nil, zero value otherwise.

### GetVersionIdOk

`func (o *ReleaseCreateRequestResourcesInner) GetVersionIdOk() (*ReleaseCreateRequestResourcesInnerVersionId, bool)`

GetVersionIdOk returns a tuple with the VersionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersionId

`func (o *ReleaseCreateRequestResourcesInner) SetVersionId(v ReleaseCreateRequestResourcesInnerVersionId)`

SetVersionId sets VersionId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


