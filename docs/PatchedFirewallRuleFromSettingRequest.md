# PatchedFirewallRuleFromSettingRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AssignedObjectType** | Pointer to **NullableInt32** |  | [optional] 
**AssignedObjectId** | Pointer to **NullableInt64** |  | [optional] 
**Key** | Pointer to [**FirewallRuleFromSettingKey**](FirewallRuleFromSettingKey.md) |  | [optional] 
**Value** | Pointer to **string** |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 

## Methods

### NewPatchedFirewallRuleFromSettingRequest

`func NewPatchedFirewallRuleFromSettingRequest() *PatchedFirewallRuleFromSettingRequest`

NewPatchedFirewallRuleFromSettingRequest instantiates a new PatchedFirewallRuleFromSettingRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPatchedFirewallRuleFromSettingRequestWithDefaults

`func NewPatchedFirewallRuleFromSettingRequestWithDefaults() *PatchedFirewallRuleFromSettingRequest`

NewPatchedFirewallRuleFromSettingRequestWithDefaults instantiates a new PatchedFirewallRuleFromSettingRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAssignedObjectType

`func (o *PatchedFirewallRuleFromSettingRequest) GetAssignedObjectType() int32`

GetAssignedObjectType returns the AssignedObjectType field if non-nil, zero value otherwise.

### GetAssignedObjectTypeOk

`func (o *PatchedFirewallRuleFromSettingRequest) GetAssignedObjectTypeOk() (*int32, bool)`

GetAssignedObjectTypeOk returns a tuple with the AssignedObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectType

`func (o *PatchedFirewallRuleFromSettingRequest) SetAssignedObjectType(v int32)`

SetAssignedObjectType sets AssignedObjectType field to given value.

### HasAssignedObjectType

`func (o *PatchedFirewallRuleFromSettingRequest) HasAssignedObjectType() bool`

HasAssignedObjectType returns a boolean if a field has been set.

### SetAssignedObjectTypeNil

`func (o *PatchedFirewallRuleFromSettingRequest) SetAssignedObjectTypeNil(b bool)`

 SetAssignedObjectTypeNil sets the value for AssignedObjectType to be an explicit nil

### UnsetAssignedObjectType
`func (o *PatchedFirewallRuleFromSettingRequest) UnsetAssignedObjectType()`

UnsetAssignedObjectType ensures that no value is present for AssignedObjectType, not even an explicit nil
### GetAssignedObjectId

`func (o *PatchedFirewallRuleFromSettingRequest) GetAssignedObjectId() int64`

GetAssignedObjectId returns the AssignedObjectId field if non-nil, zero value otherwise.

### GetAssignedObjectIdOk

`func (o *PatchedFirewallRuleFromSettingRequest) GetAssignedObjectIdOk() (*int64, bool)`

GetAssignedObjectIdOk returns a tuple with the AssignedObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectId

`func (o *PatchedFirewallRuleFromSettingRequest) SetAssignedObjectId(v int64)`

SetAssignedObjectId sets AssignedObjectId field to given value.

### HasAssignedObjectId

`func (o *PatchedFirewallRuleFromSettingRequest) HasAssignedObjectId() bool`

HasAssignedObjectId returns a boolean if a field has been set.

### SetAssignedObjectIdNil

`func (o *PatchedFirewallRuleFromSettingRequest) SetAssignedObjectIdNil(b bool)`

 SetAssignedObjectIdNil sets the value for AssignedObjectId to be an explicit nil

### UnsetAssignedObjectId
`func (o *PatchedFirewallRuleFromSettingRequest) UnsetAssignedObjectId()`

UnsetAssignedObjectId ensures that no value is present for AssignedObjectId, not even an explicit nil
### GetKey

`func (o *PatchedFirewallRuleFromSettingRequest) GetKey() FirewallRuleFromSettingKey`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *PatchedFirewallRuleFromSettingRequest) GetKeyOk() (*FirewallRuleFromSettingKey, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *PatchedFirewallRuleFromSettingRequest) SetKey(v FirewallRuleFromSettingKey)`

SetKey sets Key field to given value.

### HasKey

`func (o *PatchedFirewallRuleFromSettingRequest) HasKey() bool`

HasKey returns a boolean if a field has been set.

### GetValue

`func (o *PatchedFirewallRuleFromSettingRequest) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *PatchedFirewallRuleFromSettingRequest) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *PatchedFirewallRuleFromSettingRequest) SetValue(v string)`

SetValue sets Value field to given value.

### HasValue

`func (o *PatchedFirewallRuleFromSettingRequest) HasValue() bool`

HasValue returns a boolean if a field has been set.

### GetDescription

`func (o *PatchedFirewallRuleFromSettingRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PatchedFirewallRuleFromSettingRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PatchedFirewallRuleFromSettingRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PatchedFirewallRuleFromSettingRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetComments

`func (o *PatchedFirewallRuleFromSettingRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *PatchedFirewallRuleFromSettingRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *PatchedFirewallRuleFromSettingRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *PatchedFirewallRuleFromSettingRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


