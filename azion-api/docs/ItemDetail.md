# ItemDetail

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** | Item id | [optional] 
**Slug** | Pointer to **string** | Item slug | [optional] 
**Name** | Pointer to **string** | Item name | [optional] 
**Major** | Pointer to **int32** | Major of the item. A new major is a new item. | [optional] 
**Headline** | Pointer to **string** | One-line description | [optional] 
**ItemType** | Pointer to **string** | What the item is | [optional] 
**Pricing** | Pointer to **string** | Pricing model of the item  * &#x60;free&#x60; - free * &#x60;byol&#x60; - byol * &#x60;pay_as_you_go&#x60; - pay_as_you_go * &#x60;request_private_offer&#x60; - request_private_offer | [optional] 
**Dependencies** | Pointer to **[]string** | Products the item requires | [optional] 
**Featured** | Pointer to **bool** | Shown as featured | [optional] 
**NewRelease** | Pointer to **bool** | Shown as a new release | [optional] 
**DemoUrl** | Pointer to **NullableString** | Demo address | [optional] 
**Publisher** | Pointer to [**ItemPublisher**](ItemPublisher.md) |  | [optional] 
**Categories** | Pointer to [**[]ItemCategoriesInner**](ItemCategoriesInner.md) |  | [optional] 
**LatestVersion** | Pointer to **string** | Version shown for the item | [optional] 
**LatestVersionChangelog** | Pointer to **string** | Changelog of that version | [optional] 
**IsGlobal** | Pointer to **bool** | Every account has the item, following latest, without acquiring it | [optional] 
**IsAcquired** | Pointer to **bool** | Whether the account has the item: acquired, or global | [optional] 
**AcquiredTags** | Pointer to **[]string** | Tags the account reaches: latest and every named tag, when it follows the whole item | [optional] 
**AcquiredVersions** | Pointer to **[]string** | Single versions the account acquired | [optional] 
**CreatedAt** | Pointer to **string** | Creation date (ISO-8601) | [optional] 
**LastModified** | Pointer to **string** | Last modification (ISO-8601) | [optional] 
**Overview** | Pointer to **string** | Long description, as HTML | [optional] 
**Usage** | Pointer to **string** | Usage instructions, as HTML | [optional] 
**Support** | Pointer to **string** | Support information, as HTML | [optional] 

## Methods

### NewItemDetail

`func NewItemDetail() *ItemDetail`

NewItemDetail instantiates a new ItemDetail object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewItemDetailWithDefaults

`func NewItemDetailWithDefaults() *ItemDetail`

