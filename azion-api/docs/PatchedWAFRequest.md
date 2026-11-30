# PatchedWAFRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** | Cannot contain &amp;, &lt;, &gt;, \&quot; or &#39;, nor the null character. Leading and trailing spaces are removed. Emoji and other characters above 3 bytes in UTF-8 are refused. | [optional] 
**EngineSettings** | Pointer to [**PatchedWAFEngineSettingsFieldRequest**](PatchedWAFEngineSettingsFieldRequest.md) |  | [optional] 

## Methods

### NewPatchedWAFRequest

`func NewPatchedWAFRequest() *PatchedWAFRequest`

NewPatchedWAFRequest instantiates a new PatchedWAFRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPatchedWAFRequestWithDefaults

`func NewPatchedWAFRequestWithDefaults() *PatchedWAFRequest`

NewPatchedWAFRequestWithDefaults instantiates a new PatchedWAFRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *PatchedWAFRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PatchedWAFRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PatchedWAFRequest) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *PatchedWAFRequest) HasName() bool`

HasName returns a boolean if a field has been set.

### GetEngineSettings

`func (o *PatchedWAFRequest) GetEngineSettings() PatchedWAFEngineSettingsFieldRequest`

GetEngineSettings returns the EngineSettings field if non-nil, zero value otherwise.

### GetEngineSettingsOk

`func (o *PatchedWAFRequest) GetEngineSettingsOk() (*PatchedWAFEngineSettingsFieldRequest, bool)`

GetEngineSettingsOk returns a tuple with the EngineSettings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEngineSettings

`func (o *PatchedWAFRequest) SetEngineSettings(v PatchedWAFEngineSettingsFieldRequest)`

SetEngineSettings sets EngineSettings field to given value.

### HasEngineSettings

`func (o *PatchedWAFRequest) HasEngineSettings() bool`

HasEngineSettings returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


