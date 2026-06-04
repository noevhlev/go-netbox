# PatchedNatRuleRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RuleSet** | Pointer to [**BriefNatRuleRequestRuleSet**](BriefNatRuleRequestRuleSet.md) |  | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**Status** | Pointer to [**BriefNatRuleStatus**](BriefNatRuleStatus.md) |  | [optional] 
**SourceType** | Pointer to [**NatRuleSourceType**](NatRuleSourceType.md) |  | [optional] 
**DestinationType** | Pointer to [**NatRuleSourceType**](NatRuleSourceType.md) |  | [optional] 
**SourceAddresses** | Pointer to **[]int32** |  | [optional] 
**DestinationAddresses** | Pointer to **[]int32** |  | [optional] 
**SourcePrefixes** | Pointer to **[]int32** |  | [optional] 
**DestinationPrefixes** | Pointer to **[]int32** |  | [optional] 
**SourceRanges** | Pointer to **[]int32** |  | [optional] 
**DestinationRanges** | Pointer to **[]int32** |  | [optional] 
**SourcePool** | Pointer to [**NullableNatRuleRequestSourcePool**](NatRuleRequestSourcePool.md) |  | [optional] 
**DestinationPool** | Pointer to [**NullableNatRuleRequestSourcePool**](NatRuleRequestSourcePool.md) |  | [optional] 
**SourcePorts** | Pointer to **[]int32** |  | [optional] [default to []]
**DestinationPorts** | Pointer to **[]int32** |  | [optional] [default to []]
**Pool** | Pointer to [**NullableNatRuleRequestSourcePool**](NatRuleRequestSourcePool.md) |  | [optional] 
**CustomInterface** | Pointer to [**NullableNatRuleCustomInterface**](NatRuleCustomInterface.md) |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to [**[]NestedTagRequest**](NestedTagRequest.md) |  | [optional] 
**CustomFields** | Pointer to **map[string]interface{}** |  | [optional] 

## Methods

### NewPatchedNatRuleRequest

`func NewPatchedNatRuleRequest() *PatchedNatRuleRequest`

NewPatchedNatRuleRequest instantiates a new PatchedNatRuleRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPatchedNatRuleRequestWithDefaults

`func NewPatchedNatRuleRequestWithDefaults() *PatchedNatRuleRequest`

NewPatchedNatRuleRequestWithDefaults instantiates a new PatchedNatRuleRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRuleSet

`func (o *PatchedNatRuleRequest) GetRuleSet() BriefNatRuleRequestRuleSet`

GetRuleSet returns the RuleSet field if non-nil, zero value otherwise.

### GetRuleSetOk

`func (o *PatchedNatRuleRequest) GetRuleSetOk() (*BriefNatRuleRequestRuleSet, bool)`

GetRuleSetOk returns a tuple with the RuleSet field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRuleSet

`func (o *PatchedNatRuleRequest) SetRuleSet(v BriefNatRuleRequestRuleSet)`

SetRuleSet sets RuleSet field to given value.

### HasRuleSet

`func (o *PatchedNatRuleRequest) HasRuleSet() bool`

HasRuleSet returns a boolean if a field has been set.

### GetName

`func (o *PatchedNatRuleRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PatchedNatRuleRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PatchedNatRuleRequest) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *PatchedNatRuleRequest) HasName() bool`

HasName returns a boolean if a field has been set.

### GetDescription

