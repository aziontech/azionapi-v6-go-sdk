# PatchedCustomPageRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** | Cannot contain &amp;, &lt;, &gt;, \&quot; or &#39;, nor the null character. Leading and trailing spaces are removed. Emoji and other characters above 3 bytes in UTF-8 are refused. | [optional] 
**Pages** | Pointer to [**[]PatchedPageRequest**](PatchedPageRequest.md) |  | [optional] 

## Methods

### NewPatchedCustomPageRequest

`func NewPatchedCustomPageRequest() *PatchedCustomPageRequest`

NewPatchedCustomPageRequest instantiates a new PatchedCustomPageRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPatchedCustomPageRequestWithDefaults

`func NewPatchedCustomPageRequestWithDefaults() *PatchedCustomPageRequest`

NewPatchedCustomPageRequestWithDefaults instantiates a new PatchedCustomPageRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *PatchedCustomPageRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PatchedCustomPageRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PatchedCustomPageRequest) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *PatchedCustomPageRequest) HasName() bool`

HasName returns a boolean if a field has been set.

### GetPages

`func (o *PatchedCustomPageRequest) GetPages() []PatchedPageRequest`

GetPages returns the Pages field if non-nil, zero value otherwise.

### GetPagesOk

`func (o *PatchedCustomPageRequest) GetPagesOk() (*[]PatchedPageRequest, bool)`

GetPagesOk returns a tuple with the Pages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPages

`func (o *PatchedCustomPageRequest) SetPages(v []PatchedPageRequest)`

SetPages sets Pages field to given value.

### HasPages

`func (o *PatchedCustomPageRequest) HasPages() bool`

HasPages returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


