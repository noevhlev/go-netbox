# PluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequest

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

### NewPluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequest

`func NewPluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequest(key FirewallRuleFromSettingKey, value string, ) *PluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequest`

NewPluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequest instantiates a new PluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequestWithDefaults

`func NewPluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequestWithDefaults() *PluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequest`

NewPluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequestWithDefaults instantiates a new PluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAssignedObjectType

`func (o *PluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequest) GetAssignedObjectType() int32`

GetAssignedObjectType returns the AssignedObjectType field if non-nil, zero value otherwise.

### GetAssignedObjectTypeOk

`func (o *PluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequest) GetAssignedObjectTypeOk() (*int32, bool)`

GetAssignedObjectTypeOk returns a tuple with the AssignedObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectType

`func (o *PluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequest) SetAssignedObjectType(v int32)`

SetAssignedObjectType sets AssignedObjectType field to given value.

### HasAssignedObjectType

`func (o *PluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequest) HasAssignedObjectType() bool`

HasAssignedObjectType returns a boolean if a field has been set.

### SetAssignedObjectTypeNil

`func (o *PluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequest) SetAssignedObjectTypeNil(b bool)`

 SetAssignedObjectTypeNil sets the value for AssignedObjectType to be an explicit nil

### UnsetAssignedObjectType
`func (o *PluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequest) UnsetAssignedObjectType()`

UnsetAssignedObjectType ensures that no value is present for AssignedObjectType, not even an explicit nil
### GetAssignedObjectId

`func (o *PluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequest) GetAssignedObjectId() int64`

GetAssignedObjectId returns the AssignedObjectId field if non-nil, zero value otherwise.

### GetAssignedObjectIdOk

`func (o *PluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequest) GetAssignedObjectIdOk() (*int64, bool)`

GetAssignedObjectIdOk returns a tuple with the AssignedObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectId

`func (o *PluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequest) SetAssignedObjectId(v int64)`

SetAssignedObjectId sets AssignedObjectId field to given value.

### HasAssignedObjectId

`func (o *PluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequest) HasAssignedObjectId() bool`

HasAssignedObjectId returns a boolean if a field has been set.

### SetAssignedObjectIdNil

`func (o *PluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequest) SetAssignedObjectIdNil(b bool)`

 SetAssignedObjectIdNil sets the value for AssignedObjectId to be an explicit nil

### UnsetAssignedObjectId
`func (o *PluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequest) UnsetAssignedObjectId()`

UnsetAssignedObjectId ensures that no value is present for AssignedObjectId, not even an explicit nil
### GetKey

`func (o *PluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequest) GetKey() FirewallRuleFromSettingKey`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *PluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequest) GetKeyOk() (*FirewallRuleFromSettingKey, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *PluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequest) SetKey(v FirewallRuleFromSettingKey)`

SetKey sets Key field to given value.


### GetValue

`func (o *PluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequest) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *PluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequest) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *PluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequest) SetValue(v string)`

SetValue sets Value field to given value.


### GetDescription

`func (o *PluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetComments

`func (o *PluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *PluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *PluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *PluginsNetboxSecurityFirewallFilterRuleFromSettingsCreateRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


