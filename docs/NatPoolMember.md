# NatPoolMember

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | [readonly] 
**Url** | **string** |  | [readonly] 
**Display** | **string** |  | [readonly] 
**Name** | **string** |  | 
**Description** | Pointer to **string** |  | [optional] 
**Pool** | [**BriefNatPool**](BriefNatPool.md) |  | 
**Status** | Pointer to [**NatPoolMemberStatus**](NatPoolMemberStatus.md) |  | [optional] 
**Address** | Pointer to [**NullableBriefIPAddress**](BriefIPAddress.md) |  | [optional] 
**Prefix** | Pointer to [**NullableBriefPrefix**](BriefPrefix.md) |  | [optional] 
**AddressRange** | Pointer to [**NullableBriefIPRange**](BriefIPRange.md) |  | [optional] 
**SourcePorts** | Pointer to **[]int32** |  | [optional] 
**DestinationPorts** | Pointer to **[]int32** |  | [optional] 
**Tags** | Pointer to [**[]NestedTag**](NestedTag.md) |  | [optional] 
**CustomFields** | Pointer to **map[string]interface{}** |  | [optional] 
**Created** | Pointer to **NullableTime** |  | [optional] [readonly] 
**LastUpdated** | Pointer to **NullableTime** |  | [optional] [readonly] 

## Methods

### NewNatPoolMember

`func NewNatPoolMember(id int32, url string, display string, name string, pool BriefNatPool, ) *NatPoolMember`

NewNatPoolMember instantiates a new NatPoolMember object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNatPoolMemberWithDefaults

`func NewNatPoolMemberWithDefaults() *NatPoolMember`

NewNatPoolMemberWithDefaults instantiates a new NatPoolMember object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *NatPoolMember) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *NatPoolMember) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *NatPoolMember) SetId(v int32)`

SetId sets Id field to given value.


### GetUrl

`func (o *NatPoolMember) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *NatPoolMember) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *NatPoolMember) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetDisplay

`func (o *NatPoolMember) GetDisplay() string`

GetDisplay returns the Display field if non-nil, zero value otherwise.

### GetDisplayOk

`func (o *NatPoolMember) GetDisplayOk() (*string, bool)`

GetDisplayOk returns a tuple with the Display field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplay

`func (o *NatPoolMember) SetDisplay(v string)`

SetDisplay sets Display field to given value.


### GetName

