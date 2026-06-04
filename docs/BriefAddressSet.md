# BriefAddressSet

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | [readonly] 
**Url** | **string** |  | [readonly] 
**Display** | **string** |  | [readonly] 
**Name** | **string** |  | 
**Identifier** | Pointer to **NullableString** |  | [optional] 
**Addresses** | Pointer to [**[]BriefAddress**](BriefAddress.md) |  | [optional] 
**AddressSets** | Pointer to [**[]BriefNestedAddressSet**](BriefNestedAddressSet.md) |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 

## Methods

### NewBriefAddressSet

`func NewBriefAddressSet(id int32, url string, display string, name string, ) *BriefAddressSet`

NewBriefAddressSet instantiates a new BriefAddressSet object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBriefAddressSetWithDefaults

`func NewBriefAddressSetWithDefaults() *BriefAddressSet`

NewBriefAddressSetWithDefaults instantiates a new BriefAddressSet object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *BriefAddressSet) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *BriefAddressSet) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *BriefAddressSet) SetId(v int32)`

SetId sets Id field to given value.


### GetUrl

`func (o *BriefAddressSet) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *BriefAddressSet) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *BriefAddressSet) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetDisplay

`func (o *BriefAddressSet) GetDisplay() string`

GetDisplay returns the Display field if non-nil, zero value otherwise.

### GetDisplayOk

`func (o *BriefAddressSet) GetDisplayOk() (*string, bool)`

GetDisplayOk returns a tuple with the Display field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplay

`func (o *BriefAddressSet) SetDisplay(v string)`

SetDisplay sets Display field to given value.


### GetName

`func (o *BriefAddressSet) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *BriefAddressSet) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *BriefAddressSet) SetName(v string)`

SetName sets Name field to given value.


### GetIdentifier

`func (o *BriefAddressSet) GetIdentifier() string`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *BriefAddressSet) GetIdentifierOk() (*string, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *BriefAddressSet) SetIdentifier(v string)`

SetIdentifier sets Identifier field to given value.

### HasIdentifier

`func (o *BriefAddressSet) HasIdentifier() bool`

HasIdentifier returns a boolean if a field has been set.

### SetIdentifierNil

`func (o *BriefAddressSet) SetIdentifierNil(b bool)`

 SetIdentifierNil sets the value for Identifier to be an explicit nil

### UnsetIdentifier
`func (o *BriefAddressSet) UnsetIdentifier()`

UnsetIdentifier ensures that no value is present for Identifier, not even an explicit nil
### GetAddresses

`func (o *BriefAddressSet) GetAddresses() []BriefAddress`

GetAddresses returns the Addresses field if non-nil, zero value otherwise.

### GetAddressesOk

`func (o *BriefAddressSet) GetAddressesOk() (*[]BriefAddress, bool)`

GetAddressesOk returns a tuple with the Addresses field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddresses

`func (o *BriefAddressSet) SetAddresses(v []BriefAddress)`

SetAddresses sets Addresses field to given value.

### HasAddresses

`func (o *BriefAddressSet) HasAddresses() bool`

HasAddresses returns a boolean if a field has been set.

### GetAddressSets

`func (o *BriefAddressSet) GetAddressSets() []BriefNestedAddressSet`

GetAddressSets returns the AddressSets field if non-nil, zero value otherwise.

### GetAddressSetsOk

`func (o *BriefAddressSet) GetAddressSetsOk() (*[]BriefNestedAddressSet, bool)`

GetAddressSetsOk returns a tuple with the AddressSets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddressSets

`func (o *BriefAddressSet) SetAddressSets(v []BriefNestedAddressSet)`

SetAddressSets sets AddressSets field to given value.

### HasAddressSets

`func (o *BriefAddressSet) HasAddressSets() bool`

HasAddressSets returns a boolean if a field has been set.

### GetDescription

`func (o *BriefAddressSet) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *BriefAddressSet) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *BriefAddressSet) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *BriefAddressSet) HasDescription() bool`

HasDescription returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


