# FirewallRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | Cannot contain &amp;, &lt;, &gt;, \&quot; or &#39;, nor the null character. Leading and trailing spaces are removed. Emoji and other characters above 3 bytes in UTF-8 are refused. | 
**Modules** | Pointer to [**FirewallModulesRequest**](FirewallModulesRequest.md) |  | [optional] 
**Debug** | Pointer to **bool** |  | [optional] 

## Methods

### NewFirewallRequest

`func NewFirewallRequest(name string, ) *FirewallRequest`

NewFirewallRequest instantiates a new FirewallRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFirewallRequestWithDefaults

`func NewFirewallRequestWithDefaults() *FirewallRequest`

NewFirewallRequestWithDefaults instantiates a new FirewallRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *FirewallRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *FirewallRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *FirewallRequest) SetName(v string)`

SetName sets Name field to given value.


### GetModules

`func (o *FirewallRequest) GetModules() FirewallModulesRequest`

GetModules returns the Modules field if non-nil, zero value otherwise.

### GetModulesOk

`func (o *FirewallRequest) GetModulesOk() (*FirewallModulesRequest, bool)`

GetModulesOk returns a tuple with the Modules field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModules

`func (o *FirewallRequest) SetModules(v FirewallModulesRequest)`

SetModules sets Modules field to given value.

### HasModules

`func (o *FirewallRequest) HasModules() bool`

HasModules returns a boolean if a field has been set.

### GetDebug

`func (o *FirewallRequest) GetDebug() bool`

GetDebug returns the Debug field if non-nil, zero value otherwise.

### GetDebugOk

`func (o *FirewallRequest) GetDebugOk() (*bool, bool)`

GetDebugOk returns a tuple with the Debug field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDebug

`func (o *FirewallRequest) SetDebug(v bool)`

SetDebug sets Debug field to given value.

### HasDebug

`func (o *FirewallRequest) HasDebug() bool`

HasDebug returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


