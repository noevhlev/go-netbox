# BriefNatRule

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

## Methods

### NewBriefNatRule

`func NewBriefNatRule(id int32, url string, display string, ruleSet BriefNatRuleSet, name string, ) *BriefNatRule`

NewBriefNatRule instantiates a new BriefNatRule object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBriefNatRuleWithDefaults

`func NewBriefNatRuleWithDefaults() *BriefNatRule`

NewBriefNatRuleWithDefaults instantiates a new BriefNatRule object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *BriefNatRule) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *BriefNatRule) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *BriefNatRule) SetId(v int32)`

SetId sets Id field to given value.


### GetUrl

`func (o *BriefNatRule) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *BriefNatRule) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *BriefNatRule) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetDisplay

`func (o *BriefNatRule) GetDisplay() string`

GetDisplay returns the Display field if non-nil, zero value otherwise.

### GetDisplayOk

`func (o *BriefNatRule) GetDisplayOk() (*string, bool)`

GetDisplayOk returns a tuple with the Display field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplay

`func (o *BriefNatRule) SetDisplay(v string)`

SetDisplay sets Display field to given value.


### GetRuleSet

`func (o *BriefNatRule) GetRuleSet() BriefNatRuleSet`

GetRuleSet returns the RuleSet field if non-nil, zero value otherwise.

### GetRuleSetOk

`func (o *BriefNatRule) GetRuleSetOk() (*BriefNatRuleSet, bool)`

GetRuleSetOk returns a tuple with the RuleSet field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRuleSet

`func (o *BriefNatRule) SetRuleSet(v BriefNatRuleSet)`

SetRuleSet sets RuleSet field to given value.


### GetName

`func (o *BriefNatRule) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *BriefNatRule) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *BriefNatRule) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *BriefNatRule) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *BriefNatRule) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *BriefNatRule) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *BriefNatRule) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetStatus

`func (o *BriefNatRule) GetStatus() BriefNatRuleStatus`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *BriefNatRule) GetStatusOk() (*BriefNatRuleStatus, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *BriefNatRule) SetStatus(v BriefNatRuleStatus)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *BriefNatRule) HasStatus() bool`

HasStatus returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