NewItemDetailWithDefaults instantiates a new ItemDetail object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ItemDetail) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ItemDetail) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ItemDetail) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *ItemDetail) HasId() bool`

HasId returns a boolean if a field has been set.

### GetSlug

`func (o *ItemDetail) GetSlug() string`

GetSlug returns the Slug field if non-nil, zero value otherwise.

### GetSlugOk

`func (o *ItemDetail) GetSlugOk() (*string, bool)`

GetSlugOk returns a tuple with the Slug field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSlug

`func (o *ItemDetail) SetSlug(v string)`

SetSlug sets Slug field to given value.

### HasSlug

`func (o *ItemDetail) HasSlug() bool`

HasSlug returns a boolean if a field has been set.

### GetName

`func (o *ItemDetail) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ItemDetail) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ItemDetail) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *ItemDetail) HasName() bool`

HasName returns a boolean if a field has been set.

### GetMajor

`func (o *ItemDetail) GetMajor() int32`

GetMajor returns the Major field if non-nil, zero value otherwise.

### GetMajorOk

`func (o *ItemDetail) GetMajorOk() (*int32, bool)`

GetMajorOk returns a tuple with the Major field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMajor

`func (o *ItemDetail) SetMajor(v int32)`

SetMajor sets Major field to given value.

### HasMajor

`func (o *ItemDetail) HasMajor() bool`

HasMajor returns a boolean if a field has been set.

### GetHeadline

`func (o *ItemDetail) GetHeadline() string`

GetHeadline returns the Headline field if non-nil, zero value otherwise.

### GetHeadlineOk

`func (o *ItemDetail) GetHeadlineOk() (*string, bool)`

GetHeadlineOk returns a tuple with the Headline field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeadline

`func (o *ItemDetail) SetHeadline(v string)`

SetHeadline sets Headline field to given value.

### HasHeadline

`func (o *ItemDetail) HasHeadline() bool`

HasHeadline returns a boolean if a field has been set.

### GetItemType

`func (o *ItemDetail) GetItemType() string`

GetItemType returns the ItemType field if non-nil, zero value otherwise.

### GetItemTypeOk

`func (o *ItemDetail) GetItemTypeOk() (*string, bool)`

GetItemTypeOk returns a tuple with the ItemType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItemType

`func (o *ItemDetail) SetItemType(v string)`

SetItemType sets ItemType field to given value.

### HasItemType

`func (o *ItemDetail) HasItemType() bool`

HasItemType returns a boolean if a field has been set.

### GetPricing

`func (o *ItemDetail) GetPricing() string`

GetPricing returns the Pricing field if non-nil, zero value otherwise.

### GetPricingOk

`func (o *ItemDetail) GetPricingOk() (*string, bool)`

GetPricingOk returns a tuple with the Pricing field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPricing

`func (o *ItemDetail) SetPricing(v string)`

SetPricing sets Pricing field to given value.

### HasPricing

`func (o *ItemDetail) HasPricing() bool`

HasPricing returns a boolean if a field has been set.

### GetDependencies

`func (o *ItemDetail) GetDependencies() []string`

GetDependencies returns the Dependencies field if non-nil, zero value otherwise.

### GetDependenciesOk

`func (o *ItemDetail) GetDependenciesOk() (*[]string, bool)`

GetDependenciesOk returns a tuple with the Dependencies field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDependencies

`func (o *ItemDetail) SetDependencies(v []string)`

SetDependencies sets Dependencies field to given value.

### HasDependencies

`func (o *ItemDetail) HasDependencies() bool`

HasDependencies returns a boolean if a field has been set.

### GetFeatured

`func (o *ItemDetail) GetFeatured() bool`

GetFeatured returns the Featured field if non-nil, zero value otherwise.

### GetFeaturedOk

`func (o *ItemDetail) GetFeaturedOk() (*bool, bool)`

GetFeaturedOk returns a tuple with the Featured field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFeatured

`func (o *ItemDetail) SetFeatured(v bool)`

SetFeatured sets Featured field to given value.

### HasFeatured

`func (o *ItemDetail) HasFeatured() bool`

HasFeatured returns a boolean if a field has been set.

### GetNewRelease

`func (o *ItemDetail) GetNewRelease() bool`

GetNewRelease returns the NewRelease field if non-nil, zero value otherwise.

### GetNewReleaseOk

`func (o *ItemDetail) GetNewReleaseOk() (*bool, bool)`

GetNewReleaseOk returns a tuple with the NewRelease field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNewRelease

`func (o *ItemDetail) SetNewRelease(v bool)`

SetNewRelease sets NewRelease field to given value.

### HasNewRelease

`func (o *ItemDetail) HasNewRelease() bool`

HasNewRelease returns a boolean if a field has been set.

### GetDemoUrl

`func (o *ItemDetail) GetDemoUrl() string`

GetDemoUrl returns the DemoUrl field if non-nil, zero value otherwise.

### GetDemoUrlOk

`func (o *ItemDetail) GetDemoUrlOk() (*string, bool)`

GetDemoUrlOk returns a tuple with the DemoUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDemoUrl

`func (o *ItemDetail) SetDemoUrl(v string)`

SetDemoUrl sets DemoUrl field to given value.

### HasDemoUrl

`func (o *ItemDetail) HasDemoUrl() bool`

HasDemoUrl returns a boolean if a field has been set.

### SetDemoUrlNil

`func (o *ItemDetail) SetDemoUrlNil(b bool)`

 SetDemoUrlNil sets the value for DemoUrl to be an explicit nil

### UnsetDemoUrl
`func (o *ItemDetail) UnsetDemoUrl()`

UnsetDemoUrl ensures that no value is present for DemoUrl, not even an explicit nil
### GetPublisher

`func (o *ItemDetail) GetPublisher() ItemPublisher`

GetPublisher returns the Publisher field if non-nil, zero value otherwise.

### GetPublisherOk

`func (o *ItemDetail) GetPublisherOk() (*ItemPublisher, bool)`

GetPublisherOk returns a tuple with the Publisher field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPublisher

`func (o *ItemDetail) SetPublisher(v ItemPublisher)`

SetPublisher sets Publisher field to given value.

### HasPublisher

`func (o *ItemDetail) HasPublisher() bool`

HasPublisher returns a boolean if a field has been set.

### GetCategories

`func (o *ItemDetail) GetCategories() []ItemCategoriesInner`

GetCategories returns the Categories field if non-nil, zero value otherwise.

### GetCategoriesOk

`func (o *ItemDetail) GetCategoriesOk() (*[]ItemCategoriesInner, bool)`

GetCategoriesOk returns a tuple with the Categories field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCategories

`func (o *ItemDetail) SetCategories(v []ItemCategoriesInner)`

SetCategories sets Categories field to given value.

### HasCategories

`func (o *ItemDetail) HasCategories() bool`

HasCategories returns a boolean if a field has been set.

### GetLatestVersion

`func (o *ItemDetail) GetLatestVersion() string`

GetLatestVersion returns the LatestVersion field if non-nil, zero value otherwise.

### GetLatestVersionOk

`func (o *ItemDetail) GetLatestVersionOk() (*string, bool)`

GetLatestVersionOk returns a tuple with the LatestVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLatestVersion

`func (o *ItemDetail) SetLatestVersion(v string)`

SetLatestVersion sets LatestVersion field to given value.

### HasLatestVersion

`func (o *ItemDetail) HasLatestVersion() bool`

HasLatestVersion returns a boolean if a field has been set.

### GetLatestVersionChangelog

`func (o *ItemDetail) GetLatestVersionChangelog() string`

GetLatestVersionChangelog returns the LatestVersionChangelog field if non-nil, zero value otherwise.

### GetLatestVersionChangelogOk

`func (o *ItemDetail) GetLatestVersionChangelogOk() (*string, bool)`

GetLatestVersionChangelogOk returns a tuple with the LatestVersionChangelog field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLatestVersionChangelog

`func (o *ItemDetail) SetLatestVersionChangelog(v string)`

SetLatestVersionChangelog sets LatestVersionChangelog field to given value.

### HasLatestVersionChangelog

`func (o *ItemDetail) HasLatestVersionChangelog() bool`

HasLatestVersionChangelog returns a boolean if a field has been set.

### GetIsGlobal

`func (o *ItemDetail) GetIsGlobal() bool`

GetIsGlobal returns the IsGlobal field if non-nil, zero value otherwise.

### GetIsGlobalOk

`func (o *ItemDetail) GetIsGlobalOk() (*bool, bool)`

GetIsGlobalOk returns a tuple with the IsGlobal field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsGlobal

`func (o *ItemDetail) SetIsGlobal(v bool)`

SetIsGlobal sets IsGlobal field to given value.

### HasIsGlobal

`func (o *ItemDetail) HasIsGlobal() bool`

HasIsGlobal returns a boolean if a field has been set.

### GetIsAcquired

`func (o *ItemDetail) GetIsAcquired() bool`

GetIsAcquired returns the IsAcquired field if non-nil, zero value otherwise.

### GetIsAcquiredOk

`func (o *ItemDetail) GetIsAcquiredOk() (*bool, bool)`

GetIsAcquiredOk returns a tuple with the IsAcquired field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsAcquired

`func (o *ItemDetail) SetIsAcquired(v bool)`

SetIsAcquired sets IsAcquired field to given value.

### HasIsAcquired

`func (o *ItemDetail) HasIsAcquired() bool`

HasIsAcquired returns a boolean if a field has been set.

### GetAcquiredTags

`func (o *ItemDetail) GetAcquiredTags() []string`

GetAcquiredTags returns the AcquiredTags field if non-nil, zero value otherwise.

### GetAcquiredTagsOk

`func (o *ItemDetail) GetAcquiredTagsOk() (*[]string, bool)`

GetAcquiredTagsOk returns a tuple with the AcquiredTags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcquiredTags

`func (o *ItemDetail) SetAcquiredTags(v []string)`

SetAcquiredTags sets AcquiredTags field to given value.

### HasAcquiredTags

`func (o *ItemDetail) HasAcquiredTags() bool`

HasAcquiredTags returns a boolean if a field has been set.

### GetAcquiredVersions

`func (o *ItemDetail) GetAcquiredVersions() []string`

GetAcquiredVersions returns the AcquiredVersions field if non-nil, zero value otherwise.

### GetAcquiredVersionsOk

`func (o *ItemDetail) GetAcquiredVersionsOk() (*[]string, bool)`

GetAcquiredVersionsOk returns a tuple with the AcquiredVersions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcquiredVersions

`func (o *ItemDetail) SetAcquiredVersions(v []string)`

SetAcquiredVersions sets AcquiredVersions field to given value.

### HasAcquiredVersions

`func (o *ItemDetail) HasAcquiredVersions() bool`

HasAcquiredVersions returns a boolean if a field has been set.

### GetCreatedAt

`func (o *ItemDetail) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ItemDetail) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ItemDetail) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *ItemDetail) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetLastModified

