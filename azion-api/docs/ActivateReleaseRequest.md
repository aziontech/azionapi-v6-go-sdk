# ActivateReleaseRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DeploymentVersionId** | Pointer to **string** |  | [optional] 
**Canary** | Pointer to [**CanaryRequest**](CanaryRequest.md) |  | [optional] 

## Methods

### NewActivateReleaseRequest

`func NewActivateReleaseRequest() *ActivateReleaseRequest`

NewActivateReleaseRequest instantiates a new ActivateReleaseRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewActivateReleaseRequestWithDefaults

`func NewActivateReleaseRequestWithDefaults() *ActivateReleaseRequest`

NewActivateReleaseRequestWithDefaults instantiates a new ActivateReleaseRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDeploymentVersionId

`func (o *ActivateReleaseRequest) GetDeploymentVersionId() string`

GetDeploymentVersionId returns the DeploymentVersionId field if non-nil, zero value otherwise.

### GetDeploymentVersionIdOk

`func (o *ActivateReleaseRequest) GetDeploymentVersionIdOk() (*string, bool)`

GetDeploymentVersionIdOk returns a tuple with the DeploymentVersionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeploymentVersionId

`func (o *ActivateReleaseRequest) SetDeploymentVersionId(v string)`

SetDeploymentVersionId sets DeploymentVersionId field to given value.

### HasDeploymentVersionId

`func (o *ActivateReleaseRequest) HasDeploymentVersionId() bool`

HasDeploymentVersionId returns a boolean if a field has been set.

### GetCanary

`func (o *ActivateReleaseRequest) GetCanary() CanaryRequest`

GetCanary returns the Canary field if non-nil, zero value otherwise.

### GetCanaryOk

`func (o *ActivateReleaseRequest) GetCanaryOk() (*CanaryRequest, bool)`

GetCanaryOk returns a tuple with the Canary field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCanary

`func (o *ActivateReleaseRequest) SetCanary(v CanaryRequest)`

SetCanary sets Canary field to given value.

### HasCanary

`func (o *ActivateReleaseRequest) HasCanary() bool`

HasCanary returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


