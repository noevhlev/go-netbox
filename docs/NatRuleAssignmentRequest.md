# NatRuleAssignmentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Rule** | [**NatRuleAssignmentRequestRule**](NatRuleAssignmentRequestRule.md) |  | 
**AssignedObjectType** | **string** |  | 
**AssignedObjectId** | Pointer to **NullableInt64** |  | [optional] 

## Methods

### NewNatRuleAssignmentRequest

`func NewNatRuleAssignmentRequest(rule NatRuleAssignmentRequestRule, assignedObjectType string, ) *NatRuleAssignmentRequest`

NewNatRuleAssignmentRequest instantiates a new NatRuleAssignmentRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNatRuleAssignmentRequestWithDefaults

`func NewNatRuleAssignmentRequestWithDefaults() *NatRuleAssignmentRequest`

NewNatRuleAssignmentRequestWithDefaults instantiates a new NatRuleAssignmentRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRule

`func (o *NatRuleAssignmentRequest) GetRule() NatRuleAssignmentRequestRule`

GetRule returns the Rule field if non-nil, zero value otherwise.

### GetRuleOk

`func (o *NatRuleAssignmentRequest) GetRuleOk() (*NatRuleAssignmentRequestRule, bool)`

GetRuleOk returns a tuple with the Rule field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRule

`func (o *NatRuleAssignmentRequest) SetRule(v NatRuleAssignmentRequestRule)`

SetRule sets Rule field to given value.


### GetAssignedObjectType

`func (o *NatRuleAssignmentRequest) GetAssignedObjectType() string`

GetAssignedObjectType returns the AssignedObjectType field if non-nil, zero value otherwise.

### GetAssignedObjectTypeOk

`func (o *NatRuleAssignmentRequest) GetAssignedObjectTypeOk() (*string, bool)`

GetAssignedObjectTypeOk returns a tuple with the AssignedObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectType

`func (o *NatRuleAssignmentRequest) SetAssignedObjectType(v string)`

SetAssignedObjectType sets AssignedObjectType field to given value.


### GetAssignedObjectId

`func (o *NatRuleAssignmentRequest) GetAssignedObjectId() int64`

GetAssignedObjectId returns the AssignedObjectId field if non-nil, zero value otherwise.

### GetAssignedObjectIdOk

`func (o *NatRuleAssignmentRequest) GetAssignedObjectIdOk() (*int64, bool)`

GetAssignedObjectIdOk returns a tuple with the AssignedObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectId

`func (o *NatRuleAssignmentRequest) SetAssignedObjectId(v int64)`

SetAssignedObjectId sets AssignedObjectId field to given value.

### HasAssignedObjectId

`func (o *NatRuleAssignmentRequest) HasAssignedObjectId() bool`

HasAssignedObjectId returns a boolean if a field has been set.

### SetAssignedObjectIdNil

`func (o *NatRuleAssignmentRequest) SetAssignedObjectIdNil(b bool)`

 SetAssignedObjectIdNil sets the value for AssignedObjectId to be an explicit nil

### UnsetAssignedObjectId
`func (o *NatRuleAssignmentRequest) UnsetAssignedObjectId()`

UnsetAssignedObjectId ensures that no value is present for AssignedObjectId, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


