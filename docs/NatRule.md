# NatRule

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | [readonly] 
**Url** | **string** |  | [readonly] 
**Display** | **string** |  | [readonly] 
**RuleSet** | [**BriefNatRuleSet**](BriefNatRuleSet.md) |  | 
**Name** | **string** |  | 
**Description** | Pointer to **string** |  | [optional] 
**Status** | Pointer to [**BriefNatRuleStatus**](BriefNatRuleStatus.md) |  | [optional] 
**SourceType** | Pointer to [**NatRuleSourceType**](NatRuleSourceType.md) |  | [optional] 
**DestinationType** | Pointer to [**NatRuleSourceType**](NatRuleSourceType.md) |  | [optional] 
**SourceAddresses** | Pointer to [**[]IPAddress**](IPAddress.md) |  | [optional] 
**DestinationAddresses** | Pointer to [**[]IPAddress**](IPAddress.md) |  | [optional] 
**SourcePrefixes** | Pointer to [**[]Prefix**](Prefix.md) |  | [optional] 
**DestinationPrefixes** | Pointer to [**[]Prefix**](Prefix.md) |  | [optional] 
**SourceRanges** | Pointer to **[]int32** |  | [optional] 
**DestinationRanges** | Pointer to **[]int32** |  | [optional] 
**SourcePool** | Pointer to [**NullableBriefNatPool**](BriefNatPool.md) |  | [optional] 
**DestinationPool** | Pointer to [**NullableBriefNatPool**](BriefNatPool.md) |  | [optional] 
**SourcePorts** | Pointer to **[]int32** |  | [optional] [default to []]
**DestinationPorts** | Pointer to **[]int32** |  | [optional] [default to []]
**Pool** | Pointer to [**NullableBriefNatPool**](BriefNatPool.md) |  | [optional] 
**CustomInterface** | Pointer to [**NullableNatRuleCustomInterface**](NatRuleCustomInterface.md) |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to [**[]NestedTag**](NestedTag.md) |  | [optional] 
**CustomFields** | Pointer to **map[string]interface{}** |  | [optional] 
**Created** | Pointer to **NullableTime** |  | [optional] [readonly] 
**LastUpdated** | Pointer to **NullableTime** |  | [optional] [readonly] 

## Methods

### NewNatRule

`func NewNatRule(id int32, url string, display string, ruleSet BriefNatRuleSet, name string, ) *NatRule`

NewNatRule instantiates a new NatRule object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNatRuleWithDefaults

`func NewNatRuleWithDefaults() *NatRule`

NewNatRuleWithDefaults instantiates a new NatRule object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *NatRule) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *NatRule) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *NatRule) SetId(v int32)`

SetId sets Id field to given value.


### GetUrl

`func (o *NatRule) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *NatRule) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *NatRule) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetDisplay

`func (o *NatRule) GetDisplay() string`

GetDisplay returns the Display field if non-nil, zero value otherwise.

### GetDisplayOk

`func (o *NatRule) GetDisplayOk() (*string, bool)`

GetDisplayOk returns a tuple with the Display field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplay

`func (o *NatRule) SetDisplay(v string)`

SetDisplay sets Display field to given value.


### GetRuleSet

`func (o *NatRule) GetRuleSet() BriefNatRuleSet`

GetRuleSet returns the RuleSet field if non-nil, zero value otherwise.

### GetRuleSetOk

`func (o *NatRule) GetRuleSetOk() (*BriefNatRuleSet, bool)`

GetRuleSetOk returns a tuple with the RuleSet field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRuleSet

`func (o *NatRule) SetRuleSet(v BriefNatRuleSet)`

SetRuleSet sets RuleSet field to given value.


### GetName

