# FirewallRuleFromSettingRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AssignedObjectType** | Pointer to **NullableInt32** |  | [optional] 
**AssignedObjectId** | Pointer to **NullableInt64** |  | [optional] 
**Key** | [**FirewallRuleFromSettingKey**](FirewallRuleFromSettingKey.md) |  | 
**Value** | **string** |  | 
**Description** | Pointer to **string** |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 

## Methods

### NewFirewallRuleFromSettingRequest

`func NewFirewallRuleFromSettingRequest(key FirewallRuleFromSettingKey, value string, ) *FirewallRuleFromSettingRequest`

NewFirewallRuleFromSettingRequest instantiates a new FirewallRuleFromSettingRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFirewallRuleFromSettingRequestWithDefaults

`func NewFirewallRuleFromSettingRequestWithDefaults() *FirewallRuleFromSettingRequest`

NewFirewallRuleFromSettingRequestWithDefaults instantiates a new FirewallRuleFromSettingRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAssignedObjectType

`func (o *FirewallRuleFromSettingRequest) GetAssignedObjectType() int32`

GetAssignedObjectType returns the AssignedObjectType field if non-nil, zero value otherwise.

### GetAssignedObjectTypeOk

`func (o *FirewallRuleFromSettingRequest) GetAssignedObjectTypeOk() (*int32, bool)`

GetAssignedObjectTypeOk returns a tuple with the AssignedObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectType

`func (o *FirewallRuleFromSettingRequest) SetAssignedObjectType(v int32)`

SetAssignedObjectType sets AssignedObjectType field to given value.

### HasAssignedObjectType

`func (o *FirewallRuleFromSettingRequest) HasAssignedObjectType() bool`

HasAssignedObjectType returns a boolean if a field has been set.

### SetAssignedObjectTypeNil

`func (o *FirewallRuleFromSettingRequest) SetAssignedObjectTypeNil(b bool)`

 SetAssignedObjectTypeNil sets the value for AssignedObjectType to be an explicit nil

### UnsetAssignedObjectType
`func (o *FirewallRuleFromSettingRequest) UnsetAssignedObjectType()`

UnsetAssignedObjectType ensures that no value is present for AssignedObjectType, not even an explicit nil
### GetAssignedObjectId

`func (o *FirewallRuleFromSettingRequest) GetAssignedObjectId() int64`

GetAssignedObjectId returns the AssignedObjectId field if non-nil, zero value otherwise.

### GetAssignedObjectIdOk

`func (o *FirewallRuleFromSettingRequest) GetAssignedObjectIdOk() (*int64, bool)`

GetAssignedObjectIdOk returns a tuple with the AssignedObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectId

`func (o *FirewallRuleFromSettingRequest) SetAssignedObjectId(v int64)`

SetAssignedObjectId sets AssignedObjectId field to given value.

### HasAssignedObjectId

`func (o *FirewallRuleFromSettingRequest) HasAssignedObjectId() bool`

HasAssignedObjectId returns a boolean if a field has been set.

### SetAssignedObjectIdNil

`func (o *FirewallRuleFromSettingRequest) SetAssignedObjectIdNil(b bool)`

 SetAssignedObjectIdNil sets the value for AssignedObjectId to be an explicit nil

### UnsetAssignedObjectId
`func (o *FirewallRuleFromSettingRequest) UnsetAssignedObjectId()`

UnsetAssignedObjectId ensures that no value is present for AssignedObjectId, not even an explicit nil
### GetKey

`func (o *FirewallRuleFromSettingRequest) GetKey() FirewallRuleFromSettingKey`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *FirewallRuleFromSettingRequest) GetKeyOk() (*FirewallRuleFromSettingKey, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *FirewallRuleFromSettingRequest) SetKey(v FirewallRuleFromSettingKey)`

SetKey sets Key field to given value.


### GetValue

`func (o *FirewallRuleFromSettingRequest) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *FirewallRuleFromSettingRequest) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *FirewallRuleFromSettingRequest) SetValue(v string)`

SetValue sets Value field to given value.


### GetDescription

`func (o *FirewallRuleFromSettingRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *FirewallRuleFromSettingRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *FirewallRuleFromSettingRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *FirewallRuleFromSettingRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetComments

`func (o *FirewallRuleFromSettingRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *FirewallRuleFromSettingRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *FirewallRuleFromSettingRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *FirewallRuleFromSettingRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


