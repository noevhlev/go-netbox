# BriefNatRuleSet

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | [readonly] 
**Url** | **string** |  | [readonly] 
**Display** | **string** |  | [readonly] 
**Name** | **string** |  | 
**Description** | Pointer to **string** |  | [optional] 
**NatType** | Pointer to [**BriefNatRuleSetNatType**](BriefNatRuleSetNatType.md) |  | [optional] 
**Direction** | Pointer to [**BriefNatRuleSetDirection**](BriefNatRuleSetDirection.md) |  | [optional] 
**RuleCount** | **int32** |  | [readonly] 

## Methods

### NewBriefNatRuleSet

`func NewBriefNatRuleSet(id int32, url string, display string, name string, ruleCount int32, ) *BriefNatRuleSet`

NewBriefNatRuleSet instantiates a new BriefNatRuleSet object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBriefNatRuleSetWithDefaults

`func NewBriefNatRuleSetWithDefaults() *BriefNatRuleSet`

NewBriefNatRuleSetWithDefaults instantiates a new BriefNatRuleSet object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *BriefNatRuleSet) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *BriefNatRuleSet) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *BriefNatRuleSet) SetId(v int32)`

SetId sets Id field to given value.


### GetUrl

`func (o *BriefNatRuleSet) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *BriefNatRuleSet) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *BriefNatRuleSet) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetDisplay

`func (o *BriefNatRuleSet) GetDisplay() string`

GetDisplay returns the Display field if non-nil, zero value otherwise.

### GetDisplayOk

`func (o *BriefNatRuleSet) GetDisplayOk() (*string, bool)`

GetDisplayOk returns a tuple with the Display field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplay

`func (o *BriefNatRuleSet) SetDisplay(v string)`

SetDisplay sets Display field to given value.


### GetName

`func (o *BriefNatRuleSet) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *BriefNatRuleSet) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *BriefNatRuleSet) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *BriefNatRuleSet) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *BriefNatRuleSet) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *BriefNatRuleSet) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *BriefNatRuleSet) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetNatType

`func (o *BriefNatRuleSet) GetNatType() BriefNatRuleSetNatType`

GetNatType returns the NatType field if non-nil, zero value otherwise.

### GetNatTypeOk

`func (o *BriefNatRuleSet) GetNatTypeOk() (*BriefNatRuleSetNatType, bool)`

GetNatTypeOk returns a tuple with the NatType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNatType

`func (o *BriefNatRuleSet) SetNatType(v BriefNatRuleSetNatType)`

SetNatType sets NatType field to given value.

### HasNatType

`func (o *BriefNatRuleSet) HasNatType() bool`

HasNatType returns a boolean if a field has been set.

### GetDirection

`func (o *BriefNatRuleSet) GetDirection() BriefNatRuleSetDirection`

GetDirection returns the Direction field if non-nil, zero value otherwise.

### GetDirectionOk

`func (o *BriefNatRuleSet) GetDirectionOk() (*BriefNatRuleSetDirection, bool)`

GetDirectionOk returns a tuple with the Direction field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDirection

`func (o *BriefNatRuleSet) SetDirection(v BriefNatRuleSetDirection)`

SetDirection sets Direction field to given value.

### HasDirection

`func (o *BriefNatRuleSet) HasDirection() bool`

HasDirection returns a boolean if a field has been set.

### GetRuleCount

`func (o *BriefNatRuleSet) GetRuleCount() int32`

GetRuleCount returns the RuleCount field if non-nil, zero value otherwise.

### GetRuleCountOk

`func (o *BriefNatRuleSet) GetRuleCountOk() (*int32, bool)`

GetRuleCountOk returns a tuple with the RuleCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRuleCount

`func (o *BriefNatRuleSet) SetRuleCount(v int32)`

SetRuleCount sets RuleCount field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


