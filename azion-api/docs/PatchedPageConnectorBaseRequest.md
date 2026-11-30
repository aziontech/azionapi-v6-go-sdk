# PatchedPageConnectorBaseRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | Pointer to **string** | Cannot contain &amp;, &lt;, &gt;, \&quot; or &#39;, nor the null character. Leading and trailing spaces are removed. Emoji and other characters above 3 bytes in UTF-8 are refused. | [optional] 
**Attributes** | Pointer to [**PatchedPageConnectorAttributesRequest**](PatchedPageConnectorAttributesRequest.md) |  | [optional] 

## Methods

### NewPatchedPageConnectorBaseRequest

`func NewPatchedPageConnectorBaseRequest() *PatchedPageConnectorBaseRequest`

NewPatchedPageConnectorBaseRequest instantiates a new PatchedPageConnectorBaseRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPatchedPageConnectorBaseRequestWithDefaults

`func NewPatchedPageConnectorBaseRequestWithDefaults() *PatchedPageConnectorBaseRequest`

NewPatchedPageConnectorBaseRequestWithDefaults instantiates a new PatchedPageConnectorBaseRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *PatchedPageConnectorBaseRequest) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *PatchedPageConnectorBaseRequest) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *PatchedPageConnectorBaseRequest) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *PatchedPageConnectorBaseRequest) HasType() bool`

HasType returns a boolean if a field has been set.

### GetAttributes

`func (o *PatchedPageConnectorBaseRequest) GetAttributes() PatchedPageConnectorAttributesRequest`

GetAttributes returns the Attributes field if non-nil, zero value otherwise.

### GetAttributesOk

`func (o *PatchedPageConnectorBaseRequest) GetAttributesOk() (*PatchedPageConnectorAttributesRequest, bool)`

GetAttributesOk returns a tuple with the Attributes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttributes

`func (o *PatchedPageConnectorBaseRequest) SetAttributes(v PatchedPageConnectorAttributesRequest)`

SetAttributes sets Attributes field to given value.

### HasAttributes

`func (o *PatchedPageConnectorBaseRequest) HasAttributes() bool`

HasAttributes returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


