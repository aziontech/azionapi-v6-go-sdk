# BuildAndActivateRequestResourcesInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ResourceId** | **int64** |  | 
**ResourceType** | **string** |  | 
**VersionId** | Pointer to [**ReleaseCreateRequestResourcesInnerVersionId**](ReleaseCreateRequestResourcesInnerVersionId.md) |  | [optional] 

## Methods

### NewBuildAndActivateRequestResourcesInner

`func NewBuildAndActivateRequestResourcesInner(resourceId int64, resourceType string, ) *BuildAndActivateRequestResourcesInner`

NewBuildAndActivateRequestResourcesInner instantiates a new BuildAndActivateRequestResourcesInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBuildAndActivateRequestResourcesInnerWithDefaults

`func NewBuildAndActivateRequestResourcesInnerWithDefaults() *BuildAndActivateRequestResourcesInner`

NewBuildAndActivateRequestResourcesInnerWithDefaults instantiates a new BuildAndActivateRequestResourcesInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetResourceId

`func (o *BuildAndActivateRequestResourcesInner) GetResourceId() int64`

GetResourceId returns the ResourceId field if non-nil, zero value otherwise.

### GetResourceIdOk

`func (o *BuildAndActivateRequestResourcesInner) GetResourceIdOk() (*int64, bool)`

GetResourceIdOk returns a tuple with the ResourceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceId

`func (o *BuildAndActivateRequestResourcesInner) SetResourceId(v int64)`

SetResourceId sets ResourceId field to given value.


### GetResourceType

`func (o *BuildAndActivateRequestResourcesInner) GetResourceType() string`

GetResourceType returns the ResourceType field if non-nil, zero value otherwise.

### GetResourceTypeOk

`func (o *BuildAndActivateRequestResourcesInner) GetResourceTypeOk() (*string, bool)`

GetResourceTypeOk returns a tuple with the ResourceType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceType

`func (o *BuildAndActivateRequestResourcesInner) SetResourceType(v string)`

SetResourceType sets ResourceType field to given value.


### GetVersionId

`func (o *BuildAndActivateRequestResourcesInner) GetVersionId() ReleaseCreateRequestResourcesInnerVersionId`

GetVersionId returns the VersionId field if non-nil, zero value otherwise.

### GetVersionIdOk

`func (o *BuildAndActivateRequestResourcesInner) GetVersionIdOk() (*ReleaseCreateRequestResourcesInnerVersionId, bool)`

GetVersionIdOk returns a tuple with the VersionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersionId

`func (o *BuildAndActivateRequestResourcesInner) SetVersionId(v ReleaseCreateRequestResourcesInnerVersionId)`

SetVersionId sets VersionId field to given value.

### HasVersionId

`func (o *BuildAndActivateRequestResourcesInner) HasVersionId() bool`

HasVersionId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