`func (o *ItemDetail) GetLastModified() string`

GetLastModified returns the LastModified field if non-nil, zero value otherwise.

### GetLastModifiedOk

`func (o *ItemDetail) GetLastModifiedOk() (*string, bool)`

GetLastModifiedOk returns a tuple with the LastModified field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastModified

`func (o *ItemDetail) SetLastModified(v string)`

SetLastModified sets LastModified field to given value.

### HasLastModified

`func (o *ItemDetail) HasLastModified() bool`

HasLastModified returns a boolean if a field has been set.

### GetOverview

`func (o *ItemDetail) GetOverview() string`

GetOverview returns the Overview field if non-nil, zero value otherwise.

### GetOverviewOk

`func (o *ItemDetail) GetOverviewOk() (*string, bool)`

GetOverviewOk returns a tuple with the Overview field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOverview

`func (o *ItemDetail) SetOverview(v string)`

SetOverview sets Overview field to given value.

### HasOverview

`func (o *ItemDetail) HasOverview() bool`

HasOverview returns a boolean if a field has been set.

### GetUsage

`func (o *ItemDetail) GetUsage() string`

GetUsage returns the Usage field if non-nil, zero value otherwise.

### GetUsageOk

`func (o *ItemDetail) GetUsageOk() (*string, bool)`

GetUsageOk returns a tuple with the Usage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsage

`func (o *ItemDetail) SetUsage(v string)`

SetUsage sets Usage field to given value.

### HasUsage

`func (o *ItemDetail) HasUsage() bool`

HasUsage returns a boolean if a field has been set.

### GetSupport

`func (o *ItemDetail) GetSupport() string`

GetSupport returns the Support field if non-nil, zero value otherwise.

### GetSupportOk

`func (o *ItemDetail) GetSupportOk() (*string, bool)`

GetSupportOk returns a tuple with the Support field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSupport

`func (o *ItemDetail) SetSupport(v string)`

SetSupport sets Support field to given value.

### HasSupport

`func (o *ItemDetail) HasSupport() bool`

HasSupport returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


