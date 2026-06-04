# PluginsNetboxSecurityPolicersCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**Description** | Pointer to **string** |  | [optional] 
**Tenant** | Pointer to [**NullableASNRangeRequestTenant**](ASNRangeRequestTenant.md) |  | [optional] 
**LogicalInterfacePolicer** | Pointer to **NullableBool** |  | [optional] 
**PhysicalInterfacePolicer** | Pointer to **NullableBool** |  | [optional] 
**BandwidthLimit** | Pointer to **NullableInt32** |  | [optional] 
**BandwidthPercent** | Pointer to **NullableInt32** |  | [optional] 
**BurstSizeLimit** | Pointer to **NullableInt32** |  | [optional] 
**LossPriority** | Pointer to [**NullableBriefPolicerLossPriority**](BriefPolicerLossPriority.md) |  | [optional] 
**ForwardingClass** | Pointer to [**NullableBriefPolicerForwardingClass**](BriefPolicerForwardingClass.md) |  | [optional] 
**Discard** | Pointer to **NullableBool** |  | [optional] 
**OutOfProfile** | Pointer to **NullableBool** |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to [**[]NestedTagRequest**](NestedTagRequest.md) |  | [optional] 
**CustomFields** | Pointer to **map[string]map[string]interface{}** |  | [optional] 

## Methods

### NewPluginsNetboxSecurityPolicersCreateRequest

`func NewPluginsNetboxSecurityPolicersCreateRequest(name string, ) *PluginsNetboxSecurityPolicersCreateRequest`

NewPluginsNetboxSecurityPolicersCreateRequest instantiates a new PluginsNetboxSecurityPolicersCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPluginsNetboxSecurityPolicersCreateRequestWithDefaults

`func NewPluginsNetboxSecurityPolicersCreateRequestWithDefaults() *PluginsNetboxSecurityPolicersCreateRequest`

NewPluginsNetboxSecurityPolicersCreateRequestWithDefaults instantiates a new PluginsNetboxSecurityPolicersCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *PluginsNetboxSecurityPolicersCreateRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PluginsNetboxSecurityPolicersCreateRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PluginsNetboxSecurityPolicersCreateRequest) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *PluginsNetboxSecurityPolicersCreateRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PluginsNetboxSecurityPolicersCreateRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PluginsNetboxSecurityPolicersCreateRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PluginsNetboxSecurityPolicersCreateRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetTenant

`func (o *PluginsNetboxSecurityPolicersCreateRequest) GetTenant() ASNRangeRequestTenant`

GetTenant returns the Tenant field if non-nil, zero value otherwise.

### GetTenantOk

`func (o *PluginsNetboxSecurityPolicersCreateRequest) GetTenantOk() (*ASNRangeRequestTenant, bool)`

GetTenantOk returns a tuple with the Tenant field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTenant

`func (o *PluginsNetboxSecurityPolicersCreateRequest) SetTenant(v ASNRangeRequestTenant)`

SetTenant sets Tenant field to given value.

### HasTenant

`func (o *PluginsNetboxSecurityPolicersCreateRequest) HasTenant() bool`

HasTenant returns a boolean if a field has been set.

### SetTenantNil

`func (o *PluginsNetboxSecurityPolicersCreateRequest) SetTenantNil(b bool)`

 SetTenantNil sets the value for Tenant to be an explicit nil

### UnsetTenant
`func (o *PluginsNetboxSecurityPolicersCreateRequest) UnsetTenant()`

UnsetTenant ensures that no value is present for Tenant, not even an explicit nil
### GetLogicalInterfacePolicer

`func (o *PluginsNetboxSecurityPolicersCreateRequest) GetLogicalInterfacePolicer() bool`

GetLogicalInterfacePolicer returns the LogicalInterfacePolicer field if non-nil, zero value otherwise.

### GetLogicalInterfacePolicerOk

`func (o *PluginsNetboxSecurityPolicersCreateRequest) GetLogicalInterfacePolicerOk() (*bool, bool)`

GetLogicalInterfacePolicerOk returns a tuple with the LogicalInterfacePolicer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogicalInterfacePolicer

`func (o *PluginsNetboxSecurityPolicersCreateRequest) SetLogicalInterfacePolicer(v bool)`