`func (o *NatRule) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *NatRule) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *NatRule) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *NatRule) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *NatRule) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *NatRule) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *NatRule) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetStatus

`func (o *NatRule) GetStatus() BriefNatRuleStatus`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *NatRule) GetStatusOk() (*BriefNatRuleStatus, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *NatRule) SetStatus(v BriefNatRuleStatus)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *NatRule) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetSourceType

`func (o *NatRule) GetSourceType() NatRuleSourceType`

GetSourceType returns the SourceType field if non-nil, zero value otherwise.

### GetSourceTypeOk

`func (o *NatRule) GetSourceTypeOk() (*NatRuleSourceType, bool)`

GetSourceTypeOk returns a tuple with the SourceType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceType

`func (o *NatRule) SetSourceType(v NatRuleSourceType)`

SetSourceType sets SourceType field to given value.

### HasSourceType

`func (o *NatRule) HasSourceType() bool`

HasSourceType returns a boolean if a field has been set.

### GetDestinationType

`func (o *NatRule) GetDestinationType() NatRuleSourceType`

GetDestinationType returns the DestinationType field if non-nil, zero value otherwise.

### GetDestinationTypeOk

`func (o *NatRule) GetDestinationTypeOk() (*NatRuleSourceType, bool)`

GetDestinationTypeOk returns a tuple with the DestinationType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationType

`func (o *NatRule) SetDestinationType(v NatRuleSourceType)`

SetDestinationType sets DestinationType field to given value.

### HasDestinationType

`func (o *NatRule) HasDestinationType() bool`

HasDestinationType returns a boolean if a field has been set.

### GetSourceAddresses

`func (o *NatRule) GetSourceAddresses() []*IPAddress`

GetSourceAddresses returns the SourceAddresses field if non-nil, zero value otherwise.

### GetSourceAddressesOk

`func (o *NatRule) GetSourceAddressesOk() (*[]*IPAddress, bool)`

GetSourceAddressesOk returns a tuple with the SourceAddresses field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceAddresses

`func (o *NatRule) SetSourceAddresses(v []*IPAddress)`

SetSourceAddresses sets SourceAddresses field to given value.

### HasSourceAddresses

`func (o *NatRule) HasSourceAddresses() bool`

HasSourceAddresses returns a boolean if a field has been set.

### GetDestinationAddresses

`func (o *NatRule) GetDestinationAddresses() []*IPAddress`

GetDestinationAddresses returns the DestinationAddresses field if non-nil, zero value otherwise.

### GetDestinationAddressesOk

`func (o *NatRule) GetDestinationAddressesOk() (*[]*IPAddress, bool)`

GetDestinationAddressesOk returns a tuple with the DestinationAddresses field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationAddresses

`func (o *NatRule) SetDestinationAddresses(v []*IPAddress)`

SetDestinationAddresses sets DestinationAddresses field to given value.

### HasDestinationAddresses

`func (o *NatRule) HasDestinationAddresses() bool`

HasDestinationAddresses returns a boolean if a field has been set.

### GetSourcePrefixes

`func (o *NatRule) GetSourcePrefixes() []*Prefix`

GetSourcePrefixes returns the SourcePrefixes field if non-nil, zero value otherwise.

### GetSourcePrefixesOk

`func (o *NatRule) GetSourcePrefixesOk() (*[]*Prefix, bool)`

GetSourcePrefixesOk returns a tuple with the SourcePrefixes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourcePrefixes

`func (o *NatRule) SetSourcePrefixes(v []*Prefix)`

SetSourcePrefixes sets SourcePrefixes field to given value.

### HasSourcePrefixes

`func (o *NatRule) HasSourcePrefixes() bool`

HasSourcePrefixes returns a boolean if a field has been set.

### GetDestinationPrefixes

`func (o *NatRule) GetDestinationPrefixes() []*Prefix`

GetDestinationPrefixes returns the DestinationPrefixes field if non-nil, zero value otherwise.

### GetDestinationPrefixesOk

`func (o *NatRule) GetDestinationPrefixesOk() (*[]*Prefix, bool)`

GetDestinationPrefixesOk returns a tuple with the DestinationPrefixes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationPrefixes

`func (o *NatRule) SetDestinationPrefixes(v []*Prefix)`

SetDestinationPrefixes sets DestinationPrefixes field to given value.

### HasDestinationPrefixes

`func (o *NatRule) HasDestinationPrefixes() bool`

HasDestinationPrefixes returns a boolean if a field has been set.

### GetSourceRanges

`func (o *NatRule) GetSourceRanges() []int32`

GetSourceRanges returns the SourceRanges field if non-nil, zero value otherwise.

### GetSourceRangesOk

`func (o *NatRule) GetSourceRangesOk() (*[]int32, bool)`

GetSourceRangesOk returns a tuple with the SourceRanges field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceRanges

`func (o *NatRule) SetSourceRanges(v []int32)`

SetSourceRanges sets SourceRanges field to given value.

### HasSourceRanges

`func (o *NatRule) HasSourceRanges() bool`

HasSourceRanges returns a boolean if a field has been set.

### GetDestinationRanges

`func (o *NatRule) GetDestinationRanges() []int32`

GetDestinationRanges returns the DestinationRanges field if non-nil, zero value otherwise.

### GetDestinationRangesOk

`func (o *NatRule) GetDestinationRangesOk() (*[]int32, bool)`

GetDestinationRangesOk returns a tuple with the DestinationRanges field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationRanges

`func (o *NatRule) SetDestinationRanges(v []int32)`

SetDestinationRanges sets DestinationRanges field to given value.

### HasDestinationRanges

`func (o *NatRule) HasDestinationRanges() bool`

HasDestinationRanges returns a boolean if a field has been set.

### GetSourcePool

`func (o *NatRule) GetSourcePool() BriefNatPool`

GetSourcePool returns the SourcePool field if non-nil, zero value otherwise.

### GetSourcePoolOk

`func (o *NatRule) GetSourcePoolOk() (*BriefNatPool, bool)`

GetSourcePoolOk returns a tuple with the SourcePool field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourcePool

`func (o *NatRule) SetSourcePool(v BriefNatPool)`

SetSourcePool sets SourcePool field to given value.

### HasSourcePool

`func (o *NatRule) HasSourcePool() bool`

HasSourcePool returns a boolean if a field has been set.

### SetSourcePoolNil

`func (o *NatRule) SetSourcePoolNil(b bool)`

 SetSourcePoolNil sets the value for SourcePool to be an explicit nil

### UnsetSourcePool
`func (o *NatRule) UnsetSourcePool()`

UnsetSourcePool ensures that no value is present for SourcePool, not even an explicit nil
### GetDestinationPool

`func (o *NatRule) GetDestinationPool() BriefNatPool`

GetDestinationPool returns the DestinationPool field if non-nil, zero value otherwise.

### GetDestinationPoolOk

`func (o *NatRule) GetDestinationPoolOk() (*BriefNatPool, bool)`

GetDestinationPoolOk returns a tuple with the DestinationPool field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationPool

`func (o *NatRule) SetDestinationPool(v BriefNatPool)`

SetDestinationPool sets DestinationPool field to given value.

### HasDestinationPool

`func (o *NatRule) HasDestinationPool() bool`

HasDestinationPool returns a boolean if a field has been set.

### SetDestinationPoolNil

`func (o *NatRule) SetDestinationPoolNil(b bool)`

 SetDestinationPoolNil sets the value for DestinationPool to be an explicit nil

### UnsetDestinationPool
`func (o *NatRule) UnsetDestinationPool()`

UnsetDestinationPool ensures that no value is present for DestinationPool, not even an explicit nil
### GetSourcePorts

`func (o *NatRule) GetSourcePorts() []int32`

GetSourcePorts returns the SourcePorts field if non-nil, zero value otherwise.

### GetSourcePortsOk

`func (o *NatRule) GetSourcePortsOk() (*[]int32, bool)`

GetSourcePortsOk returns a tuple with the SourcePorts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourcePorts

`func (o *NatRule) SetSourcePorts(v []int32)`

SetSourcePorts sets SourcePorts field to given value.

### HasSourcePorts

`func (o *NatRule) HasSourcePorts() bool`

HasSourcePorts returns a boolean if a field has been set.

### GetDestinationPorts

`func (o *NatRule) GetDestinationPorts() []int32`

GetDestinationPorts returns the DestinationPorts field if non-nil, zero value otherwise.

### GetDestinationPortsOk

`func (o *NatRule) GetDestinationPortsOk() (*[]int32, bool)`

GetDestinationPortsOk returns a tuple with the DestinationPorts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationPorts

`func (o *NatRule) SetDestinationPorts(v []int32)`

SetDestinationPorts sets DestinationPorts field to given value.

### HasDestinationPorts

`func (o *NatRule) HasDestinationPorts() bool`

HasDestinationPorts returns a boolean if a field has been set.

### GetPool

`func (o *NatRule) GetPool() BriefNatPool`

GetPool returns the Pool field if non-nil, zero value otherwise.

### GetPoolOk

`func (o *NatRule) GetPoolOk() (*BriefNatPool, bool)`

GetPoolOk returns a tuple with the Pool field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPool

`func (o *NatRule) SetPool(v BriefNatPool)`

SetPool sets Pool field to given value.

### HasPool

`func (o *NatRule) HasPool() bool`

HasPool returns a boolean if a field has been set.

### SetPoolNil

`func (o *NatRule) SetPoolNil(b bool)`

 SetPoolNil sets the value for Pool to be an explicit nil

### UnsetPool
`func (o *NatRule) UnsetPool()`

UnsetPool ensures that no value is present for Pool, not even an explicit nil
### GetCustomInterface

`func (o *NatRule) GetCustomInterface() NatRuleCustomInterface`

GetCustomInterface returns the CustomInterface field if non-nil, zero value otherwise.

### GetCustomInterfaceOk

`func (o *NatRule) GetCustomInterfaceOk() (*NatRuleCustomInterface, bool)`

GetCustomInterfaceOk returns a tuple with the CustomInterface field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomInterface

`func (o *NatRule) SetCustomInterface(v NatRuleCustomInterface)`

SetCustomInterface sets CustomInterface field to given value.

### HasCustomInterface

`func (o *NatRule) HasCustomInterface() bool`

HasCustomInterface returns a boolean if a field has been set.

### SetCustomInterfaceNil

`func (o *NatRule) SetCustomInterfaceNil(b bool)`

 SetCustomInterfaceNil sets the value for CustomInterface to be an explicit nil

### UnsetCustomInterface
`func (o *NatRule) UnsetCustomInterface()`

UnsetCustomInterface ensures that no value is present for CustomInterface, not even an explicit nil
### GetComments

`func (o *NatRule) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *NatRule) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *NatRule) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *NatRule) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *NatRule) GetTags() []NestedTag`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *NatRule) GetTagsOk() (*[]NestedTag, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *NatRule) SetTags(v []NestedTag)`

