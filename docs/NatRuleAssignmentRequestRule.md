# NatRuleAssignmentRequestRule

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RuleSet** | [**BriefNatRuleRequestRuleSet**](BriefNatRuleRequestRuleSet.md) |  | 
**Name** | **string** |  | 
**Description** | Pointer to **string** |  | [optional] 
**Status** | Pointer to [**BriefNatRuleStatus**](BriefNatRuleStatus.md) |  | [optional] 

## Methods

### NewNatRuleAssignmentRequestRule

`func NewNatRuleAssignmentRequestRule(ruleSet BriefNatRuleRequestRuleSet, name string, ) *NatRuleAssignmentRequestRule`

NewNatRuleAssignmentRequestRule instantiates a new NatRuleAssignmentRequestRule object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNatRuleAssignmentRequestRuleWithDefaults

`func NewNatRuleAssignmentRequestRuleWithDefaults() *NatRuleAssignmentRequestRule`

NewNatRuleAssignmentRequestRuleWithDefaults instantiates a new NatRuleAssignmentRequestRule object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRuleSet

`func (o *NatRuleAssignmentRequestRule) GetRuleSet() BriefNatRuleRequestRuleSet`

GetRuleSet returns the RuleSet field if non-nil, zero value otherwise.

### GetRuleSetOk

`func (o *NatRuleAssignmentRequestRule) GetRuleSetOk() (*BriefNatRuleRequestRuleSet, bool)`

GetRuleSetOk returns a tuple with the RuleSet field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRuleSet

`func (o *NatRuleAssignmentRequestRule) SetRuleSet(v BriefNatRuleRequestRuleSet)`

SetRuleSet sets RuleSet field to given value.


### GetName

`func (o *NatRuleAssignmentRequestRule) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *NatRuleAssignmentRequestRule) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *NatRuleAssignmentRequestRule) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *NatRuleAssignmentRequestRule) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *NatRuleAssignmentRequestRule) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *NatRuleAssignmentRequestRule) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *NatRuleAssignmentRequestRule) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetStatus

`func (o *NatRuleAssignmentRequestRule) GetStatus() BriefNatRuleStatus`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *NatRuleAssignmentRequestRule) GetStatusOk() (*BriefNatRuleStatus, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *NatRuleAssignmentRequestRule) SetStatus(v BriefNatRuleStatus)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *NatRuleAssignmentRequestRule) HasStatus() bool`

HasStatus returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