SetLogicalInterfacePolicer sets LogicalInterfacePolicer field to given value.

### HasLogicalInterfacePolicer

`func (o *PluginsNetboxSecurityPolicersCreateRequest) HasLogicalInterfacePolicer() bool`

HasLogicalInterfacePolicer returns a boolean if a field has been set.

### SetLogicalInterfacePolicerNil

`func (o *PluginsNetboxSecurityPolicersCreateRequest) SetLogicalInterfacePolicerNil(b bool)`

 SetLogicalInterfacePolicerNil sets the value for LogicalInterfacePolicer to be an explicit nil

### UnsetLogicalInterfacePolicer
`func (o *PluginsNetboxSecurityPolicersCreateRequest) UnsetLogicalInterfacePolicer()`

UnsetLogicalInterfacePolicer ensures that no value is present for LogicalInterfacePolicer, not even an explicit nil
### GetPhysicalInterfacePolicer

`func (o *PluginsNetboxSecurityPolicersCreateRequest) GetPhysicalInterfacePolicer() bool`

GetPhysicalInterfacePolicer returns the PhysicalInterfacePolicer field if non-nil, zero value otherwise.

### GetPhysicalInterfacePolicerOk

`func (o *PluginsNetboxSecurityPolicersCreateRequest) GetPhysicalInterfacePolicerOk() (*bool, bool)`

GetPhysicalInterfacePolicerOk returns a tuple with the PhysicalInterfacePolicer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPhysicalInterfacePolicer

`func (o *PluginsNetboxSecurityPolicersCreateRequest) SetPhysicalInterfacePolicer(v bool)`

SetPhysicalInterfacePolicer sets PhysicalInterfacePolicer field to given value.

### HasPhysicalInterfacePolicer

`func (o *PluginsNetboxSecurityPolicersCreateRequest) HasPhysicalInterfacePolicer() bool`

HasPhysicalInterfacePolicer returns a boolean if a field has been set.

### SetPhysicalInterfacePolicerNil

`func (o *PluginsNetboxSecurityPolicersCreateRequest) SetPhysicalInterfacePolicerNil(b bool)`

 SetPhysicalInterfacePolicerNil sets the value for PhysicalInterfacePolicer to be an explicit nil

### UnsetPhysicalInterfacePolicer
`func (o *PluginsNetboxSecurityPolicersCreateRequest) UnsetPhysicalInterfacePolicer()`

UnsetPhysicalInterfacePolicer ensures that no value is present for PhysicalInterfacePolicer, not even an explicit nil
### GetBandwidthLimit

`func (o *PluginsNetboxSecurityPolicersCreateRequest) GetBandwidthLimit() int32`

GetBandwidthLimit returns the BandwidthLimit field if non-nil, zero value otherwise.

### GetBandwidthLimitOk

`func (o *PluginsNetboxSecurityPolicersCreateRequest) GetBandwidthLimitOk() (*int32, bool)`

GetBandwidthLimitOk returns a tuple with the BandwidthLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBandwidthLimit

`func (o *PluginsNetboxSecurityPolicersCreateRequest) SetBandwidthLimit(v int32)`

SetBandwidthLimit sets BandwidthLimit field to given value.

### HasBandwidthLimit

`func (o *PluginsNetboxSecurityPolicersCreateRequest) HasBandwidthLimit() bool`

HasBandwidthLimit returns a boolean if a field has been set.

### SetBandwidthLimitNil

`func (o *PluginsNetboxSecurityPolicersCreateRequest) SetBandwidthLimitNil(b bool)`

 SetBandwidthLimitNil sets the value for BandwidthLimit to be an explicit nil

### UnsetBandwidthLimit
`func (o *PluginsNetboxSecurityPolicersCreateRequest) UnsetBandwidthLimit()`

UnsetBandwidthLimit ensures that no value is present for BandwidthLimit, not even an explicit nil
### GetBandwidthPercent

`func (o *PluginsNetboxSecurityPolicersCreateRequest) GetBandwidthPercent() int32`

GetBandwidthPercent returns the BandwidthPercent field if non-nil, zero value otherwise.

### GetBandwidthPercentOk

