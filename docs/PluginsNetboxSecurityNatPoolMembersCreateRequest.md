# PluginsNetboxSecurityNatPoolMembersCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**Description** | Pointer to **string** |  | [optional] 
**Pool** | [**NatPoolAssignmentRequestPool**](NatPoolAssignmentRequestPool.md) |  | 
**Status** | Pointer to [**NatPoolMemberStatus**](NatPoolMemberStatus.md) |  | [optional] 
**Address** | Pointer to [**NullableDeviceWithConfigContextRequestPrimaryIp4**](DeviceWithConfigContextRequestPrimaryIp4.md) |  | [optional] 
**Prefix** | Pointer to [**NullableNatPoolMemberRequestPrefix**](NatPoolMemberRequestPrefix.md) |  | [optional] 
**AddressRange** | Pointer to [**NullableAddressRequestIpRange**](AddressRequestIpRange.md) |  | [optional] 
**SourcePorts** | Pointer to **[]int32** |  | [optional] 
**DestinationPorts** | Pointer to **[]int32** |  | [optional] 
**Tags** | Pointer to [**[]NestedTagRequest**](NestedTagRequest.md) |  | [optional] 
**CustomFields** | Pointer to **map[string]map[string]interface{}** |  | [optional] 

## Methods

### NewPluginsNetboxSecurityNatPoolMembersCreateRequest

`func NewPluginsNetboxSecurityNatPoolMembersCreateRequest(name string, pool NatPoolAssignmentRequestPool, ) *PluginsNetboxSecurityNatPoolMembersCreateRequest`

NewPluginsNetboxSecurityNatPoolMembersCreateRequest instantiates a new PluginsNetboxSecurityNatPoolMembersCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPluginsNetboxSecurityNatPoolMembersCreateRequestWithDefaults

`func NewPluginsNetboxSecurityNatPoolMembersCreateRequestWithDefaults() *PluginsNetboxSecurityNatPoolMembersCreateRequest`

NewPluginsNetboxSecurityNatPoolMembersCreateRequestWithDefaults instantiates a new PluginsNetboxSecurityNatPoolMembersCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetPool

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) GetPool() NatPoolAssignmentRequestPool`

GetPool returns the Pool field if non-nil, zero value otherwise.

### GetPoolOk

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) GetPoolOk() (*NatPoolAssignmentRequestPool, bool)`

GetPoolOk returns a tuple with the Pool field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPool

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) SetPool(v NatPoolAssignmentRequestPool)`

SetPool sets Pool field to given value.


### GetStatus

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) GetStatus() NatPoolMemberStatus`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) GetStatusOk() (*NatPoolMemberStatus, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) SetStatus(v NatPoolMemberStatus)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetAddress

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) GetAddress() DeviceWithConfigContextRequestPrimaryIp4`

GetAddress returns the Address field if non-nil, zero value otherwise.

### GetAddressOk

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) GetAddressOk() (*DeviceWithConfigContextRequestPrimaryIp4, bool)`

GetAddressOk returns a tuple with the Address field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddress

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) SetAddress(v DeviceWithConfigContextRequestPrimaryIp4)`

SetAddress sets Address field to given value.

### HasAddress

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) HasAddress() bool`

HasAddress returns a boolean if a field has been set.

### SetAddressNil

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) SetAddressNil(b bool)`

 SetAddressNil sets the value for Address to be an explicit nil

### UnsetAddress
`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) UnsetAddress()`

UnsetAddress ensures that no value is present for Address, not even an explicit nil
### GetPrefix

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) GetPrefix() NatPoolMemberRequestPrefix`

GetPrefix returns the Prefix field if non-nil, zero value otherwise.

### GetPrefixOk

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) GetPrefixOk() (*NatPoolMemberRequestPrefix, bool)`

GetPrefixOk returns a tuple with the Prefix field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrefix

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) SetPrefix(v NatPoolMemberRequestPrefix)`

SetPrefix sets Prefix field to given value.

### HasPrefix

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) HasPrefix() bool`

HasPrefix returns a boolean if a field has been set.

### SetPrefixNil

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) SetPrefixNil(b bool)`

 SetPrefixNil sets the value for Prefix to be an explicit nil

### UnsetPrefix
`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) UnsetPrefix()`

UnsetPrefix ensures that no value is present for Prefix, not even an explicit nil
### GetAddressRange

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) GetAddressRange() AddressRequestIpRange`

GetAddressRange returns the AddressRange field if non-nil, zero value otherwise.

### GetAddressRangeOk

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) GetAddressRangeOk() (*AddressRequestIpRange, bool)`

GetAddressRangeOk returns a tuple with the AddressRange field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddressRange

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) SetAddressRange(v AddressRequestIpRange)`

SetAddressRange sets AddressRange field to given value.

### HasAddressRange

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) HasAddressRange() bool`

HasAddressRange returns a boolean if a field has been set.

### SetAddressRangeNil

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) SetAddressRangeNil(b bool)`

 SetAddressRangeNil sets the value for AddressRange to be an explicit nil

### UnsetAddressRange
`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) UnsetAddressRange()`

UnsetAddressRange ensures that no value is present for AddressRange, not even an explicit nil
### GetSourcePorts

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) GetSourcePorts() []int32`

GetSourcePorts returns the SourcePorts field if non-nil, zero value otherwise.

### GetSourcePortsOk

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) GetSourcePortsOk() (*[]int32, bool)`

GetSourcePortsOk returns a tuple with the SourcePorts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourcePorts

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) SetSourcePorts(v []int32)`

SetSourcePorts sets SourcePorts field to given value.

### HasSourcePorts

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) HasSourcePorts() bool`

HasSourcePorts returns a boolean if a field has been set.

### SetSourcePortsNil

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) SetSourcePortsNil(b bool)`

 SetSourcePortsNil sets the value for SourcePorts to be an explicit nil

### UnsetSourcePorts
`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) UnsetSourcePorts()`

UnsetSourcePorts ensures that no value is present for SourcePorts, not even an explicit nil
### GetDestinationPorts

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) GetDestinationPorts() []int32`

GetDestinationPorts returns the DestinationPorts field if non-nil, zero value otherwise.

### GetDestinationPortsOk

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) GetDestinationPortsOk() (*[]int32, bool)`

GetDestinationPortsOk returns a tuple with the DestinationPorts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationPorts

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) SetDestinationPorts(v []int32)`

SetDestinationPorts sets DestinationPorts field to given value.

### HasDestinationPorts

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) HasDestinationPorts() bool`

HasDestinationPorts returns a boolean if a field has been set.

### SetDestinationPortsNil

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) SetDestinationPortsNil(b bool)`

 SetDestinationPortsNil sets the value for DestinationPorts to be an explicit nil

### UnsetDestinationPorts
`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) UnsetDestinationPorts()`

UnsetDestinationPorts ensures that no value is present for DestinationPorts, not even an explicit nil
### GetTags

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) GetCustomFields() map[string]map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) GetCustomFieldsOk() (*map[string]map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) SetCustomFields(v map[string]map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *PluginsNetboxSecurityNatPoolMembersCreateRequest) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


