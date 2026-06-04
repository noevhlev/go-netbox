# AddressAssignmentRequestAddress

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**Identifier** | Pointer to **NullableString** |  | [optional] 
**Address** | Pointer to **NullableString** |  | [optional] 
**DnsName** | Pointer to **NullableString** |  | [optional] 
**IpRange** | Pointer to [**NullableAddressRequestIpRange**](AddressRequestIpRange.md) |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 

## Methods

### NewAddressAssignmentRequestAddress

`func NewAddressAssignmentRequestAddress(name string, ) *AddressAssignmentRequestAddress`

NewAddressAssignmentRequestAddress instantiates a new AddressAssignmentRequestAddress object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAddressAssignmentRequestAddressWithDefaults

`func NewAddressAssignmentRequestAddressWithDefaults() *AddressAssignmentRequestAddress`

NewAddressAssignmentRequestAddressWithDefaults instantiates a new AddressAssignmentRequestAddress object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *AddressAssignmentRequestAddress) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *AddressAssignmentRequestAddress) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *AddressAssignmentRequestAddress) SetName(v string)`

SetName sets Name field to given value.


### GetIdentifier

`func (o *AddressAssignmentRequestAddress) GetIdentifier() string`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *AddressAssignmentRequestAddress) GetIdentifierOk() (*string, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *AddressAssignmentRequestAddress) SetIdentifier(v string)`

SetIdentifier sets Identifier field to given value.

### HasIdentifier

`func (o *AddressAssignmentRequestAddress) HasIdentifier() bool`

HasIdentifier returns a boolean if a field has been set.

### SetIdentifierNil

`func (o *AddressAssignmentRequestAddress) SetIdentifierNil(b bool)`

 SetIdentifierNil sets the value for Identifier to be an explicit nil

### UnsetIdentifier
`func (o *AddressAssignmentRequestAddress) UnsetIdentifier()`

UnsetIdentifier ensures that no value is present for Identifier, not even an explicit nil
### GetAddress

`func (o *AddressAssignmentRequestAddress) GetAddress() string`

GetAddress returns the Address field if non-nil, zero value otherwise.

### GetAddressOk

`func (o *AddressAssignmentRequestAddress) GetAddressOk() (*string, bool)`

GetAddressOk returns a tuple with the Address field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddress

`func (o *AddressAssignmentRequestAddress) SetAddress(v string)`

SetAddress sets Address field to given value.

### HasAddress

`func (o *AddressAssignmentRequestAddress) HasAddress() bool`

HasAddress returns a boolean if a field has been set.

### SetAddressNil

`func (o *AddressAssignmentRequestAddress) SetAddressNil(b bool)`

 SetAddressNil sets the value for Address to be an explicit nil

### UnsetAddress
`func (o *AddressAssignmentRequestAddress) UnsetAddress()`

UnsetAddress ensures that no value is present for Address, not even an explicit nil
### GetDnsName

`func (o *AddressAssignmentRequestAddress) GetDnsName() string`

GetDnsName returns the DnsName field if non-nil, zero value otherwise.

### GetDnsNameOk

`func (o *AddressAssignmentRequestAddress) GetDnsNameOk() (*string, bool)`

GetDnsNameOk returns a tuple with the DnsName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDnsName

`func (o *AddressAssignmentRequestAddress) SetDnsName(v string)`

SetDnsName sets DnsName field to given value.

### HasDnsName

`func (o *AddressAssignmentRequestAddress) HasDnsName() bool`

HasDnsName returns a boolean if a field has been set.

### SetDnsNameNil

`func (o *AddressAssignmentRequestAddress) SetDnsNameNil(b bool)`

 SetDnsNameNil sets the value for DnsName to be an explicit nil

### UnsetDnsName
`func (o *AddressAssignmentRequestAddress) UnsetDnsName()`

UnsetDnsName ensures that no value is present for DnsName, not even an explicit nil
### GetIpRange

`func (o *AddressAssignmentRequestAddress) GetIpRange() AddressRequestIpRange`

GetIpRange returns the IpRange field if non-nil, zero value otherwise.

### GetIpRangeOk

`func (o *AddressAssignmentRequestAddress) GetIpRangeOk() (*AddressRequestIpRange, bool)`

GetIpRangeOk returns a tuple with the IpRange field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIpRange

`func (o *AddressAssignmentRequestAddress) SetIpRange(v AddressRequestIpRange)`

SetIpRange sets IpRange field to given value.

### HasIpRange

`func (o *AddressAssignmentRequestAddress) HasIpRange() bool`

HasIpRange returns a boolean if a field has been set.

### SetIpRangeNil

`func (o *AddressAssignmentRequestAddress) SetIpRangeNil(b bool)`

 SetIpRangeNil sets the value for IpRange to be an explicit nil

### UnsetIpRange
`func (o *AddressAssignmentRequestAddress) UnsetIpRange()`

UnsetIpRange ensures that no value is present for IpRange, not even an explicit nil
### GetDescription

`func (o *AddressAssignmentRequestAddress) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *AddressAssignmentRequestAddress) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *AddressAssignmentRequestAddress) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *AddressAssignmentRequestAddress) HasDescription() bool`

HasDescription returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


