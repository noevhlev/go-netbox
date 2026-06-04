# PluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AssignedObjectType** | Pointer to **NullableInt32** |  | [optional] 
**AssignedObjectId** | Pointer to **NullableInt64** |  | [optional] 
**Key** | [**FirewallRuleThenSettingKey**](FirewallRuleThenSettingKey.md) |  | 
**Value** | **string** |  | 
**Description** | Pointer to **string** |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 

## Methods

### NewPluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequest

`func NewPluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequest(key FirewallRuleThenSettingKey, value string, ) *PluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequest`

NewPluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequest instantiates a new PluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequestWithDefaults

`func NewPluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequestWithDefaults() *PluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequest`

NewPluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequestWithDefaults instantiates a new PluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAssignedObjectType

`func (o *PluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequest) GetAssignedObjectType() int32`

GetAssignedObjectType returns the AssignedObjectType field if non-nil, zero value otherwise.

### GetAssignedObjectTypeOk

`func (o *PluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequest) GetAssignedObjectTypeOk() (*int32, bool)`

GetAssignedObjectTypeOk returns a tuple with the AssignedObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectType

`func (o *PluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequest) SetAssignedObjectType(v int32)`

SetAssignedObjectType sets AssignedObjectType field to given value.

### HasAssignedObjectType

`func (o *PluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequest) HasAssignedObjectType() bool`

HasAssignedObjectType returns a boolean if a field has been set.

### SetAssignedObjectTypeNil

`func (o *PluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequest) SetAssignedObjectTypeNil(b bool)`

 SetAssignedObjectTypeNil sets the value for AssignedObjectType to be an explicit nil

### UnsetAssignedObjectType
`func (o *PluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequest) UnsetAssignedObjectType()`

UnsetAssignedObjectType ensures that no value is present for AssignedObjectType, not even an explicit nil
### GetAssignedObjectId

`func (o *PluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequest) GetAssignedObjectId() int64`

GetAssignedObjectId returns the AssignedObjectId field if non-nil, zero value otherwise.

### GetAssignedObjectIdOk

`func (o *PluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequest) GetAssignedObjectIdOk() (*int64, bool)`

GetAssignedObjectIdOk returns a tuple with the AssignedObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectId

`func (o *PluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequest) SetAssignedObjectId(v int64)`

SetAssignedObjectId sets AssignedObjectId field to given value.

### HasAssignedObjectId

`func (o *PluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequest) HasAssignedObjectId() bool`

HasAssignedObjectId returns a boolean if a field has been set.

### SetAssignedObjectIdNil

`func (o *PluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequest) SetAssignedObjectIdNil(b bool)`

 SetAssignedObjectIdNil sets the value for AssignedObjectId to be an explicit nil

### UnsetAssignedObjectId
`func (o *PluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequest) UnsetAssignedObjectId()`

UnsetAssignedObjectId ensures that no value is present for AssignedObjectId, not even an explicit nil
### GetKey

`func (o *PluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequest) GetKey() FirewallRuleThenSettingKey`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *PluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequest) GetKeyOk() (*FirewallRuleThenSettingKey, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *PluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequest) SetKey(v FirewallRuleThenSettingKey)`

SetKey sets Key field to given value.


### GetValue

`func (o *PluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequest) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *PluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequest) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *PluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequest) SetValue(v string)`

SetValue sets Value field to given value.


### GetDescription

`func (o *PluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetComments

`func (o *PluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *PluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *PluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *PluginsNetboxSecurityFirewallFilterRuleThenSettingsCreateRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


