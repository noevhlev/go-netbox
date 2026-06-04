# PluginsNetboxSecurityNatRulesCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RuleSet** | [**BriefNatRuleRequestRuleSet**](BriefNatRuleRequestRuleSet.md) |  | 
**Name** | **string** |  | 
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
**CustomFields** | Pointer to **map[string]map[string]interface{}** |  | [optional] 

## Methods

### NewPluginsNetboxSecurityNatRulesCreateRequest

`func NewPluginsNetboxSecurityNatRulesCreateRequest(ruleSet BriefNatRuleRequestRuleSet, name string, ) *PluginsNetboxSecurityNatRulesCreateRequest`

NewPluginsNetboxSecurityNatRulesCreateRequest instantiates a new PluginsNetboxSecurityNatRulesCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPluginsNetboxSecurityNatRulesCreateRequestWithDefaults

`func NewPluginsNetboxSecurityNatRulesCreateRequestWithDefaults() *PluginsNetboxSecurityNatRulesCreateRequest`

NewPluginsNetboxSecurityNatRulesCreateRequestWithDefaults instantiates a new PluginsNetboxSecurityNatRulesCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRuleSet

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetRuleSet() BriefNatRuleRequestRuleSet`

GetRuleSet returns the RuleSet field if non-nil, zero value otherwise.

### GetRuleSetOk

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetRuleSetOk() (*BriefNatRuleRequestRuleSet, bool)`

GetRuleSetOk returns a tuple with the RuleSet field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRuleSet

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) SetRuleSet(v BriefNatRuleRequestRuleSet)`

SetRuleSet sets RuleSet field to given value.


### GetName

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetStatus

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetStatus() BriefNatRuleStatus`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetStatusOk() (*BriefNatRuleStatus, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) SetStatus(v BriefNatRuleStatus)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetSourceType

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetSourceType() NatRuleSourceType`

GetSourceType returns the SourceType field if non-nil, zero value otherwise.

### GetSourceTypeOk

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetSourceTypeOk() (*NatRuleSourceType, bool)`

GetSourceTypeOk returns a tuple with the SourceType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceType

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) SetSourceType(v NatRuleSourceType)`

SetSourceType sets SourceType field to given value.

### HasSourceType

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) HasSourceType() bool`

HasSourceType returns a boolean if a field has been set.

### GetDestinationType

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetDestinationType() NatRuleSourceType`

GetDestinationType returns the DestinationType field if non-nil, zero value otherwise.

### GetDestinationTypeOk

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetDestinationTypeOk() (*NatRuleSourceType, bool)`

GetDestinationTypeOk returns a tuple with the DestinationType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationType

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) SetDestinationType(v NatRuleSourceType)`

SetDestinationType sets DestinationType field to given value.

### HasDestinationType

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) HasDestinationType() bool`

HasDestinationType returns a boolean if a field has been set.

### GetSourceAddresses

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetSourceAddresses() []*int32`

GetSourceAddresses returns the SourceAddresses field if non-nil, zero value otherwise.

### GetSourceAddressesOk

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetSourceAddressesOk() (*[]*int32, bool)`

GetSourceAddressesOk returns a tuple with the SourceAddresses field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceAddresses

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) SetSourceAddresses(v []*int32)`

SetSourceAddresses sets SourceAddresses field to given value.

### HasSourceAddresses

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) HasSourceAddresses() bool`

HasSourceAddresses returns a boolean if a field has been set.

### GetDestinationAddresses

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetDestinationAddresses() []*int32`

GetDestinationAddresses returns the DestinationAddresses field if non-nil, zero value otherwise.

### GetDestinationAddressesOk

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetDestinationAddressesOk() (*[]*int32, bool)`

GetDestinationAddressesOk returns a tuple with the DestinationAddresses field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationAddresses

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) SetDestinationAddresses(v []*int32)`

SetDestinationAddresses sets DestinationAddresses field to given value.

### HasDestinationAddresses

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) HasDestinationAddresses() bool`

HasDestinationAddresses returns a boolean if a field has been set.

### GetSourcePrefixes

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetSourcePrefixes() []*int32`

GetSourcePrefixes returns the SourcePrefixes field if non-nil, zero value otherwise.

### GetSourcePrefixesOk

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetSourcePrefixesOk() (*[]*int32, bool)`

GetSourcePrefixesOk returns a tuple with the SourcePrefixes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourcePrefixes

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) SetSourcePrefixes(v []*int32)`

SetSourcePrefixes sets SourcePrefixes field to given value.

### HasSourcePrefixes

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) HasSourcePrefixes() bool`

HasSourcePrefixes returns a boolean if a field has been set.

### GetDestinationPrefixes

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetDestinationPrefixes() []*int32`

GetDestinationPrefixes returns the DestinationPrefixes field if non-nil, zero value otherwise.

### GetDestinationPrefixesOk

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetDestinationPrefixesOk() (*[]*int32, bool)`

GetDestinationPrefixesOk returns a tuple with the DestinationPrefixes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationPrefixes

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) SetDestinationPrefixes(v []*int32)`

SetDestinationPrefixes sets DestinationPrefixes field to given value.

### HasDestinationPrefixes

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) HasDestinationPrefixes() bool`

HasDestinationPrefixes returns a boolean if a field has been set.

### GetSourceRanges

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetSourceRanges() []int32`

GetSourceRanges returns the SourceRanges field if non-nil, zero value otherwise.

### GetSourceRangesOk

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetSourceRangesOk() (*[]int32, bool)`

GetSourceRangesOk returns a tuple with the SourceRanges field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceRanges

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) SetSourceRanges(v []int32)`

SetSourceRanges sets SourceRanges field to given value.

### HasSourceRanges

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) HasSourceRanges() bool`

