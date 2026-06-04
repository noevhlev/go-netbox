# BriefNestedAddressSet

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | [readonly] 
**Url** | **string** |  | [readonly] 
**Display** | **string** |  | [readonly] 
**Name** | **string** |  | 
**Identifier** | Pointer to **NullableString** |  | [optional] 
**Addresses** | **[]int32** |  | 
**AddressSets** | **[]int32** |  | 
**Description** | Pointer to **string** |  | [optional] 

## Methods

### NewBriefNestedAddressSet

`func NewBriefNestedAddressSet(id int32, url string, display string, name string, addresses []int32, addressSets []int32, ) *BriefNestedAddressSet`

NewBriefNestedAddressSet instantiates a new BriefNestedAddressSet object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBriefNestedAddressSetWithDefaults

`func NewBriefNestedAddressSetWithDefaults() *BriefNestedAddressSet`

NewBriefNestedAddressSetWithDefaults instantiates a new BriefNestedAddressSet object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *BriefNestedAddressSet) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *BriefNestedAddressSet) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *BriefNestedAddressSet) SetId(v int32)`

SetId sets Id field to given value.


### GetUrl

`func (o *BriefNestedAddressSet) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *BriefNestedAddressSet) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *BriefNestedAddressSet) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetDisplay

`func (o *BriefNestedAddressSet) GetDisplay() string`

GetDisplay returns the Display field if non-nil, zero value otherwise.

### GetDisplayOk

`func (o *BriefNestedAddressSet) GetDisplayOk() (*string, bool)`

GetDisplayOk returns a tuple with the Display field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplay

`func (o *BriefNestedAddressSet) SetDisplay(v string)`

SetDisplay sets Display field to given value.


### GetName

`func (o *BriefNestedAddressSet) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *BriefNestedAddressSet) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *BriefNestedAddressSet) SetName(v string)`

SetName sets Name field to given value.


### GetIdentifier

`func (o *BriefNestedAddressSet) GetIdentifier() string`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *BriefNestedAddressSet) GetIdentifierOk() (*string, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *BriefNestedAddressSet) SetIdentifier(v string)`

SetIdentifier sets Identifier field to given value.

### HasIdentifier

`func (o *BriefNestedAddressSet) HasIdentifier() bool`

HasIdentifier returns a boolean if a field has been set.

### SetIdentifierNil

`func (o *BriefNestedAddressSet) SetIdentifierNil(b bool)`

 SetIdentifierNil sets the value for Identifier to be an explicit nil

### UnsetIdentifier
`func (o *BriefNestedAddressSet) UnsetIdentifier()`

UnsetIdentifier ensures that no value is present for Identifier, not even an explicit nil
### GetAddresses

`func (o *BriefNestedAddressSet) GetAddresses() []int32`

GetAddresses returns the Addresses field if non-nil, zero value otherwise.

### GetAddressesOk

`func (o *BriefNestedAddressSet) GetAddressesOk() (*[]int32, bool)`

GetAddressesOk returns a tuple with the Addresses field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddresses

`func (o *BriefNestedAddressSet) SetAddresses(v []int32)`

SetAddresses sets Addresses field to given value.


### GetAddressSets

`func (o *BriefNestedAddressSet) GetAddressSets() []int32`

GetAddressSets returns the AddressSets field if non-nil, zero value otherwise.

### GetAddressSetsOk

`func (o *BriefNestedAddressSet) GetAddressSetsOk() (*[]int32, bool)`

GetAddressSetsOk returns a tuple with the AddressSets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddressSets

`func (o *BriefNestedAddressSet) SetAddressSets(v []int32)`

SetAddressSets sets AddressSets field to given value.


### GetDescription

`func (o *BriefNestedAddressSet) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *BriefNestedAddressSet) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *BriefNestedAddressSet) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *BriefNestedAddressSet) HasDescription() bool`

HasDescription returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


