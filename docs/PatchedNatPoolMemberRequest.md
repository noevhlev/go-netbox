# PatchedNatPoolMemberRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**Pool** | Pointer to [**NatPoolAssignmentRequestPool**](NatPoolAssignmentRequestPool.md) |  | [optional] 
**Status** | Pointer to [**NatPoolMemberStatus**](NatPoolMemberStatus.md) |  | [optional] 
**Address** | Pointer to [**NullableDeviceWithConfigContextRequestPrimaryIp4**](DeviceWithConfigContextRequestPrimaryIp4.md) |  | [optional] 
**Prefix** | Pointer to [**NullableNatPoolMemberRequestPrefix**](NatPoolMemberRequestPrefix.md) |  | [optional] 
**AddressRange** | Pointer to [**NullableAddressRequestIpRange**](AddressRequestIpRange.md) |  | [optional] 
**SourcePorts** | Pointer to **[]int32** |  | [optional] 
**DestinationPorts** | Pointer to **[]int32** |  | [optional] 
**Tags** | Pointer to [**[]NestedTagRequest**](NestedTagRequest.md) |  | [optional] 
**CustomFields** | Pointer to **map[string]interface{}** |  | [optional] 

## Methods

### NewPatchedNatPoolMemberRequest

`func NewPatchedNatPoolMemberRequest() *PatchedNatPoolMemberRequest`

NewPatchedNatPoolMemberRequest instantiates a new PatchedNatPoolMemberRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPatchedNatPoolMemberRequestWithDefaults

`func NewPatchedNatPoolMemberRequestWithDefaults() *PatchedNatPoolMemberRequest`

NewPatchedNatPoolMemberRequestWithDefaults instantiates a new PatchedNatPoolMemberRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *PatchedNatPoolMemberRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PatchedNatPoolMemberRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PatchedNatPoolMemberRequest) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *PatchedNatPoolMemberRequest) HasName() bool`

HasName returns a boolean if a field has been set.

### GetDescription

`func (o *PatchedNatPoolMemberRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PatchedNatPoolMemberRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PatchedNatPoolMemberRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PatchedNatPoolMemberRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetPool

`func (o *PatchedNatPoolMemberRequest) GetPool() NatPoolAssignmentRequestPool`

GetPool returns the Pool field if non-nil, zero value otherwise.

### GetPoolOk

`func (o *PatchedNatPoolMemberRequest) GetPoolOk() (*NatPoolAssignmentRequestPool, bool)`

GetPoolOk returns a tuple with the Pool field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPool

`func (o *PatchedNatPoolMemberRequest) SetPool(v NatPoolAssignmentRequestPool)`

SetPool sets Pool field to given value.

### HasPool

`func (o *PatchedNatPoolMemberRequest) HasPool() bool`

HasPool returns a boolean if a field has been set.

### GetStatus

`func (o *PatchedNatPoolMemberRequest) GetStatus() NatPoolMemberStatus`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *PatchedNatPoolMemberRequest) GetStatusOk() (*NatPoolMemberStatus, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *PatchedNatPoolMemberRequest) SetStatus(v NatPoolMemberStatus)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *PatchedNatPoolMemberRequest) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetAddress

`func (o *PatchedNatPoolMemberRequest) GetAddress() DeviceWithConfigContextRequestPrimaryIp4`

GetAddress returns the Address field if non-nil, zero value otherwise.

### GetAddressOk

`func (o *PatchedNatPoolMemberRequest) GetAddressOk() (*DeviceWithConfigContextRequestPrimaryIp4, bool)`

GetAddressOk returns a tuple with the Address field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddress

`func (o *PatchedNatPoolMemberRequest) SetAddress(v DeviceWithConfigContextRequestPrimaryIp4)`

SetAddress sets Address field to given value.

### HasAddress

`func (o *PatchedNatPoolMemberRequest) HasAddress() bool`

HasAddress returns a boolean if a field has been set.

### SetAddressNil

`func (o *PatchedNatPoolMemberRequest) SetAddressNil(b bool)`

 SetAddressNil sets the value for Address to be an explicit nil

### UnsetAddress
`func (o *PatchedNatPoolMemberRequest) UnsetAddress()`

UnsetAddress ensures that no value is present for Address, not even an explicit nil
### GetPrefix

`func (o *PatchedNatPoolMemberRequest) GetPrefix() NatPoolMemberRequestPrefix`

GetPrefix returns the Prefix field if non-nil, zero value otherwise.

### GetPrefixOk

`func (o *PatchedNatPoolMemberRequest) GetPrefixOk() (*NatPoolMemberRequestPrefix, bool)`