SetTags sets Tags field to given value.

### HasTags

`func (o *NatRule) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *NatRule) GetCustomFields() map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *NatRule) GetCustomFieldsOk() (*map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *NatRule) SetCustomFields(v map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *NatRule) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.

### GetCreated

`func (o *NatRule) GetCreated() time.Time`

GetCreated returns the Created field if non-nil, zero value otherwise.

### GetCreatedOk

`func (o *NatRule) GetCreatedOk() (*time.Time, bool)`

GetCreatedOk returns a tuple with the Created field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreated

`func (o *NatRule) SetCreated(v time.Time)`

SetCreated sets Created field to given value.

### HasCreated

`func (o *NatRule) HasCreated() bool`

HasCreated returns a boolean if a field has been set.

### SetCreatedNil

`func (o *NatRule) SetCreatedNil(b bool)`

 SetCreatedNil sets the value for Created to be an explicit nil

### UnsetCreated
`func (o *NatRule) UnsetCreated()`

UnsetCreated ensures that no value is present for Created, not even an explicit nil
### GetLastUpdated

`func (o *NatRule) GetLastUpdated() time.Time`

GetLastUpdated returns the LastUpdated field if non-nil, zero value otherwise.

### GetLastUpdatedOk

`func (o *NatRule) GetLastUpdatedOk() (*time.Time, bool)`

GetLastUpdatedOk returns a tuple with the LastUpdated field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastUpdated

`func (o *NatRule) SetLastUpdated(v time.Time)`

SetLastUpdated sets LastUpdated field to given value.

### HasLastUpdated

`func (o *NatRule) HasLastUpdated() bool`

HasLastUpdated returns a boolean if a field has been set.

### SetLastUpdatedNil

`func (o *NatRule) SetLastUpdatedNil(b bool)`

 SetLastUpdatedNil sets the value for LastUpdated to be an explicit nil

### UnsetLastUpdated
`func (o *NatRule) UnsetLastUpdated()`

UnsetLastUpdated ensures that no value is present for LastUpdated, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


