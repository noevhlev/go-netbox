# FirewallRuleFromSetting

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Url** | **string** |  | [readonly] 
**Id** | **int32** |  | [readonly] 
**Display** | **string** |  | [readonly] 
**AssignedObjectType** | Pointer to **NullableInt32** |  | [optional] 
**AssignedObjectId** | Pointer to **NullableInt64** |  | [optional] 
**AssignedObject** | Pointer to **interface{}** |  | [optional] [readonly] 
**Key** | [**FirewallRuleFromSettingKey**](FirewallRuleFromSettingKey.md) |  | 
**Value** | **string** |  | 
**Description** | Pointer to **string** |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 

## Methods

### NewFirewallRuleFromSetting

`func NewFirewallRuleFromSetting(url string, id int32, display string, key FirewallRuleFromSettingKey, value string, ) *FirewallRuleFromSetting`

NewFirewallRuleFromSetting instantiates a new FirewallRuleFromSetting object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFirewallRuleFromSettingWithDefaults

`func NewFirewallRuleFromSettingWithDefaults() *FirewallRuleFromSetting`

NewFirewallRuleFromSettingWithDefaults instantiates a new FirewallRuleFromSetting object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetUrl

`func (o *FirewallRuleFromSetting) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *FirewallRuleFromSetting) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *FirewallRuleFromSetting) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetId

`func (o *FirewallRuleFromSetting) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *FirewallRuleFromSetting) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *FirewallRuleFromSetting) SetId(v int32)`

SetId sets Id field to given value.


### GetDisplay

`func (o *FirewallRuleFromSetting) GetDisplay() string`

GetDisplay returns the Display field if non-nil, zero value otherwise.

### GetDisplayOk

`func (o *FirewallRuleFromSetting) GetDisplayOk() (*string, bool)`

GetDisplayOk returns a tuple with the Display field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplay

`func (o *FirewallRuleFromSetting) SetDisplay(v string)`

SetDisplay sets Display field to given value.


### GetAssignedObjectType

`func (o *FirewallRuleFromSetting) GetAssignedObjectType() int32`

GetAssignedObjectType returns the AssignedObjectType field if non-nil, zero value otherwise.

### GetAssignedObjectTypeOk

`func (o *FirewallRuleFromSetting) GetAssignedObjectTypeOk() (*int32, bool)`

GetAssignedObjectTypeOk returns a tuple with the AssignedObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectType

`func (o *FirewallRuleFromSetting) SetAssignedObjectType(v int32)`

SetAssignedObjectType sets AssignedObjectType field to given value.

### HasAssignedObjectType

`func (o *FirewallRuleFromSetting) HasAssignedObjectType() bool`

HasAssignedObjectType returns a boolean if a field has been set.

### SetAssignedObjectTypeNil

`func (o *FirewallRuleFromSetting) SetAssignedObjectTypeNil(b bool)`

 SetAssignedObjectTypeNil sets the value for AssignedObjectType to be an explicit nil

### UnsetAssignedObjectType
`func (o *FirewallRuleFromSetting) UnsetAssignedObjectType()`

UnsetAssignedObjectType ensures that no value is present for AssignedObjectType, not even an explicit nil
### GetAssignedObjectId

`func (o *FirewallRuleFromSetting) GetAssignedObjectId() int64`

GetAssignedObjectId returns the AssignedObjectId field if non-nil, zero value otherwise.

### GetAssignedObjectIdOk

`func (o *FirewallRuleFromSetting) GetAssignedObjectIdOk() (*int64, bool)`

GetAssignedObjectIdOk returns a tuple with the AssignedObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectId

`func (o *FirewallRuleFromSetting) SetAssignedObjectId(v int64)`

SetAssignedObjectId sets AssignedObjectId field to given value.

### HasAssignedObjectId

`func (o *FirewallRuleFromSetting) HasAssignedObjectId() bool`

HasAssignedObjectId returns a boolean if a field has been set.

### SetAssignedObjectIdNil

`func (o *FirewallRuleFromSetting) SetAssignedObjectIdNil(b bool)`

 SetAssignedObjectIdNil sets the value for AssignedObjectId to be an explicit nil

### UnsetAssignedObjectId
`func (o *FirewallRuleFromSetting) UnsetAssignedObjectId()`

UnsetAssignedObjectId ensures that no value is present for AssignedObjectId, not even an explicit nil
### GetAssignedObject

`func (o *FirewallRuleFromSetting) GetAssignedObject() interface{}`

GetAssignedObject returns the AssignedObject field if non-nil, zero value otherwise.

### GetAssignedObjectOk

`func (o *FirewallRuleFromSetting) GetAssignedObjectOk() (*interface{}, bool)`

GetAssignedObjectOk returns a tuple with the AssignedObject field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObject

`func (o *FirewallRuleFromSetting) SetAssignedObject(v interface{})`

SetAssignedObject sets AssignedObject field to given value.

### HasAssignedObject

`func (o *FirewallRuleFromSetting) HasAssignedObject() bool`

HasAssignedObject returns a boolean if a field has been set.

### SetAssignedObjectNil

`func (o *FirewallRuleFromSetting) SetAssignedObjectNil(b bool)`

 SetAssignedObjectNil sets the value for AssignedObject to be an explicit nil

### UnsetAssignedObject
`func (o *FirewallRuleFromSetting) UnsetAssignedObject()`

UnsetAssignedObject ensures that no value is present for AssignedObject, not even an explicit nil
### GetKey

`func (o *FirewallRuleFromSetting) GetKey() FirewallRuleFromSettingKey`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *FirewallRuleFromSetting) GetKeyOk() (*FirewallRuleFromSettingKey, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *FirewallRuleFromSetting) SetKey(v FirewallRuleFromSettingKey)`

SetKey sets Key field to given value.


### GetValue

`func (o *FirewallRuleFromSetting) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *FirewallRuleFromSetting) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *FirewallRuleFromSetting) SetValue(v string)`

SetValue sets Value field to given value.


### GetDescription

`func (o *FirewallRuleFromSetting) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *FirewallRuleFromSetting) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *FirewallRuleFromSetting) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *FirewallRuleFromSetting) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetComments

`func (o *FirewallRuleFromSetting) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *FirewallRuleFromSetting) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *FirewallRuleFromSetting) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *FirewallRuleFromSetting) HasComments() bool`

HasComments returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