GetPrefixOk returns a tuple with the Prefix field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrefix

`func (o *PatchedNatPoolMemberRequest) SetPrefix(v NatPoolMemberRequestPrefix)`

SetPrefix sets Prefix field to given value.

### HasPrefix

`func (o *PatchedNatPoolMemberRequest) HasPrefix() bool`

HasPrefix returns a boolean if a field has been set.

### SetPrefixNil

`func (o *PatchedNatPoolMemberRequest) SetPrefixNil(b bool)`

 SetPrefixNil sets the value for Prefix to be an explicit nil

### UnsetPrefix
`func (o *PatchedNatPoolMemberRequest) UnsetPrefix()`

UnsetPrefix ensures that no value is present for Prefix, not even an explicit nil
### GetAddressRange

`func (o *PatchedNatPoolMemberRequest) GetAddressRange() AddressRequestIpRange`

GetAddressRange returns the AddressRange field if non-nil, zero value otherwise.

### GetAddressRangeOk

`func (o *PatchedNatPoolMemberRequest) GetAddressRangeOk() (*AddressRequestIpRange, bool)`

GetAddressRangeOk returns a tuple with the AddressRange field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddressRange

`func (o *PatchedNatPoolMemberRequest) SetAddressRange(v AddressRequestIpRange)`

SetAddressRange sets AddressRange field to given value.

### HasAddressRange

`func (o *PatchedNatPoolMemberRequest) HasAddressRange() bool`

HasAddressRange returns a boolean if a field has been set.

### SetAddressRangeNil

`func (o *PatchedNatPoolMemberRequest) SetAddressRangeNil(b bool)`

 SetAddressRangeNil sets the value for AddressRange to be an explicit nil

### UnsetAddressRange
`func (o *PatchedNatPoolMemberRequest) UnsetAddressRange()`

UnsetAddressRange ensures that no value is present for AddressRange, not even an explicit nil
### GetSourcePorts

`func (o *PatchedNatPoolMemberRequest) GetSourcePorts() []int32`

GetSourcePorts returns the SourcePorts field if non-nil, zero value otherwise.

### GetSourcePortsOk

`func (o *PatchedNatPoolMemberRequest) GetSourcePortsOk() (*[]int32, bool)`

GetSourcePortsOk returns a tuple with the SourcePorts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourcePorts

`func (o *PatchedNatPoolMemberRequest) SetSourcePorts(v []int32)`

SetSourcePorts sets SourcePorts field to given value.

### HasSourcePorts

`func (o *PatchedNatPoolMemberRequest) HasSourcePorts() bool`

HasSourcePorts returns a boolean if a field has been set.

### SetSourcePortsNil

`func (o *PatchedNatPoolMemberRequest) SetSourcePortsNil(b bool)`

 SetSourcePortsNil sets the value for SourcePorts to be an explicit nil

### UnsetSourcePorts
`func (o *PatchedNatPoolMemberRequest) UnsetSourcePorts()`

UnsetSourcePorts ensures that no value is present for SourcePorts, not even an explicit nil
### GetDestinationPorts

`func (o *PatchedNatPoolMemberRequest) GetDestinationPorts() []int32`

GetDestinationPorts returns the DestinationPorts field if non-nil, zero value otherwise.

### GetDestinationPortsOk

`func (o *PatchedNatPoolMemberRequest) GetDestinationPortsOk() (*[]int32, bool)`

GetDestinationPortsOk returns a tuple with the DestinationPorts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationPorts

`func (o *PatchedNatPoolMemberRequest) SetDestinationPorts(v []int32)`

SetDestinationPorts sets DestinationPorts field to given value.

### HasDestinationPorts

`func (o *PatchedNatPoolMemberRequest) HasDestinationPorts() bool`

HasDestinationPorts returns a boolean if a field has been set.

### SetDestinationPortsNil

`func (o *PatchedNatPoolMemberRequest) SetDestinationPortsNil(b bool)`

 SetDestinationPortsNil sets the value for DestinationPorts to be an explicit nil

### UnsetDestinationPorts
`func (o *PatchedNatPoolMemberRequest) UnsetDestinationPorts()`

UnsetDestinationPorts ensures that no value is present for DestinationPorts, not even an explicit nil
### GetTags

`func (o *PatchedNatPoolMemberRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *PatchedNatPoolMemberRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *PatchedNatPoolMemberRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *PatchedNatPoolMemberRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *PatchedNatPoolMemberRequest) GetCustomFields() map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *PatchedNatPoolMemberRequest) GetCustomFieldsOk() (*map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *PatchedNatPoolMemberRequest) SetCustomFields(v map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *PatchedNatPoolMemberRequest) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


