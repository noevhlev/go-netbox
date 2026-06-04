# BriefApplicationSet

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | [readonly] 
**Url** | **string** |  | [readonly] 
**Display** | **string** |  | [readonly] 
**Name** | **string** |  | 
**Identifier** | Pointer to **NullableString** |  | [optional] 
**Applications** | Pointer to [**[]BriefApplication**](BriefApplication.md) |  | [optional] 
**ApplicationSets** | Pointer to [**[]BriefNestedApplicationSet**](BriefNestedApplicationSet.md) |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 

## Methods

### NewBriefApplicationSet

`func NewBriefApplicationSet(id int32, url string, display string, name string, ) *BriefApplicationSet`

NewBriefApplicationSet instantiates a new BriefApplicationSet object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBriefApplicationSetWithDefaults

`func NewBriefApplicationSetWithDefaults() *BriefApplicationSet`

NewBriefApplicationSetWithDefaults instantiates a new BriefApplicationSet object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *BriefApplicationSet) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *BriefApplicationSet) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *BriefApplicationSet) SetId(v int32)`

SetId sets Id field to given value.


### GetUrl

`func (o *BriefApplicationSet) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *BriefApplicationSet) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *BriefApplicationSet) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetDisplay

`func (o *BriefApplicationSet) GetDisplay() string`

GetDisplay returns the Display field if non-nil, zero value otherwise.

### GetDisplayOk

`func (o *BriefApplicationSet) GetDisplayOk() (*string, bool)`

GetDisplayOk returns a tuple with the Display field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplay

`func (o *BriefApplicationSet) SetDisplay(v string)`

SetDisplay sets Display field to given value.


### GetName

`func (o *BriefApplicationSet) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *BriefApplicationSet) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *BriefApplicationSet) SetName(v string)`

SetName sets Name field to given value.


### GetIdentifier

`func (o *BriefApplicationSet) GetIdentifier() string`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *BriefApplicationSet) GetIdentifierOk() (*string, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *BriefApplicationSet) SetIdentifier(v string)`

SetIdentifier sets Identifier field to given value.

### HasIdentifier

`func (o *BriefApplicationSet) HasIdentifier() bool`

HasIdentifier returns a boolean if a field has been set.

### SetIdentifierNil

`func (o *BriefApplicationSet) SetIdentifierNil(b bool)`

 SetIdentifierNil sets the value for Identifier to be an explicit nil

### UnsetIdentifier
`func (o *BriefApplicationSet) UnsetIdentifier()`

UnsetIdentifier ensures that no value is present for Identifier, not even an explicit nil
### GetApplications

`func (o *BriefApplicationSet) GetApplications() []BriefApplication`

GetApplications returns the Applications field if non-nil, zero value otherwise.

### GetApplicationsOk

`func (o *BriefApplicationSet) GetApplicationsOk() (*[]BriefApplication, bool)`

GetApplicationsOk returns a tuple with the Applications field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplications

`func (o *BriefApplicationSet) SetApplications(v []BriefApplication)`

SetApplications sets Applications field to given value.

### HasApplications

`func (o *BriefApplicationSet) HasApplications() bool`

HasApplications returns a boolean if a field has been set.

### SetApplicationsNil

`func (o *BriefApplicationSet) SetApplicationsNil(b bool)`

 SetApplicationsNil sets the value for Applications to be an explicit nil

### UnsetApplications
`func (o *BriefApplicationSet) UnsetApplications()`

UnsetApplications ensures that no value is present for Applications, not even an explicit nil
### GetApplicationSets

`func (o *BriefApplicationSet) GetApplicationSets() []BriefNestedApplicationSet`

GetApplicationSets returns the ApplicationSets field if non-nil, zero value otherwise.

### GetApplicationSetsOk

`func (o *BriefApplicationSet) GetApplicationSetsOk() (*[]BriefNestedApplicationSet, bool)`

GetApplicationSetsOk returns a tuple with the ApplicationSets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplicationSets

`func (o *BriefApplicationSet) SetApplicationSets(v []BriefNestedApplicationSet)`

SetApplicationSets sets ApplicationSets field to given value.

### HasApplicationSets

`func (o *BriefApplicationSet) HasApplicationSets() bool`

HasApplicationSets returns a boolean if a field has been set.

### SetApplicationSetsNil

`func (o *BriefApplicationSet) SetApplicationSetsNil(b bool)`

 SetApplicationSetsNil sets the value for ApplicationSets to be an explicit nil

### UnsetApplicationSets
`func (o *BriefApplicationSet) UnsetApplicationSets()`

UnsetApplicationSets ensures that no value is present for ApplicationSets, not even an explicit nil
### GetDescription

`func (o *BriefApplicationSet) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *BriefApplicationSet) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *BriefApplicationSet) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *BriefApplicationSet) HasDescription() bool`

HasDescription returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


