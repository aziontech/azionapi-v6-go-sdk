# PublishVersionRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Minor** | Pointer to **int32** | Minor of the version. Without minor and patch, the next patch of the greatest number ever reserved or published. | [optional] 
**Patch** | Pointer to **int32** | Patch of the version. Sent with minor, or neither is. | [optional] 
**Changelog** | Pointer to **string** | What changed | [optional] 
**Tag** | Pointer to **string** | Tag to point at this version, when it is greater than the one the tag points at  * &#x60;latest&#x60; - latest | [optional] 
**Resources** | [**[]PublishVersionRequestResourcesInner**](PublishVersionRequestResourcesInner.md) | Resources the version points at, each once, at most 20 | 

## Methods

### NewPublishVersionRequest

`func NewPublishVersionRequest(resources []PublishVersionRequestResourcesInner, ) *PublishVersionRequest`

NewPublishVersionRequest instantiates a new PublishVersionRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPublishVersionRequestWithDefaults

`func NewPublishVersionRequestWithDefaults() *PublishVersionRequest`

NewPublishVersionRequestWithDefaults instantiates a new PublishVersionRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMinor

`func (o *PublishVersionRequest) GetMinor() int32`

GetMinor returns the Minor field if non-nil, zero value otherwise.

### GetMinorOk

`func (o *PublishVersionRequest) GetMinorOk() (*int32, bool)`

GetMinorOk returns a tuple with the Minor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinor

`func (o *PublishVersionRequest) SetMinor(v int32)`

SetMinor sets Minor field to given value.

### HasMinor

`func (o *PublishVersionRequest) HasMinor() bool`

HasMinor returns a boolean if a field has been set.

### GetPatch

`func (o *PublishVersionRequest) GetPatch() int32`

GetPatch returns the Patch field if non-nil, zero value otherwise.

### GetPatchOk

`func (o *PublishVersionRequest) GetPatchOk() (*int32, bool)`

GetPatchOk returns a tuple with the Patch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPatch

`func (o *PublishVersionRequest) SetPatch(v int32)`

SetPatch sets Patch field to given value.

### HasPatch

`func (o *PublishVersionRequest) HasPatch() bool`

HasPatch returns a boolean if a field has been set.

### GetChangelog

`func (o *PublishVersionRequest) GetChangelog() string`

GetChangelog returns the Changelog field if non-nil, zero value otherwise.

### GetChangelogOk

`func (o *PublishVersionRequest) GetChangelogOk() (*string, bool)`

GetChangelogOk returns a tuple with the Changelog field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChangelog

`func (o *PublishVersionRequest) SetChangelog(v string)`

SetChangelog sets Changelog field to given value.

### HasChangelog

`func (o *PublishVersionRequest) HasChangelog() bool`

HasChangelog returns a boolean if a field has been set.

### GetTag

`func (o *PublishVersionRequest) GetTag() string`

GetTag returns the Tag field if non-nil, zero value otherwise.

### GetTagOk

`func (o *PublishVersionRequest) GetTagOk() (*string, bool)`

GetTagOk returns a tuple with the Tag field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTag

`func (o *PublishVersionRequest) SetTag(v string)`

SetTag sets Tag field to given value.

### HasTag

`func (o *PublishVersionRequest) HasTag() bool`

HasTag returns a boolean if a field has been set.

### GetResources

`func (o *PublishVersionRequest) GetResources() []PublishVersionRequestResourcesInner`

GetResources returns the Resources field if non-nil, zero value otherwise.

### GetResourcesOk

`func (o *PublishVersionRequest) GetResourcesOk() (*[]PublishVersionRequestResourcesInner, bool)`

GetResourcesOk returns a tuple with the Resources field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResources

`func (o *PublishVersionRequest) SetResources(v []PublishVersionRequestResourcesInner)`

SetResources sets Resources field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