`func (o *NatPoolMember) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *NatPoolMember) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *NatPoolMember) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *NatPoolMember) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *NatPoolMember) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *NatPoolMember) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *NatPoolMember) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetPool

`func (o *NatPoolMember) GetPool() BriefNatPool`

GetPool returns the Pool field if non-nil, zero value otherwise.

### GetPoolOk

`func (o *NatPoolMember) GetPoolOk() (*BriefNatPool, bool)`

GetPoolOk returns a tuple with the Pool field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPool

`func (o *NatPoolMember) SetPool(v BriefNatPool)`

SetPool sets Pool field to given value.


### GetStatus

`func (o *NatPoolMember) GetStatus() NatPoolMemberStatus`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *NatPoolMember) GetStatusOk() (*NatPoolMemberStatus, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *NatPoolMember) SetStatus(v NatPoolMemberStatus)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *NatPoolMember) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetAddress

`func (o *NatPoolMember) GetAddress() BriefIPAddress`

GetAddress returns the Address field if non-nil, zero value otherwise.

### GetAddressOk

`func (o *NatPoolMember) GetAddressOk() (*BriefIPAddress, bool)`

GetAddressOk returns a tuple with the Address field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddress

`func (o *NatPoolMember) SetAddress(v BriefIPAddress)`

SetAddress sets Address field to given value.

### HasAddress

`func (o *NatPoolMember) HasAddress() bool`

HasAddress returns a boolean if a field has been set.

### SetAddressNil

`func (o *NatPoolMember) SetAddressNil(b bool)`

 SetAddressNil sets the value for Address to be an explicit nil

### UnsetAddress
`func (o *NatPoolMember) UnsetAddress()`

UnsetAddress ensures that no value is present for Address, not even an explicit nil
### GetPrefix

`func (o *NatPoolMember) GetPrefix() BriefPrefix`

GetPrefix returns the Prefix field if non-nil, zero value otherwise.

### GetPrefixOk

`func (o *NatPoolMember) GetPrefixOk() (*BriefPrefix, bool)`

GetPrefixOk returns a tuple with the Prefix field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrefix

`func (o *NatPoolMember) SetPrefix(v BriefPrefix)`

SetPrefix sets Prefix field to given value.

### HasPrefix

`func (o *NatPoolMember) HasPrefix() bool`

HasPrefix returns a boolean if a field has been set.

### SetPrefixNil

`func (o *NatPoolMember) SetPrefixNil(b bool)`

 SetPrefixNil sets the value for Prefix to be an explicit nil

### UnsetPrefix
`func (o *NatPoolMember) UnsetPrefix()`

UnsetPrefix ensures that no value is present for Prefix, not even an explicit nil
### GetAddressRange

`func (o *NatPoolMember) GetAddressRange() BriefIPRange`

GetAddressRange returns the AddressRange field if non-nil, zero value otherwise.

### GetAddressRangeOk

`func (o *NatPoolMember) GetAddressRangeOk() (*BriefIPRange, bool)`

GetAddressRangeOk returns a tuple with the AddressRange field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddressRange

`func (o *NatPoolMember) SetAddressRange(v BriefIPRange)`

SetAddressRange sets AddressRange field to given value.

### HasAddressRange

`func (o *NatPoolMember) HasAddressRange() bool`

HasAddressRange returns a boolean if a field has been set.

### SetAddressRangeNil

`func (o *NatPoolMember) SetAddressRangeNil(b bool)`

 SetAddressRangeNil sets the value for AddressRange to be an explicit nil

### UnsetAddressRange
`func (o *NatPoolMember) UnsetAddressRange()`

UnsetAddressRange ensures that no value is present for AddressRange, not even an explicit nil
### GetSourcePorts

`func (o *NatPoolMember) GetSourcePorts() []int32`

GetSourcePorts returns the SourcePorts field if non-nil, zero value otherwise.

### GetSourcePortsOk

`func (o *NatPoolMember) GetSourcePortsOk() (*[]int32, bool)`

GetSourcePortsOk returns a tuple with the SourcePorts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourcePorts

`func (o *NatPoolMember) SetSourcePorts(v []int32)`

SetSourcePorts sets SourcePorts field to given value.

### HasSourcePorts

`func (o *NatPoolMember) HasSourcePorts() bool`

HasSourcePorts returns a boolean if a field has been set.

### SetSourcePortsNil

`func (o *NatPoolMember) SetSourcePortsNil(b bool)`

 SetSourcePortsNil sets the value for SourcePorts to be an explicit nil

### UnsetSourcePorts
`func (o *NatPoolMember) UnsetSourcePorts()`

UnsetSourcePorts ensures that no value is present for SourcePorts, not even an explicit nil
### GetDestinationPorts

`func (o *NatPoolMember) GetDestinationPorts() []int32`

GetDestinationPorts returns the DestinationPorts field if non-nil, zero value otherwise.

### GetDestinationPortsOk

`func (o *NatPoolMember) GetDestinationPortsOk() (*[]int32, bool)`

GetDestinationPortsOk returns a tuple with the DestinationPorts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationPorts

`func (o *NatPoolMember) SetDestinationPorts(v []int32)`

SetDestinationPorts sets DestinationPorts field to given value.

### HasDestinationPorts

`func (o *NatPoolMember) HasDestinationPorts() bool`

HasDestinationPorts returns a boolean if a field has been set.

### SetDestinationPortsNil

`func (o *NatPoolMember) SetDestinationPortsNil(b bool)`

 SetDestinationPortsNil sets the value for DestinationPorts to be an explicit nil

### UnsetDestinationPorts
`func (o *NatPoolMember) UnsetDestinationPorts()`

UnsetDestinationPorts ensures that no value is present for DestinationPorts, not even an explicit nil
### GetTags

`func (o *NatPoolMember) GetTags() []NestedTag`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *NatPoolMember) GetTagsOk() (*[]NestedTag, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *NatPoolMember) SetTags(v []NestedTag)`

SetTags sets Tags field to given value.

### HasTags

`func (o *NatPoolMember) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *NatPoolMember) GetCustomFields() map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *NatPoolMember) GetCustomFieldsOk() (*map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *NatPoolMember) SetCustomFields(v map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *NatPoolMember) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.

### GetCreated

`func (o *NatPoolMember) GetCreated() time.Time`

GetCreated returns the Created field if non-nil, zero value otherwise.

### GetCreatedOk

`func (o *NatPoolMember) GetCreatedOk() (*time.Time, bool)`

GetCreatedOk returns a tuple with the Created field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreated

`func (o *NatPoolMember) SetCreated(v time.Time)`

SetCreated sets Created field to given value.

### HasCreated

`func (o *NatPoolMember) HasCreated() bool`

HasCreated returns a boolean if a field has been set.

### SetCreatedNil

`func (o *NatPoolMember) SetCreatedNil(b bool)`

 SetCreatedNil sets the value for Created to be an explicit nil

### UnsetCreated
`func (o *NatPoolMember) UnsetCreated()`

UnsetCreated ensures that no value is present for Created, not even an explicit nil
### GetLastUpdated

`func (o *NatPoolMember) GetLastUpdated() time.Time`

GetLastUpdated returns the LastUpdated field if non-nil, zero value otherwise.

### GetLastUpdatedOk

`func (o *NatPoolMember) GetLastUpdatedOk() (*time.Time, bool)`

GetLastUpdatedOk returns a tuple with the LastUpdated field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastUpdated

`func (o *NatPoolMember) SetLastUpdated(v time.Time)`

SetLastUpdated sets LastUpdated field to given value.

### HasLastUpdated

`func (o *NatPoolMember) HasLastUpdated() bool`

HasLastUpdated returns a boolean if a field has been set.

### SetLastUpdatedNil

`func (o *NatPoolMember) SetLastUpdatedNil(b bool)`

 SetLastUpdatedNil sets the value for LastUpdated to be an explicit nil

### UnsetLastUpdated
`func (o *NatPoolMember) UnsetLastUpdated()`

UnsetLastUpdated ensures that no value is present for LastUpdated, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


