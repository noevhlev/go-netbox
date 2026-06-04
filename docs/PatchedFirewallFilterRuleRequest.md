# PatchedFirewallFilterRuleRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** |  | [optional] 
**Index** | Pointer to **int32** |  | [optional] 
**FirewallFilter** | Pointer to [**FirewallFilterAssignmentRequestFirewallFilter**](FirewallFilterAssignmentRequestFirewallFilter.md) |  | [optional] 
**FromSettings** | Pointer to [**[]FirewallRuleFromSettingRequest**](FirewallRuleFromSettingRequest.md) |  | [optional] 
**ThenSettings** | Pointer to [**[]FirewallRuleThenSettingRequest**](FirewallRuleThenSettingRequest.md) |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to [**[]NestedTagRequest**](NestedTagRequest.md) |  | [optional] 

## Methods

### NewPatchedFirewallFilterRuleRequest

`func NewPatchedFirewallFilterRuleRequest() *PatchedFirewallFilterRuleRequest`

NewPatchedFirewallFilterRuleRequest instantiates a new PatchedFirewallFilterRuleRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPatchedFirewallFilterRuleRequestWithDefaults

`func NewPatchedFirewallFilterRuleRequestWithDefaults() *PatchedFirewallFilterRuleRequest`

NewPatchedFirewallFilterRuleRequestWithDefaults instantiates a new PatchedFirewallFilterRuleRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *PatchedFirewallFilterRuleRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PatchedFirewallFilterRuleRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PatchedFirewallFilterRuleRequest) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *PatchedFirewallFilterRuleRequest) HasName() bool`

HasName returns a boolean if a field has been set.

### GetIndex

`func (o *PatchedFirewallFilterRuleRequest) GetIndex() int32`

GetIndex returns the Index field if non-nil, zero value otherwise.

### GetIndexOk

`func (o *PatchedFirewallFilterRuleRequest) GetIndexOk() (*int32, bool)`

GetIndexOk returns a tuple with the Index field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIndex

`func (o *PatchedFirewallFilterRuleRequest) SetIndex(v int32)`

SetIndex sets Index field to given value.

### HasIndex

`func (o *PatchedFirewallFilterRuleRequest) HasIndex() bool`

HasIndex returns a boolean if a field has been set.

### GetFirewallFilter

`func (o *PatchedFirewallFilterRuleRequest) GetFirewallFilter() FirewallFilterAssignmentRequestFirewallFilter`

GetFirewallFilter returns the FirewallFilter field if non-nil, zero value otherwise.

### GetFirewallFilterOk

`func (o *PatchedFirewallFilterRuleRequest) GetFirewallFilterOk() (*FirewallFilterAssignmentRequestFirewallFilter, bool)`

GetFirewallFilterOk returns a tuple with the FirewallFilter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirewallFilter

`func (o *PatchedFirewallFilterRuleRequest) SetFirewallFilter(v FirewallFilterAssignmentRequestFirewallFilter)`

SetFirewallFilter sets FirewallFilter field to given value.

### HasFirewallFilter

`func (o *PatchedFirewallFilterRuleRequest) HasFirewallFilter() bool`

HasFirewallFilter returns a boolean if a field has been set.

### GetFromSettings

`func (o *PatchedFirewallFilterRuleRequest) GetFromSettings() []FirewallRuleFromSettingRequest`

GetFromSettings returns the FromSettings field if non-nil, zero value otherwise.

### GetFromSettingsOk

`func (o *PatchedFirewallFilterRuleRequest) GetFromSettingsOk() (*[]FirewallRuleFromSettingRequest, bool)`

GetFromSettingsOk returns a tuple with the FromSettings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFromSettings

`func (o *PatchedFirewallFilterRuleRequest) SetFromSettings(v []FirewallRuleFromSettingRequest)`

SetFromSettings sets FromSettings field to given value.

### HasFromSettings

`func (o *PatchedFirewallFilterRuleRequest) HasFromSettings() bool`

HasFromSettings returns a boolean if a field has been set.

### GetThenSettings

`func (o *PatchedFirewallFilterRuleRequest) GetThenSettings() []FirewallRuleThenSettingRequest`

GetThenSettings returns the ThenSettings field if non-nil, zero value otherwise.

### GetThenSettingsOk

`func (o *PatchedFirewallFilterRuleRequest) GetThenSettingsOk() (*[]FirewallRuleThenSettingRequest, bool)`

GetThenSettingsOk returns a tuple with the ThenSettings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThenSettings

`func (o *PatchedFirewallFilterRuleRequest) SetThenSettings(v []FirewallRuleThenSettingRequest)`

SetThenSettings sets ThenSettings field to given value.

### HasThenSettings

`func (o *PatchedFirewallFilterRuleRequest) HasThenSettings() bool`

HasThenSettings returns a boolean if a field has been set.

### GetDescription

`func (o *PatchedFirewallFilterRuleRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PatchedFirewallFilterRuleRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PatchedFirewallFilterRuleRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PatchedFirewallFilterRuleRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetComments

`func (o *PatchedFirewallFilterRuleRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *PatchedFirewallFilterRuleRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *PatchedFirewallFilterRuleRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *PatchedFirewallFilterRuleRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *PatchedFirewallFilterRuleRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *PatchedFirewallFilterRuleRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *PatchedFirewallFilterRuleRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *PatchedFirewallFilterRuleRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


