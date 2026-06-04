# FirewallFilterRuleRequest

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

### NewFirewallFilterRuleRequest

`func NewFirewallFilterRuleRequest(name string, index int32, firewallFilter FirewallFilterAssignmentRequestFirewallFilter, ) *FirewallFilterRuleRequest`

NewFirewallFilterRuleRequest instantiates a new FirewallFilterRuleRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFirewallFilterRuleRequestWithDefaults

`func NewFirewallFilterRuleRequestWithDefaults() *FirewallFilterRuleRequest`

NewFirewallFilterRuleRequestWithDefaults instantiates a new FirewallFilterRuleRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *FirewallFilterRuleRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *FirewallFilterRuleRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *FirewallFilterRuleRequest) SetName(v string)`

SetName sets Name field to given value.


### GetIndex

`func (o *FirewallFilterRuleRequest) GetIndex() int32`

GetIndex returns the Index field if non-nil, zero value otherwise.

### GetIndexOk

`func (o *FirewallFilterRuleRequest) GetIndexOk() (*int32, bool)`

GetIndexOk returns a tuple with the Index field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIndex

`func (o *FirewallFilterRuleRequest) SetIndex(v int32)`

SetIndex sets Index field to given value.


### GetFirewallFilter

`func (o *FirewallFilterRuleRequest) GetFirewallFilter() FirewallFilterAssignmentRequestFirewallFilter`

GetFirewallFilter returns the FirewallFilter field if non-nil, zero value otherwise.

### GetFirewallFilterOk

`func (o *FirewallFilterRuleRequest) GetFirewallFilterOk() (*FirewallFilterAssignmentRequestFirewallFilter, bool)`

GetFirewallFilterOk returns a tuple with the FirewallFilter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirewallFilter

`func (o *FirewallFilterRuleRequest) SetFirewallFilter(v FirewallFilterAssignmentRequestFirewallFilter)`

SetFirewallFilter sets FirewallFilter field to given value.


### GetFromSettings

`func (o *FirewallFilterRuleRequest) GetFromSettings() []FirewallRuleFromSettingRequest`

GetFromSettings returns the FromSettings field if non-nil, zero value otherwise.

### GetFromSettingsOk

`func (o *FirewallFilterRuleRequest) GetFromSettingsOk() (*[]FirewallRuleFromSettingRequest, bool)`

GetFromSettingsOk returns a tuple with the FromSettings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFromSettings

`func (o *FirewallFilterRuleRequest) SetFromSettings(v []FirewallRuleFromSettingRequest)`

SetFromSettings sets FromSettings field to given value.

### HasFromSettings

`func (o *FirewallFilterRuleRequest) HasFromSettings() bool`

HasFromSettings returns a boolean if a field has been set.

### GetThenSettings

`func (o *FirewallFilterRuleRequest) GetThenSettings() []FirewallRuleThenSettingRequest`

GetThenSettings returns the ThenSettings field if non-nil, zero value otherwise.

### GetThenSettingsOk

`func (o *FirewallFilterRuleRequest) GetThenSettingsOk() (*[]FirewallRuleThenSettingRequest, bool)`

GetThenSettingsOk returns a tuple with the ThenSettings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThenSettings

`func (o *FirewallFilterRuleRequest) SetThenSettings(v []FirewallRuleThenSettingRequest)`

SetThenSettings sets ThenSettings field to given value.

### HasThenSettings

`func (o *FirewallFilterRuleRequest) HasThenSettings() bool`

HasThenSettings returns a boolean if a field has been set.

### GetDescription

`func (o *FirewallFilterRuleRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *FirewallFilterRuleRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *FirewallFilterRuleRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *FirewallFilterRuleRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetComments

`func (o *FirewallFilterRuleRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *FirewallFilterRuleRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *FirewallFilterRuleRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *FirewallFilterRuleRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *FirewallFilterRuleRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *FirewallFilterRuleRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *FirewallFilterRuleRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *FirewallFilterRuleRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


