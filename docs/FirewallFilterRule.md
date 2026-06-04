# FirewallFilterRule

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Url** | **string** |  | [readonly] 
**Id** | **int32** |  | [readonly] 
**Display** | **string** |  | [readonly] 
**Name** | **string** |  | 
**Index** | **int32** |  | 
**FirewallFilter** | [**BriefFirewallFilter**](BriefFirewallFilter.md) |  | 
**FromSettings** | Pointer to [**[]FirewallRuleFromSetting**](FirewallRuleFromSetting.md) |  | [optional] 
**ThenSettings** | Pointer to [**[]FirewallRuleThenSetting**](FirewallRuleThenSetting.md) |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to [**[]NestedTag**](NestedTag.md) |  | [optional] 

## Methods

### NewFirewallFilterRule

`func NewFirewallFilterRule(url string, id int32, display string, name string, index int32, firewallFilter BriefFirewallFilter, ) *FirewallFilterRule`

NewFirewallFilterRule instantiates a new FirewallFilterRule object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFirewallFilterRuleWithDefaults

`func NewFirewallFilterRuleWithDefaults() *FirewallFilterRule`

NewFirewallFilterRuleWithDefaults instantiates a new FirewallFilterRule object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetUrl

`func (o *FirewallFilterRule) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *FirewallFilterRule) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *FirewallFilterRule) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetId

`func (o *FirewallFilterRule) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *FirewallFilterRule) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *FirewallFilterRule) SetId(v int32)`

SetId sets Id field to given value.


### GetDisplay

`func (o *FirewallFilterRule) GetDisplay() string`

GetDisplay returns the Display field if non-nil, zero value otherwise.

### GetDisplayOk

`func (o *FirewallFilterRule) GetDisplayOk() (*string, bool)`

GetDisplayOk returns a tuple with the Display field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplay

`func (o *FirewallFilterRule) SetDisplay(v string)`

SetDisplay sets Display field to given value.


### GetName

`func (o *FirewallFilterRule) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *FirewallFilterRule) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *FirewallFilterRule) SetName(v string)`

SetName sets Name field to given value.


### GetIndex

`func (o *FirewallFilterRule) GetIndex() int32`

GetIndex returns the Index field if non-nil, zero value otherwise.

### GetIndexOk

`func (o *FirewallFilterRule) GetIndexOk() (*int32, bool)`

GetIndexOk returns a tuple with the Index field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIndex

`func (o *FirewallFilterRule) SetIndex(v int32)`

SetIndex sets Index field to given value.


### GetFirewallFilter

`func (o *FirewallFilterRule) GetFirewallFilter() BriefFirewallFilter`

GetFirewallFilter returns the FirewallFilter field if non-nil, zero value otherwise.

### GetFirewallFilterOk

`func (o *FirewallFilterRule) GetFirewallFilterOk() (*BriefFirewallFilter, bool)`

GetFirewallFilterOk returns a tuple with the FirewallFilter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirewallFilter

`func (o *FirewallFilterRule) SetFirewallFilter(v BriefFirewallFilter)`

SetFirewallFilter sets FirewallFilter field to given value.


### GetFromSettings

`func (o *FirewallFilterRule) GetFromSettings() []FirewallRuleFromSetting`

GetFromSettings returns the FromSettings field if non-nil, zero value otherwise.

### GetFromSettingsOk

`func (o *FirewallFilterRule) GetFromSettingsOk() (*[]FirewallRuleFromSetting, bool)`

GetFromSettingsOk returns a tuple with the FromSettings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFromSettings

`func (o *FirewallFilterRule) SetFromSettings(v []FirewallRuleFromSetting)`

SetFromSettings sets FromSettings field to given value.

### HasFromSettings

`func (o *FirewallFilterRule) HasFromSettings() bool`

HasFromSettings returns a boolean if a field has been set.

### GetThenSettings

`func (o *FirewallFilterRule) GetThenSettings() []FirewallRuleThenSetting`

GetThenSettings returns the ThenSettings field if non-nil, zero value otherwise.

### GetThenSettingsOk

`func (o *FirewallFilterRule) GetThenSettingsOk() (*[]FirewallRuleThenSetting, bool)`

GetThenSettingsOk returns a tuple with the ThenSettings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThenSettings

`func (o *FirewallFilterRule) SetThenSettings(v []FirewallRuleThenSetting)`

SetThenSettings sets ThenSettings field to given value.

### HasThenSettings

`func (o *FirewallFilterRule) HasThenSettings() bool`

HasThenSettings returns a boolean if a field has been set.

### GetDescription

`func (o *FirewallFilterRule) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *FirewallFilterRule) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *FirewallFilterRule) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *FirewallFilterRule) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetComments

`func (o *FirewallFilterRule) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *FirewallFilterRule) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *FirewallFilterRule) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *FirewallFilterRule) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *FirewallFilterRule) GetTags() []NestedTag`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *FirewallFilterRule) GetTagsOk() (*[]NestedTag, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *FirewallFilterRule) SetTags(v []NestedTag)`

SetTags sets Tags field to given value.

### HasTags

`func (o *FirewallFilterRule) HasTags() bool`

HasTags returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