`func (o *PatchedNatRuleRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PatchedNatRuleRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PatchedNatRuleRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PatchedNatRuleRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetStatus

`func (o *PatchedNatRuleRequest) GetStatus() BriefNatRuleStatus`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *PatchedNatRuleRequest) GetStatusOk() (*BriefNatRuleStatus, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *PatchedNatRuleRequest) SetStatus(v BriefNatRuleStatus)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *PatchedNatRuleRequest) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetSourceType

`func (o *PatchedNatRuleRequest) GetSourceType() NatRuleSourceType`

GetSourceType returns the SourceType field if non-nil, zero value otherwise.

### GetSourceTypeOk

`func (o *PatchedNatRuleRequest) GetSourceTypeOk() (*NatRuleSourceType, bool)`

GetSourceTypeOk returns a tuple with the SourceType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceType

`func (o *PatchedNatRuleRequest) SetSourceType(v NatRuleSourceType)`

SetSourceType sets SourceType field to given value.

### HasSourceType

`func (o *PatchedNatRuleRequest) HasSourceType() bool`

HasSourceType returns a boolean if a field has been set.

### GetDestinationType

`func (o *PatchedNatRuleRequest) GetDestinationType() NatRuleSourceType`

GetDestinationType returns the DestinationType field if non-nil, zero value otherwise.

### GetDestinationTypeOk

`func (o *PatchedNatRuleRequest) GetDestinationTypeOk() (*NatRuleSourceType, bool)`

GetDestinationTypeOk returns a tuple with the DestinationType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationType

`func (o *PatchedNatRuleRequest) SetDestinationType(v NatRuleSourceType)`

SetDestinationType sets DestinationType field to given value.

### HasDestinationType

`func (o *PatchedNatRuleRequest) HasDestinationType() bool`

HasDestinationType returns a boolean if a field has been set.

### GetSourceAddresses

`func (o *PatchedNatRuleRequest) GetSourceAddresses() []*int32`

GetSourceAddresses returns the SourceAddresses field if non-nil, zero value otherwise.

### GetSourceAddressesOk

`func (o *PatchedNatRuleRequest) GetSourceAddressesOk() (*[]*int32, bool)`

GetSourceAddressesOk returns a tuple with the SourceAddresses field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceAddresses

`func (o *PatchedNatRuleRequest) SetSourceAddresses(v []*int32)`

SetSourceAddresses sets SourceAddresses field to given value.

### HasSourceAddresses

`func (o *PatchedNatRuleRequest) HasSourceAddresses() bool`

HasSourceAddresses returns a boolean if a field has been set.

### GetDestinationAddresses

`func (o *PatchedNatRuleRequest) GetDestinationAddresses() []*int32`

GetDestinationAddresses returns the DestinationAddresses field if non-nil, zero value otherwise.

### GetDestinationAddressesOk

`func (o *PatchedNatRuleRequest) GetDestinationAddressesOk() (*[]*int32, bool)`

GetDestinationAddressesOk returns a tuple with the DestinationAddresses field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationAddresses

`func (o *PatchedNatRuleRequest) SetDestinationAddresses(v []*int32)`

SetDestinationAddresses sets DestinationAddresses field to given value.

### HasDestinationAddresses

`func (o *PatchedNatRuleRequest) HasDestinationAddresses() bool`

HasDestinationAddresses returns a boolean if a field has been set.

### GetSourcePrefixes

`func (o *PatchedNatRuleRequest) GetSourcePrefixes() []*int32`

GetSourcePrefixes returns the SourcePrefixes field if non-nil, zero value otherwise.

### GetSourcePrefixesOk

`func (o *PatchedNatRuleRequest) GetSourcePrefixesOk() (*[]*int32, bool)`

GetSourcePrefixesOk returns a tuple with the SourcePrefixes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourcePrefixes

`func (o *PatchedNatRuleRequest) SetSourcePrefixes(v []*int32)`

SetSourcePrefixes sets SourcePrefixes field to given value.

### HasSourcePrefixes

`func (o *PatchedNatRuleRequest) HasSourcePrefixes() bool`

HasSourcePrefixes returns a boolean if a field has been set.

### GetDestinationPrefixes

`func (o *PatchedNatRuleRequest) GetDestinationPrefixes() []*int32`

GetDestinationPrefixes returns the DestinationPrefixes field if non-nil, zero value otherwise.

### GetDestinationPrefixesOk

`func (o *PatchedNatRuleRequest) GetDestinationPrefixesOk() (*[]*int32, bool)`

GetDestinationPrefixesOk returns a tuple with the DestinationPrefixes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationPrefixes

`func (o *PatchedNatRuleRequest) SetDestinationPrefixes(v []*int32)`

SetDestinationPrefixes sets DestinationPrefixes field to given value.

### HasDestinationPrefixes

`func (o *PatchedNatRuleRequest) HasDestinationPrefixes() bool`

HasDestinationPrefixes returns a boolean if a field has been set.

### GetSourceRanges

`func (o *PatchedNatRuleRequest) GetSourceRanges() []int32`

GetSourceRanges returns the SourceRanges field if non-nil, zero value otherwise.

### GetSourceRangesOk

`func (o *PatchedNatRuleRequest) GetSourceRangesOk() (*[]int32, bool)`

GetSourceRangesOk returns a tuple with the SourceRanges field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceRanges

`func (o *PatchedNatRuleRequest) SetSourceRanges(v []int32)`

SetSourceRanges sets SourceRanges field to given value.

### HasSourceRanges

`func (o *PatchedNatRuleRequest) HasSourceRanges() bool`

HasSourceRanges returns a boolean if a field has been set.

### GetDestinationRanges

`func (o *PatchedNatRuleRequest) GetDestinationRanges() []int32`

GetDestinationRanges returns the DestinationRanges field if non-nil, zero value otherwise.

### GetDestinationRangesOk

`func (o *PatchedNatRuleRequest) GetDestinationRangesOk() (*[]int32, bool)`

GetDestinationRangesOk returns a tuple with the DestinationRanges field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationRanges

`func (o *PatchedNatRuleRequest) SetDestinationRanges(v []int32)`

SetDestinationRanges sets DestinationRanges field to given value.

### HasDestinationRanges

`func (o *PatchedNatRuleRequest) HasDestinationRanges() bool`

HasDestinationRanges returns a boolean if a field has been set.

### GetSourcePool

`func (o *PatchedNatRuleRequest) GetSourcePool() NatRuleRequestSourcePool`

GetSourcePool returns the SourcePool field if non-nil, zero value otherwise.

### GetSourcePoolOk

`func (o *PatchedNatRuleRequest) GetSourcePoolOk() (*NatRuleRequestSourcePool, bool)`

GetSourcePoolOk returns a tuple with the SourcePool field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourcePool

`func (o *PatchedNatRuleRequest) SetSourcePool(v NatRuleRequestSourcePool)`

SetSourcePool sets SourcePool field to given value.

### HasSourcePool

`func (o *PatchedNatRuleRequest) HasSourcePool() bool`

HasSourcePool returns a boolean if a field has been set.

### SetSourcePoolNil

`func (o *PatchedNatRuleRequest) SetSourcePoolNil(b bool)`

 SetSourcePoolNil sets the value for SourcePool to be an explicit nil

### UnsetSourcePool
`func (o *PatchedNatRuleRequest) UnsetSourcePool()`

UnsetSourcePool ensures that no value is present for SourcePool, not even an explicit nil
### GetDestinationPool

`func (o *PatchedNatRuleRequest) GetDestinationPool() NatRuleRequestSourcePool`

GetDestinationPool returns the DestinationPool field if non-nil, zero value otherwise.

### GetDestinationPoolOk

`func (o *PatchedNatRuleRequest) GetDestinationPoolOk() (*NatRuleRequestSourcePool, bool)`

GetDestinationPoolOk returns a tuple with the DestinationPool field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationPool

`func (o *PatchedNatRuleRequest) SetDestinationPool(v NatRuleRequestSourcePool)`

SetDestinationPool sets DestinationPool field to given value.

### HasDestinationPool

`func (o *PatchedNatRuleRequest) HasDestinationPool() bool`

HasDestinationPool returns a boolean if a field has been set.

### SetDestinationPoolNil

`func (o *PatchedNatRuleRequest) SetDestinationPoolNil(b bool)`

 SetDestinationPoolNil sets the value for DestinationPool to be an explicit nil

### UnsetDestinationPool
`func (o *PatchedNatRuleRequest) UnsetDestinationPool()`

UnsetDestinationPool ensures that no value is present for DestinationPool, not even an explicit nil
### GetSourcePorts

`func (o *PatchedNatRuleRequest) GetSourcePorts() []int32`

GetSourcePorts returns the SourcePorts field if non-nil, zero value otherwise.

### GetSourcePortsOk

`func (o *PatchedNatRuleRequest) GetSourcePortsOk() (*[]int32, bool)`

GetSourcePortsOk returns a tuple with the SourcePorts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourcePorts

`func (o *PatchedNatRuleRequest) SetSourcePorts(v []int32)`

SetSourcePorts sets SourcePorts field to given value.

### HasSourcePorts

`func (o *PatchedNatRuleRequest) HasSourcePorts() bool`

HasSourcePorts returns a boolean if a field has been set.

### GetDestinationPorts

`func (o *PatchedNatRuleRequest) GetDestinationPorts() []int32`

GetDestinationPorts returns the DestinationPorts field if non-nil, zero value otherwise.

### GetDestinationPortsOk

`func (o *PatchedNatRuleRequest) GetDestinationPortsOk() (*[]int32, bool)`

GetDestinationPortsOk returns a tuple with the DestinationPorts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationPorts

`func (o *PatchedNatRuleRequest) SetDestinationPorts(v []int32)`

SetDestinationPorts sets DestinationPorts field to given value.

### HasDestinationPorts

`func (o *PatchedNatRuleRequest) HasDestinationPorts() bool`

HasDestinationPorts returns a boolean if a field has been set.

### GetPool

`func (o *PatchedNatRuleRequest) GetPool() NatRuleRequestSourcePool`

GetPool returns the Pool field if non-nil, zero value otherwise.

### GetPoolOk

`func (o *PatchedNatRuleRequest) GetPoolOk() (*NatRuleRequestSourcePool, bool)`

GetPoolOk returns a tuple with the Pool field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPool

`func (o *PatchedNatRuleRequest) SetPool(v NatRuleRequestSourcePool)`

SetPool sets Pool field to given value.

### HasPool

`func (o *PatchedNatRuleRequest) HasPool() bool`

HasPool returns a boolean if a field has been set.

### SetPoolNil

`func (o *PatchedNatRuleRequest) SetPoolNil(b bool)`

 SetPoolNil sets the value for Pool to be an explicit nil

### UnsetPool
`func (o *PatchedNatRuleRequest) UnsetPool()`

UnsetPool ensures that no value is present for Pool, not even an explicit nil
### GetCustomInterface

`func (o *PatchedNatRuleRequest) GetCustomInterface() NatRuleCustomInterface`

GetCustomInterface returns the CustomInterface field if non-nil, zero value otherwise.

### GetCustomInterfaceOk

`func (o *PatchedNatRuleRequest) GetCustomInterfaceOk() (*NatRuleCustomInterface, bool)`

GetCustomInterfaceOk returns a tuple with the CustomInterface field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomInterface

`func (o *PatchedNatRuleRequest) SetCustomInterface(v NatRuleCustomInterface)`

SetCustomInterface sets CustomInterface field to given value.

### HasCustomInterface

`func (o *PatchedNatRuleRequest) HasCustomInterface() bool`

HasCustomInterface returns a boolean if a field has been set.

### SetCustomInterfaceNil

`func (o *PatchedNatRuleRequest) SetCustomInterfaceNil(b bool)`

 SetCustomInterfaceNil sets the value for CustomInterface to be an explicit nil

### UnsetCustomInterface
`func (o *PatchedNatRuleRequest) UnsetCustomInterface()`

UnsetCustomInterface ensures that no value is present for CustomInterface, not even an explicit nil
### GetComments

`func (o *PatchedNatRuleRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *PatchedNatRuleRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *PatchedNatRuleRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *PatchedNatRuleRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *PatchedNatRuleRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *PatchedNatRuleRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *PatchedNatRuleRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *PatchedNatRuleRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *PatchedNatRuleRequest) GetCustomFields() map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *PatchedNatRuleRequest) GetCustomFieldsOk() (*map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *PatchedNatRuleRequest) SetCustomFields(v map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *PatchedNatRuleRequest) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


