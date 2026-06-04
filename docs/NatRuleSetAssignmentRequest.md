# NatRuleSetAssignmentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Ruleset** | [**BriefNatRuleRequestRuleSet**](BriefNatRuleRequestRuleSet.md) |  | 
**AssignedObjectType** | **string** |  | 
**AssignedObjectId** | **int64** |  | 

## Methods

### NewNatRuleSetAssignmentRequest

`func NewNatRuleSetAssignmentRequest(ruleset BriefNatRuleRequestRuleSet, assignedObjectType string, assignedObjectId int64, ) *NatRuleSetAssignmentRequest`

NewNatRuleSetAssignmentRequest instantiates a new NatRuleSetAssignmentRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNatRuleSetAssignmentRequestWithDefaults

`func NewNatRuleSetAssignmentRequestWithDefaults() *NatRuleSetAssignmentRequest`

NewNatRuleSetAssignmentRequestWithDefaults instantiates a new NatRuleSetAssignmentRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRuleset

`func (o *NatRuleSetAssignmentRequest) GetRuleset() BriefNatRuleRequestRuleSet`

GetRuleset returns the Ruleset field if non-nil, zero value otherwise.

### GetRulesetOk

`func (o *NatRuleSetAssignmentRequest) GetRulesetOk() (*BriefNatRuleRequestRuleSet, bool)`

GetRulesetOk returns a tuple with the Ruleset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRuleset

`func (o *NatRuleSetAssignmentRequest) SetRuleset(v BriefNatRuleRequestRuleSet)`

SetRuleset sets Ruleset field to given value.


### GetAssignedObjectType

`func (o *NatRuleSetAssignmentRequest) GetAssignedObjectType() string`

GetAssignedObjectType returns the AssignedObjectType field if non-nil, zero value otherwise.

### GetAssignedObjectTypeOk

`func (o *NatRuleSetAssignmentRequest) GetAssignedObjectTypeOk() (*string, bool)`

GetAssignedObjectTypeOk returns a tuple with the AssignedObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectType

`func (o *NatRuleSetAssignmentRequest) SetAssignedObjectType(v string)`

SetAssignedObjectType sets AssignedObjectType field to given value.


### GetAssignedObjectId

`func (o *NatRuleSetAssignmentRequest) GetAssignedObjectId() int64`

GetAssignedObjectId returns the AssignedObjectId field if non-nil, zero value otherwise.

### GetAssignedObjectIdOk

`func (o *NatRuleSetAssignmentRequest) GetAssignedObjectIdOk() (*int64, bool)`

GetAssignedObjectIdOk returns a tuple with the AssignedObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectId

`func (o *NatRuleSetAssignmentRequest) SetAssignedObjectId(v int64)`

SetAssignedObjectId sets AssignedObjectId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