`func (o *PluginsNetboxSecurityPolicersCreateRequest) GetBandwidthPercentOk() (*int32, bool)`

GetBandwidthPercentOk returns a tuple with the BandwidthPercent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBandwidthPercent

`func (o *PluginsNetboxSecurityPolicersCreateRequest) SetBandwidthPercent(v int32)`

SetBandwidthPercent sets BandwidthPercent field to given value.

### HasBandwidthPercent

`func (o *PluginsNetboxSecurityPolicersCreateRequest) HasBandwidthPercent() bool`

HasBandwidthPercent returns a boolean if a field has been set.

### SetBandwidthPercentNil

`func (o *PluginsNetboxSecurityPolicersCreateRequest) SetBandwidthPercentNil(b bool)`

 SetBandwidthPercentNil sets the value for BandwidthPercent to be an explicit nil

### UnsetBandwidthPercent
`func (o *PluginsNetboxSecurityPolicersCreateRequest) UnsetBandwidthPercent()`

UnsetBandwidthPercent ensures that no value is present for BandwidthPercent, not even an explicit nil
### GetBurstSizeLimit

`func (o *PluginsNetboxSecurityPolicersCreateRequest) GetBurstSizeLimit() int32`

GetBurstSizeLimit returns the BurstSizeLimit field if non-nil, zero value otherwise.

### GetBurstSizeLimitOk

`func (o *PluginsNetboxSecurityPolicersCreateRequest) GetBurstSizeLimitOk() (*int32, bool)`

GetBurstSizeLimitOk returns a tuple with the BurstSizeLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBurstSizeLimit

`func (o *PluginsNetboxSecurityPolicersCreateRequest) SetBurstSizeLimit(v int32)`

SetBurstSizeLimit sets BurstSizeLimit field to given value.

### HasBurstSizeLimit

`func (o *PluginsNetboxSecurityPolicersCreateRequest) HasBurstSizeLimit() bool`

HasBurstSizeLimit returns a boolean if a field has been set.

### SetBurstSizeLimitNil

`func (o *PluginsNetboxSecurityPolicersCreateRequest) SetBurstSizeLimitNil(b bool)`

 SetBurstSizeLimitNil sets the value for BurstSizeLimit to be an explicit nil

### UnsetBurstSizeLimit
`func (o *PluginsNetboxSecurityPolicersCreateRequest) UnsetBurstSizeLimit()`

UnsetBurstSizeLimit ensures that no value is present for BurstSizeLimit, not even an explicit nil
### GetLossPriority

`func (o *PluginsNetboxSecurityPolicersCreateRequest) GetLossPriority() BriefPolicerLossPriority`

GetLossPriority returns the LossPriority field if non-nil, zero value otherwise.

### GetLossPriorityOk

`func (o *PluginsNetboxSecurityPolicersCreateRequest) GetLossPriorityOk() (*BriefPolicerLossPriority, bool)`

GetLossPriorityOk returns a tuple with the LossPriority field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLossPriority

`func (o *PluginsNetboxSecurityPolicersCreateRequest) SetLossPriority(v BriefPolicerLossPriority)`

SetLossPriority sets LossPriority field to given value.

### HasLossPriority

`func (o *PluginsNetboxSecurityPolicersCreateRequest) HasLossPriority() bool`

HasLossPriority returns a boolean if a field has been set.

### SetLossPriorityNil

`func (o *PluginsNetboxSecurityPolicersCreateRequest) SetLossPriorityNil(b bool)`

 SetLossPriorityNil sets the value for LossPriority to be an explicit nil

### UnsetLossPriority
`func (o *PluginsNetboxSecurityPolicersCreateRequest) UnsetLossPriority()`

UnsetLossPriority ensures that no value is present for LossPriority, not even an explicit nil
### GetForwardingClass

`func (o *PluginsNetboxSecurityPolicersCreateRequest) GetForwardingClass() BriefPolicerForwardingClass`

GetForwardingClass returns the ForwardingClass field if non-nil, zero value otherwise.

### GetForwardingClassOk

`func (o *PluginsNetboxSecurityPolicersCreateRequest) GetForwardingClassOk() (*BriefPolicerForwardingClass, bool)`

