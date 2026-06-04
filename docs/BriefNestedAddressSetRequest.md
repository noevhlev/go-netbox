# BriefNestedAddressSetRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**Identifier** | Pointer to **NullableString** |  | [optional] 
**Addresses** | **[]int32** |  | 
**AddressSets** | **[]int32** |  | 
**Description** | Pointer to **string** |  | [optional] 

## Methods

### NewBriefNestedAddressSetRequest

`func NewBriefNestedAddressSetRequest(name string, addresses []int32, addressSets []int32, ) *BriefNestedAddressSetRequest`

NewBriefNestedAddressSetRequest instantiates a new BriefNestedAddressSetRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBriefNestedAddressSetRequestWithDefaults

`func NewBriefNestedAddressSetRequestWithDefaults() *BriefNestedAddressSetRequest`

NewBriefNestedAddressSetRequestWithDefaults instantiates a new BriefNestedAddressSetRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *BriefNestedAddressSetRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *BriefNestedAddressSetRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *BriefNestedAddressSetRequest) SetName(v string)`

SetName sets Name field to given value.


### GetIdentifier

`func (o *BriefNestedAddressSetRequest) GetIdentifier() string`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *BriefNestedAddressSetRequest) GetIdentifierOk() (*string, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *BriefNestedAddressSetRequest) SetIdentifier(v string)`

SetIdentifier sets Identifier field to given value.

### HasIdentifier

`func (o *BriefNestedAddressSetRequest) HasIdentifier() bool`

HasIdentifier returns a boolean if a field has been set.

### SetIdentifierNil

`func (o *BriefNestedAddressSetRequest) SetIdentifierNil(b bool)`

 SetIdentifierNil sets the value for Identifier to be an explicit nil

### UnsetIdentifier
`func (o *BriefNestedAddressSetRequest) UnsetIdentifier()`

UnsetIdentifier ensures that no value is present for Identifier, not even an explicit nil
### GetAddresses

`func (o *BriefNestedAddressSetRequest) GetAddresses() []int32`

GetAddresses returns the Addresses field if non-nil, zero value otherwise.

### GetAddressesOk

`func (o *BriefNestedAddressSetRequest) GetAddressesOk() (*[]int32, bool)`

GetAddressesOk returns a tuple with the Addresses field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddresses

`func (o *BriefNestedAddressSetRequest) SetAddresses(v []int32)`

SetAddresses sets Addresses field to given value.


### GetAddressSets

`func (o *BriefNestedAddressSetRequest) GetAddressSets() []int32`

GetAddressSets returns the AddressSets field if non-nil, zero value otherwise.

### GetAddressSetsOk

`func (o *BriefNestedAddressSetRequest) GetAddressSetsOk() (*[]int32, bool)`

GetAddressSetsOk returns a tuple with the AddressSets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddressSets

`func (o *BriefNestedAddressSetRequest) SetAddressSets(v []int32)`

SetAddressSets sets AddressSets field to given value.


### GetDescription

`func (o *BriefNestedAddressSetRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *BriefNestedAddressSetRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *BriefNestedAddressSetRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *BriefNestedAddressSetRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


