# BriefFirewallFilter

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | [readonly] 
**Url** | **string** |  | [readonly] 
**Display** | **string** |  | [readonly] 
**Name** | **string** |  | 
**Family** | Pointer to [**NullableBriefFirewallFilterFamily**](BriefFirewallFilterFamily.md) |  | [optional] 
**RuleCount** | **int32** |  | [readonly] 
**Description** | Pointer to **string** |  | [optional] 

## Methods

### NewBriefFirewallFilter

`func NewBriefFirewallFilter(id int32, url string, display string, name string, ruleCount int32, ) *BriefFirewallFilter`

NewBriefFirewallFilter instantiates a new BriefFirewallFilter object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBriefFirewallFilterWithDefaults

`func NewBriefFirewallFilterWithDefaults() *BriefFirewallFilter`

NewBriefFirewallFilterWithDefaults instantiates a new BriefFirewallFilter object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *BriefFirewallFilter) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *BriefFirewallFilter) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *BriefFirewallFilter) SetId(v int32)`

SetId sets Id field to given value.


### GetUrl

`func (o *BriefFirewallFilter) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *BriefFirewallFilter) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *BriefFirewallFilter) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetDisplay

`func (o *BriefFirewallFilter) GetDisplay() string`

GetDisplay returns the Display field if non-nil, zero value otherwise.

### GetDisplayOk

`func (o *BriefFirewallFilter) GetDisplayOk() (*string, bool)`

GetDisplayOk returns a tuple with the Display field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplay

`func (o *BriefFirewallFilter) SetDisplay(v string)`

SetDisplay sets Display field to given value.


### GetName

`func (o *BriefFirewallFilter) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *BriefFirewallFilter) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *BriefFirewallFilter) SetName(v string)`

SetName sets Name field to given value.


### GetFamily

`func (o *BriefFirewallFilter) GetFamily() BriefFirewallFilterFamily`

GetFamily returns the Family field if non-nil, zero value otherwise.

### GetFamilyOk

`func (o *BriefFirewallFilter) GetFamilyOk() (*BriefFirewallFilterFamily, bool)`

GetFamilyOk returns a tuple with the Family field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFamily

`func (o *BriefFirewallFilter) SetFamily(v BriefFirewallFilterFamily)`

SetFamily sets Family field to given value.

### HasFamily

`func (o *BriefFirewallFilter) HasFamily() bool`

HasFamily returns a boolean if a field has been set.

### SetFamilyNil

`func (o *BriefFirewallFilter) SetFamilyNil(b bool)`

 SetFamilyNil sets the value for Family to be an explicit nil

### UnsetFamily
`func (o *BriefFirewallFilter) UnsetFamily()`

UnsetFamily ensures that no value is present for Family, not even an explicit nil
### GetRuleCount

`func (o *BriefFirewallFilter) GetRuleCount() int32`

GetRuleCount returns the RuleCount field if non-nil, zero value otherwise.

### GetRuleCountOk

`func (o *BriefFirewallFilter) GetRuleCountOk() (*int32, bool)`

GetRuleCountOk returns a tuple with the RuleCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRuleCount

`func (o *BriefFirewallFilter) SetRuleCount(v int32)`

SetRuleCount sets RuleCount field to given value.


### GetDescription

`func (o *BriefFirewallFilter) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *BriefFirewallFilter) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *BriefFirewallFilter) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *BriefFirewallFilter) HasDescription() bool`

HasDescription returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