HasSourceRanges returns a boolean if a field has been set.

### GetDestinationRanges

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetDestinationRanges() []int32`

GetDestinationRanges returns the DestinationRanges field if non-nil, zero value otherwise.

### GetDestinationRangesOk

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetDestinationRangesOk() (*[]int32, bool)`

GetDestinationRangesOk returns a tuple with the DestinationRanges field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationRanges

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) SetDestinationRanges(v []int32)`

SetDestinationRanges sets DestinationRanges field to given value.

### HasDestinationRanges

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) HasDestinationRanges() bool`

HasDestinationRanges returns a boolean if a field has been set.

### GetSourcePool

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetSourcePool() NatRuleRequestSourcePool`

GetSourcePool returns the SourcePool field if non-nil, zero value otherwise.

### GetSourcePoolOk

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetSourcePoolOk() (*NatRuleRequestSourcePool, bool)`

GetSourcePoolOk returns a tuple with the SourcePool field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourcePool

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) SetSourcePool(v NatRuleRequestSourcePool)`

SetSourcePool sets SourcePool field to given value.

### HasSourcePool

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) HasSourcePool() bool`

HasSourcePool returns a boolean if a field has been set.

### SetSourcePoolNil

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) SetSourcePoolNil(b bool)`

 SetSourcePoolNil sets the value for SourcePool to be an explicit nil

### UnsetSourcePool
`func (o *PluginsNetboxSecurityNatRulesCreateRequest) UnsetSourcePool()`

UnsetSourcePool ensures that no value is present for SourcePool, not even an explicit nil
### GetDestinationPool

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetDestinationPool() NatRuleRequestSourcePool`

GetDestinationPool returns the DestinationPool field if non-nil, zero value otherwise.

### GetDestinationPoolOk

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetDestinationPoolOk() (*NatRuleRequestSourcePool, bool)`

GetDestinationPoolOk returns a tuple with the DestinationPool field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationPool

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) SetDestinationPool(v NatRuleRequestSourcePool)`

SetDestinationPool sets DestinationPool field to given value.

### HasDestinationPool

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) HasDestinationPool() bool`

HasDestinationPool returns a boolean if a field has been set.

### SetDestinationPoolNil

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) SetDestinationPoolNil(b bool)`

 SetDestinationPoolNil sets the value for DestinationPool to be an explicit nil

### UnsetDestinationPool
`func (o *PluginsNetboxSecurityNatRulesCreateRequest) UnsetDestinationPool()`

UnsetDestinationPool ensures that no value is present for DestinationPool, not even an explicit nil
### GetSourcePorts

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetSourcePorts() []int32`

GetSourcePorts returns the SourcePorts field if non-nil, zero value otherwise.

### GetSourcePortsOk

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetSourcePortsOk() (*[]int32, bool)`

GetSourcePortsOk returns a tuple with the SourcePorts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourcePorts

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) SetSourcePorts(v []int32)`

SetSourcePorts sets SourcePorts field to given value.

### HasSourcePorts

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) HasSourcePorts() bool`

HasSourcePorts returns a boolean if a field has been set.

### GetDestinationPorts

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetDestinationPorts() []int32`

GetDestinationPorts returns the DestinationPorts field if non-nil, zero value otherwise.

### GetDestinationPortsOk

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetDestinationPortsOk() (*[]int32, bool)`

GetDestinationPortsOk returns a tuple with the DestinationPorts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationPorts

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) SetDestinationPorts(v []int32)`

SetDestinationPorts sets DestinationPorts field to given value.

### HasDestinationPorts

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) HasDestinationPorts() bool`

HasDestinationPorts returns a boolean if a field has been set.

### GetPool

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetPool() NatRuleRequestSourcePool`

GetPool returns the Pool field if non-nil, zero value otherwise.

### GetPoolOk

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetPoolOk() (*NatRuleRequestSourcePool, bool)`

GetPoolOk returns a tuple with the Pool field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPool

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) SetPool(v NatRuleRequestSourcePool)`

SetPool sets Pool field to given value.

### HasPool

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) HasPool() bool`

HasPool returns a boolean if a field has been set.

### SetPoolNil

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) SetPoolNil(b bool)`

 SetPoolNil sets the value for Pool to be an explicit nil

### UnsetPool
`func (o *PluginsNetboxSecurityNatRulesCreateRequest) UnsetPool()`

UnsetPool ensures that no value is present for Pool, not even an explicit nil
### GetCustomInterface

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetCustomInterface() NatRuleCustomInterface`

GetCustomInterface returns the CustomInterface field if non-nil, zero value otherwise.

### GetCustomInterfaceOk

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetCustomInterfaceOk() (*NatRuleCustomInterface, bool)`

GetCustomInterfaceOk returns a tuple with the CustomInterface field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomInterface

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) SetCustomInterface(v NatRuleCustomInterface)`

SetCustomInterface sets CustomInterface field to given value.

### HasCustomInterface

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) HasCustomInterface() bool`

HasCustomInterface returns a boolean if a field has been set.

### SetCustomInterfaceNil

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) SetCustomInterfaceNil(b bool)`

 SetCustomInterfaceNil sets the value for CustomInterface to be an explicit nil

### UnsetCustomInterface
`func (o *PluginsNetboxSecurityNatRulesCreateRequest) UnsetCustomInterface()`

UnsetCustomInterface ensures that no value is present for CustomInterface, not even an explicit nil
### GetComments

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetCustomFields() map[string]map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) GetCustomFieldsOk() (*map[string]map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) SetCustomFields(v map[string]map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *PluginsNetboxSecurityNatRulesCreateRequest) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


