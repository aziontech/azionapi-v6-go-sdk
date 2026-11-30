# CustomPageRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | Cannot contain &amp;, &lt;, &gt;, \&quot; or &#39;, nor the null character. Leading and trailing spaces are removed. Emoji and other characters above 3 bytes in UTF-8 are refused. | 
**Pages** | [**[]PageRequest**](PageRequest.md) |  | 

## Methods

### NewCustomPageRequest

`func NewCustomPageRequest(name string, pages []PageRequest, ) *CustomPageRequest`

NewCustomPageRequest instantiates a new CustomPageRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCustomPageRequestWithDefaults

`func NewCustomPageRequestWithDefaults() *CustomPageRequest`

NewCustomPageRequestWithDefaults instantiates a new CustomPageRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *CustomPageRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *CustomPageRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *CustomPageRequest) SetName(v string)`

SetName sets Name field to given value.


### GetPages

`func (o *CustomPageRequest) GetPages() []PageRequest`

GetPages returns the Pages field if non-nil, zero value otherwise.

### GetPagesOk

`func (o *CustomPageRequest) GetPagesOk() (*[]PageRequest, bool)`

GetPagesOk returns a tuple with the Pages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPages

`func (o *CustomPageRequest) SetPages(v []PageRequest)`

SetPages sets Pages field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


