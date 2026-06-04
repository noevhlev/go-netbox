# PluginsNetboxSecurityNatRuleAssignmentsCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Rule** | [**NatRuleAssignmentRequestRule**](NatRuleAssignmentRequestRule.md) |  | 
**AssignedObjectType** | **string** |  | 
**AssignedObjectId** | Pointer to **NullableInt64** |  | [optional] 

## Methods

### NewPluginsNetboxSecurityNatRuleAssignmentsCreateRequest

`func NewPluginsNetboxSecurityNatRuleAssignmentsCreateRequest(rule NatRuleAssignmentRequestRule, assignedObjectType string, ) *PluginsNetboxSecurityNatRuleAssignmentsCreateRequest`

NewPluginsNetboxSecurityNatRuleAssignmentsCreateRequest instantiates a new PluginsNetboxSecurityNatRuleAssignmentsCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPluginsNetboxSecurityNatRuleAssignmentsCreateRequestWithDefaults

`func NewPluginsNetboxSecurityNatRuleAssignmentsCreateRequestWithDefaults() *PluginsNetboxSecurityNatRuleAssignmentsCreateRequest`

NewPluginsNetboxSecurityNatRuleAssignmentsCreateRequestWithDefaults instantiates a new PluginsNetboxSecurityNatRuleAssignmentsCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRule

`func (o *PluginsNetboxSecurityNatRuleAssignmentsCreateRequest) GetRule() NatRuleAssignmentRequestRule`

GetRule returns the Rule field if non-nil, zero value otherwise.

### GetRuleOk

`func (o *PluginsNetboxSecurityNatRuleAssignmentsCreateRequest) GetRuleOk() (*NatRuleAssignmentRequestRule, bool)`

GetRuleOk returns a tuple with the Rule field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRule

`func (o *PluginsNetboxSecurityNatRuleAssignmentsCreateRequest) SetRule(v NatRuleAssignmentRequestRule)`

SetRule sets Rule field to given value.


### GetAssignedObjectType

`func (o *PluginsNetboxSecurityNatRuleAssignmentsCreateRequest) GetAssignedObjectType() string`

GetAssignedObjectType returns the AssignedObjectType field if non-nil, zero value otherwise.

### GetAssignedObjectTypeOk

`func (o *PluginsNetboxSecurityNatRuleAssignmentsCreateRequest) GetAssignedObjectTypeOk() (*string, bool)`

GetAssignedObjectTypeOk returns a tuple with the AssignedObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectType

`func (o *PluginsNetboxSecurityNatRuleAssignmentsCreateRequest) SetAssignedObjectType(v string)`

SetAssignedObjectType sets AssignedObjectType field to given value.


### GetAssignedObjectId

`func (o *PluginsNetboxSecurityNatRuleAssignmentsCreateRequest) GetAssignedObjectId() int64`

GetAssignedObjectId returns the AssignedObjectId field if non-nil, zero value otherwise.

### GetAssignedObjectIdOk

`func (o *PluginsNetboxSecurityNatRuleAssignmentsCreateRequest) GetAssignedObjectIdOk() (*int64, bool)`

GetAssignedObjectIdOk returns a tuple with the AssignedObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectId

`func (o *PluginsNetboxSecurityNatRuleAssignmentsCreateRequest) SetAssignedObjectId(v int64)`

SetAssignedObjectId sets AssignedObjectId field to given value.

### HasAssignedObjectId

`func (o *PluginsNetboxSecurityNatRuleAssignmentsCreateRequest) HasAssignedObjectId() bool`

HasAssignedObjectId returns a boolean if a field has been set.

### SetAssignedObjectIdNil

`func (o *PluginsNetboxSecurityNatRuleAssignmentsCreateRequest) SetAssignedObjectIdNil(b bool)`

 SetAssignedObjectIdNil sets the value for AssignedObjectId to be an explicit nil

### UnsetAssignedObjectId
`func (o *PluginsNetboxSecurityNatRuleAssignmentsCreateRequest) UnsetAssignedObjectId()`

UnsetAssignedObjectId ensures that no value is present for AssignedObjectId, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


