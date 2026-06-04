# AddressSetAssignmentRequestAddressSet

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**Identifier** | Pointer to **NullableString** |  | [optional] 
**Addresses** | Pointer to [**[]BriefAddressRequest**](BriefAddressRequest.md) |  | [optional] 
**AddressSets** | Pointer to [**[]BriefNestedAddressSetRequest**](BriefNestedAddressSetRequest.md) |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 

## Methods

### NewAddressSetAssignmentRequestAddressSet

`func NewAddressSetAssignmentRequestAddressSet(name string, ) *AddressSetAssignmentRequestAddressSet`

NewAddressSetAssignmentRequestAddressSet instantiates a new AddressSetAssignmentRequestAddressSet object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAddressSetAssignmentRequestAddressSetWithDefaults

`func NewAddressSetAssignmentRequestAddressSetWithDefaults() *AddressSetAssignmentRequestAddressSet`

NewAddressSetAssignmentRequestAddressSetWithDefaults instantiates a new AddressSetAssignmentRequestAddressSet object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *AddressSetAssignmentRequestAddressSet) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *AddressSetAssignmentRequestAddressSet) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *AddressSetAssignmentRequestAddressSet) SetName(v string)`

SetName sets Name field to given value.


### GetIdentifier

`func (o *AddressSetAssignmentRequestAddressSet) GetIdentifier() string`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *AddressSetAssignmentRequestAddressSet) GetIdentifierOk() (*string, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *AddressSetAssignmentRequestAddressSet) SetIdentifier(v string)`

SetIdentifier sets Identifier field to given value.

### HasIdentifier

`func (o *AddressSetAssignmentRequestAddressSet) HasIdentifier() bool`

HasIdentifier returns a boolean if a field has been set.

### SetIdentifierNil

`func (o *AddressSetAssignmentRequestAddressSet) SetIdentifierNil(b bool)`

 SetIdentifierNil sets the value for Identifier to be an explicit nil

### UnsetIdentifier
`func (o *AddressSetAssignmentRequestAddressSet) UnsetIdentifier()`

UnsetIdentifier ensures that no value is present for Identifier, not even an explicit nil
### GetAddresses

`func (o *AddressSetAssignmentRequestAddressSet) GetAddresses() []BriefAddressRequest`

GetAddresses returns the Addresses field if non-nil, zero value otherwise.

### GetAddressesOk

`func (o *AddressSetAssignmentRequestAddressSet) GetAddressesOk() (*[]BriefAddressRequest, bool)`

GetAddressesOk returns a tuple with the Addresses field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddresses

`func (o *AddressSetAssignmentRequestAddressSet) SetAddresses(v []BriefAddressRequest)`

SetAddresses sets Addresses field to given value.

### HasAddresses

`func (o *AddressSetAssignmentRequestAddressSet) HasAddresses() bool`

HasAddresses returns a boolean if a field has been set.

### GetAddressSets

`func (o *AddressSetAssignmentRequestAddressSet) GetAddressSets() []BriefNestedAddressSetRequest`

GetAddressSets returns the AddressSets field if non-nil, zero value otherwise.

### GetAddressSetsOk

`func (o *AddressSetAssignmentRequestAddressSet) GetAddressSetsOk() (*[]BriefNestedAddressSetRequest, bool)`

GetAddressSetsOk returns a tuple with the AddressSets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddressSets

`func (o *AddressSetAssignmentRequestAddressSet) SetAddressSets(v []BriefNestedAddressSetRequest)`

SetAddressSets sets AddressSets field to given value.

### HasAddressSets

`func (o *AddressSetAssignmentRequestAddressSet) HasAddressSets() bool`

HasAddressSets returns a boolean if a field has been set.

### GetDescription

`func (o *AddressSetAssignmentRequestAddressSet) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *AddressSetAssignmentRequestAddressSet) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *AddressSetAssignmentRequestAddressSet) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *AddressSetAssignmentRequestAddressSet) HasDescription() bool`

HasDescription returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


