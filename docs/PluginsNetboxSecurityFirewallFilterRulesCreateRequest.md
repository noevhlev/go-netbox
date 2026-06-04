# PluginsNetboxSecurityFirewallFilterRulesCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**Index** | **int32** |  | 
**FirewallFilter** | [**FirewallFilterAssignmentRequestFirewallFilter**](FirewallFilterAssignmentRequestFirewallFilter.md) |  | 
**FromSettings** | Pointer to [**[]FirewallRuleFromSettingRequest**](FirewallRuleFromSettingRequest.md) |  | [optional] 
**ThenSettings** | Pointer to [**[]FirewallRuleThenSettingRequest**](FirewallRuleThenSettingRequest.md) |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to [**[]NestedTagRequest**](NestedTagRequest.md) |  | [optional] 

## Methods

### NewPluginsNetboxSecurityFirewallFilterRulesCreateRequest

`func NewPluginsNetboxSecurityFirewallFilterRulesCreateRequest(name string, index int32, firewallFilter FirewallFilterAssignmentRequestFirewallFilter, ) *PluginsNetboxSecurityFirewallFilterRulesCreateRequest`

NewPluginsNetboxSecurityFirewallFilterRulesCreateRequest instantiates a new PluginsNetboxSecurityFirewallFilterRulesCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPluginsNetboxSecurityFirewallFilterRulesCreateRequestWithDefaults

`func NewPluginsNetboxSecurityFirewallFilterRulesCreateRequestWithDefaults() *PluginsNetboxSecurityFirewallFilterRulesCreateRequest`

NewPluginsNetboxSecurityFirewallFilterRulesCreateRequestWithDefaults instantiates a new PluginsNetboxSecurityFirewallFilterRulesCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *PluginsNetboxSecurityFirewallFilterRulesCreateRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PluginsNetboxSecurityFirewallFilterRulesCreateRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PluginsNetboxSecurityFirewallFilterRulesCreateRequest) SetName(v string)`

SetName sets Name field to given value.


### GetIndex

`func (o *PluginsNetboxSecurityFirewallFilterRulesCreateRequest) GetIndex() int32`

GetIndex returns the Index field if non-nil, zero value otherwise.

### GetIndexOk

`func (o *PluginsNetboxSecurityFirewallFilterRulesCreateRequest) GetIndexOk() (*int32, bool)`

GetIndexOk returns a tuple with the Index field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIndex

`func (o *PluginsNetboxSecurityFirewallFilterRulesCreateRequest) SetIndex(v int32)`

SetIndex sets Index field to given value.


### GetFirewallFilter

`func (o *PluginsNetboxSecurityFirewallFilterRulesCreateRequest) GetFirewallFilter() FirewallFilterAssignmentRequestFirewallFilter`

GetFirewallFilter returns the FirewallFilter field if non-nil, zero value otherwise.

### GetFirewallFilterOk

`func (o *PluginsNetboxSecurityFirewallFilterRulesCreateRequest) GetFirewallFilterOk() (*FirewallFilterAssignmentRequestFirewallFilter, bool)`

GetFirewallFilterOk returns a tuple with the FirewallFilter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirewallFilter

`func (o *PluginsNetboxSecurityFirewallFilterRulesCreateRequest) SetFirewallFilter(v FirewallFilterAssignmentRequestFirewallFilter)`

SetFirewallFilter sets FirewallFilter field to given value.


### GetFromSettings

`func (o *PluginsNetboxSecurityFirewallFilterRulesCreateRequest) GetFromSettings() []FirewallRuleFromSettingRequest`

GetFromSettings returns the FromSettings field if non-nil, zero value otherwise.

### GetFromSettingsOk

`func (o *PluginsNetboxSecurityFirewallFilterRulesCreateRequest) GetFromSettingsOk() (*[]FirewallRuleFromSettingRequest, bool)`

GetFromSettingsOk returns a tuple with the FromSettings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFromSettings

`func (o *PluginsNetboxSecurityFirewallFilterRulesCreateRequest) SetFromSettings(v []FirewallRuleFromSettingRequest)`

SetFromSettings sets FromSettings field to given value.

### HasFromSettings

`func (o *PluginsNetboxSecurityFirewallFilterRulesCreateRequest) HasFromSettings() bool`

HasFromSettings returns a boolean if a field has been set.

### GetThenSettings

`func (o *PluginsNetboxSecurityFirewallFilterRulesCreateRequest) GetThenSettings() []FirewallRuleThenSettingRequest`

GetThenSettings returns the ThenSettings field if non-nil, zero value otherwise.

### GetThenSettingsOk

`func (o *PluginsNetboxSecurityFirewallFilterRulesCreateRequest) GetThenSettingsOk() (*[]FirewallRuleThenSettingRequest, bool)`

GetThenSettingsOk returns a tuple with the ThenSettings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThenSettings

`func (o *PluginsNetboxSecurityFirewallFilterRulesCreateRequest) SetThenSettings(v []FirewallRuleThenSettingRequest)`

SetThenSettings sets ThenSettings field to given value.

### HasThenSettings

`func (o *PluginsNetboxSecurityFirewallFilterRulesCreateRequest) HasThenSettings() bool`

HasThenSettings returns a boolean if a field has been set.

### GetDescription

`func (o *PluginsNetboxSecurityFirewallFilterRulesCreateRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PluginsNetboxSecurityFirewallFilterRulesCreateRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PluginsNetboxSecurityFirewallFilterRulesCreateRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PluginsNetboxSecurityFirewallFilterRulesCreateRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetComments

`func (o *PluginsNetboxSecurityFirewallFilterRulesCreateRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *PluginsNetboxSecurityFirewallFilterRulesCreateRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *PluginsNetboxSecurityFirewallFilterRulesCreateRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *PluginsNetboxSecurityFirewallFilterRulesCreateRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *PluginsNetboxSecurityFirewallFilterRulesCreateRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *PluginsNetboxSecurityFirewallFilterRulesCreateRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *PluginsNetboxSecurityFirewallFilterRulesCreateRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *PluginsNetboxSecurityFirewallFilterRulesCreateRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


