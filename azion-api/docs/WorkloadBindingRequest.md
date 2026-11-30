# WorkloadBindingRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**EnvironmentId** | **int64** |  | 
**DeploymentId** | **int64** |  | 
**Domains** | Pointer to [**[]PatchedWorkloadBindingRequestDomainsInner**](PatchedWorkloadBindingRequestDomainsInner.md) |  | [optional] 

## Methods

### NewWorkloadBindingRequest

`func NewWorkloadBindingRequest(environmentId int64, deploymentId int64, ) *WorkloadBindingRequest`

NewWorkloadBindingRequest instantiates a new WorkloadBindingRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWorkloadBindingRequestWithDefaults

`func NewWorkloadBindingRequestWithDefaults() *WorkloadBindingRequest`

NewWorkloadBindingRequestWithDefaults instantiates a new WorkloadBindingRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEnvironmentId

`func (o *WorkloadBindingRequest) GetEnvironmentId() int64`

GetEnvironmentId returns the EnvironmentId field if non-nil, zero value otherwise.

### GetEnvironmentIdOk

`func (o *WorkloadBindingRequest) GetEnvironmentIdOk() (*int64, bool)`

GetEnvironmentIdOk returns a tuple with the EnvironmentId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvironmentId

`func (o *WorkloadBindingRequest) SetEnvironmentId(v int64)`

SetEnvironmentId sets EnvironmentId field to given value.


### GetDeploymentId

`func (o *WorkloadBindingRequest) GetDeploymentId() int64`

GetDeploymentId returns the DeploymentId field if non-nil, zero value otherwise.

### GetDeploymentIdOk

`func (o *WorkloadBindingRequest) GetDeploymentIdOk() (*int64, bool)`

GetDeploymentIdOk returns a tuple with the DeploymentId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeploymentId

`func (o *WorkloadBindingRequest) SetDeploymentId(v int64)`

SetDeploymentId sets DeploymentId field to given value.


### GetDomains

`func (o *WorkloadBindingRequest) GetDomains() []PatchedWorkloadBindingRequestDomainsInner`

GetDomains returns the Domains field if non-nil, zero value otherwise.

### GetDomainsOk

`func (o *WorkloadBindingRequest) GetDomainsOk() (*[]PatchedWorkloadBindingRequestDomainsInner, bool)`

GetDomainsOk returns a tuple with the Domains field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomains

`func (o *WorkloadBindingRequest) SetDomains(v []PatchedWorkloadBindingRequestDomainsInner)`

SetDomains sets Domains field to given value.

### HasDomains

`func (o *WorkloadBindingRequest) HasDomains() bool`

HasDomains returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


