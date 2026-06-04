# PatchedNatRuleSetAssignmentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Ruleset** | Pointer to [**BriefNatRuleRequestRuleSet**](BriefNatRuleRequestRuleSet.md) |  | [optional] 
**AssignedObjectType** | Pointer to **string** |  | [optional] 
**AssignedObjectId** | Pointer to **int64** |  | [optional] 

## Methods

### NewPatchedNatRuleSetAssignmentRequest

`func NewPatchedNatRuleSetAssignmentRequest() *PatchedNatRuleSetAssignmentRequest`

NewPatchedNatRuleSetAssignmentRequest instantiates a new PatchedNatRuleSetAssignmentRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPatchedNatRuleSetAssignmentRequestWithDefaults

`func NewPatchedNatRuleSetAssignmentRequestWithDefaults() *PatchedNatRuleSetAssignmentRequest`

NewPatchedNatRuleSetAssignmentRequestWithDefaults instantiates a new PatchedNatRuleSetAssignmentRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRuleset

`func (o *PatchedNatRuleSetAssignmentRequest) GetRuleset() BriefNatRuleRequestRuleSet`

GetRuleset returns the Ruleset field if non-nil, zero value otherwise.

### GetRulesetOk

`func (o *PatchedNatRuleSetAssignmentRequest) GetRulesetOk() (*BriefNatRuleRequestRuleSet, bool)`

GetRulesetOk returns a tuple with the Ruleset field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRuleset

`func (o *PatchedNatRuleSetAssignmentRequest) SetRuleset(v BriefNatRuleRequestRuleSet)`

SetRuleset sets Ruleset field to given value.

### HasRuleset

`func (o *PatchedNatRuleSetAssignmentRequest) HasRuleset() bool`

HasRuleset returns a boolean if a field has been set.

### GetAssignedObjectType

`func (o *PatchedNatRuleSetAssignmentRequest) GetAssignedObjectType() string`

GetAssignedObjectType returns the AssignedObjectType field if non-nil, zero value otherwise.

### GetAssignedObjectTypeOk

`func (o *PatchedNatRuleSetAssignmentRequest) GetAssignedObjectTypeOk() (*string, bool)`

GetAssignedObjectTypeOk returns a tuple with the AssignedObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectType

`func (o *PatchedNatRuleSetAssignmentRequest) SetAssignedObjectType(v string)`

SetAssignedObjectType sets AssignedObjectType field to given value.

### HasAssignedObjectType

`func (o *PatchedNatRuleSetAssignmentRequest) HasAssignedObjectType() bool`

HasAssignedObjectType returns a boolean if a field has been set.

### GetAssignedObjectId

`func (o *PatchedNatRuleSetAssignmentRequest) GetAssignedObjectId() int64`

GetAssignedObjectId returns the AssignedObjectId field if non-nil, zero value otherwise.

### GetAssignedObjectIdOk

`func (o *PatchedNatRuleSetAssignmentRequest) GetAssignedObjectIdOk() (*int64, bool)`

GetAssignedObjectIdOk returns a tuple with the AssignedObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectId

`func (o *PatchedNatRuleSetAssignmentRequest) SetAssignedObjectId(v int64)`

SetAssignedObjectId sets AssignedObjectId field to given value.

### HasAssignedObjectId

`func (o *PatchedNatRuleSetAssignmentRequest) HasAssignedObjectId() bool`

HasAssignedObjectId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