GetForwardingClassOk returns a tuple with the ForwardingClass field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetForwardingClass

`func (o *PluginsNetboxSecurityPolicersCreateRequest) SetForwardingClass(v BriefPolicerForwardingClass)`

SetForwardingClass sets ForwardingClass field to given value.

### HasForwardingClass

`func (o *PluginsNetboxSecurityPolicersCreateRequest) HasForwardingClass() bool`

HasForwardingClass returns a boolean if a field has been set.

### SetForwardingClassNil

`func (o *PluginsNetboxSecurityPolicersCreateRequest) SetForwardingClassNil(b bool)`

 SetForwardingClassNil sets the value for ForwardingClass to be an explicit nil

### UnsetForwardingClass
`func (o *PluginsNetboxSecurityPolicersCreateRequest) UnsetForwardingClass()`

UnsetForwardingClass ensures that no value is present for ForwardingClass, not even an explicit nil
### GetDiscard

`func (o *PluginsNetboxSecurityPolicersCreateRequest) GetDiscard() bool`

GetDiscard returns the Discard field if non-nil, zero value otherwise.

### GetDiscardOk

`func (o *PluginsNetboxSecurityPolicersCreateRequest) GetDiscardOk() (*bool, bool)`

GetDiscardOk returns a tuple with the Discard field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDiscard

`func (o *PluginsNetboxSecurityPolicersCreateRequest) SetDiscard(v bool)`

SetDiscard sets Discard field to given value.

### HasDiscard

`func (o *PluginsNetboxSecurityPolicersCreateRequest) HasDiscard() bool`

HasDiscard returns a boolean if a field has been set.

### SetDiscardNil

`func (o *PluginsNetboxSecurityPolicersCreateRequest) SetDiscardNil(b bool)`

 SetDiscardNil sets the value for Discard to be an explicit nil

### UnsetDiscard
`func (o *PluginsNetboxSecurityPolicersCreateRequest) UnsetDiscard()`

UnsetDiscard ensures that no value is present for Discard, not even an explicit nil
### GetOutOfProfile

`func (o *PluginsNetboxSecurityPolicersCreateRequest) GetOutOfProfile() bool`

GetOutOfProfile returns the OutOfProfile field if non-nil, zero value otherwise.

### GetOutOfProfileOk

`func (o *PluginsNetboxSecurityPolicersCreateRequest) GetOutOfProfileOk() (*bool, bool)`

GetOutOfProfileOk returns a tuple with the OutOfProfile field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOutOfProfile

`func (o *PluginsNetboxSecurityPolicersCreateRequest) SetOutOfProfile(v bool)`

SetOutOfProfile sets OutOfProfile field to given value.

### HasOutOfProfile

`func (o *PluginsNetboxSecurityPolicersCreateRequest) HasOutOfProfile() bool`

HasOutOfProfile returns a boolean if a field has been set.

### SetOutOfProfileNil

`func (o *PluginsNetboxSecurityPolicersCreateRequest) SetOutOfProfileNil(b bool)`

 SetOutOfProfileNil sets the value for OutOfProfile to be an explicit nil

### UnsetOutOfProfile
`func (o *PluginsNetboxSecurityPolicersCreateRequest) UnsetOutOfProfile()`

UnsetOutOfProfile ensures that no value is present for OutOfProfile, not even an explicit nil
### GetComments

`func (o *PluginsNetboxSecurityPolicersCreateRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *PluginsNetboxSecurityPolicersCreateRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *PluginsNetboxSecurityPolicersCreateRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *PluginsNetboxSecurityPolicersCreateRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *PluginsNetboxSecurityPolicersCreateRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *PluginsNetboxSecurityPolicersCreateRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *PluginsNetboxSecurityPolicersCreateRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *PluginsNetboxSecurityPolicersCreateRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *PluginsNetboxSecurityPolicersCreateRequest) GetCustomFields() map[string]map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *PluginsNetboxSecurityPolicersCreateRequest) GetCustomFieldsOk() (*map[string]map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *PluginsNetboxSecurityPolicersCreateRequest) SetCustomFields(v map[string]map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *PluginsNetboxSecurityPolicersCreateRequest) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


