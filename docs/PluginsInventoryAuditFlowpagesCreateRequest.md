# PluginsInventoryAuditFlowpagesCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**Description** | Pointer to **string** |  | [optional] 
**ObjectType** | **string** |  | 
**ObjectFilter** | Pointer to **interface{}** |  | [optional] 
**Owner** | Pointer to [**NullableASNRangeRequestOwner**](ASNRangeRequestOwner.md) |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to [**[]NestedTagRequest**](NestedTagRequest.md) |  | [optional] 
**CustomFields** | Pointer to **map[string]map[string]interface{}** |  | [optional] 

## Methods

### NewPluginsInventoryAuditFlowpagesCreateRequest

`func NewPluginsInventoryAuditFlowpagesCreateRequest(name string, objectType string, ) *PluginsInventoryAuditFlowpagesCreateRequest`

NewPluginsInventoryAuditFlowpagesCreateRequest instantiates a new PluginsInventoryAuditFlowpagesCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPluginsInventoryAuditFlowpagesCreateRequestWithDefaults

`func NewPluginsInventoryAuditFlowpagesCreateRequestWithDefaults() *PluginsInventoryAuditFlowpagesCreateRequest`

NewPluginsInventoryAuditFlowpagesCreateRequestWithDefaults instantiates a new PluginsInventoryAuditFlowpagesCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *PluginsInventoryAuditFlowpagesCreateRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PluginsInventoryAuditFlowpagesCreateRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PluginsInventoryAuditFlowpagesCreateRequest) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *PluginsInventoryAuditFlowpagesCreateRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PluginsInventoryAuditFlowpagesCreateRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PluginsInventoryAuditFlowpagesCreateRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PluginsInventoryAuditFlowpagesCreateRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetObjectType

`func (o *PluginsInventoryAuditFlowpagesCreateRequest) GetObjectType() string`

GetObjectType returns the ObjectType field if non-nil, zero value otherwise.

### GetObjectTypeOk

`func (o *PluginsInventoryAuditFlowpagesCreateRequest) GetObjectTypeOk() (*string, bool)`

GetObjectTypeOk returns a tuple with the ObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectType

`func (o *PluginsInventoryAuditFlowpagesCreateRequest) SetObjectType(v string)`

SetObjectType sets ObjectType field to given value.


### GetObjectFilter

`func (o *PluginsInventoryAuditFlowpagesCreateRequest) GetObjectFilter() interface{}`

GetObjectFilter returns the ObjectFilter field if non-nil, zero value otherwise.

### GetObjectFilterOk

`func (o *PluginsInventoryAuditFlowpagesCreateRequest) GetObjectFilterOk() (*interface{}, bool)`

GetObjectFilterOk returns a tuple with the ObjectFilter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectFilter

`func (o *PluginsInventoryAuditFlowpagesCreateRequest) SetObjectFilter(v interface{})`

SetObjectFilter sets ObjectFilter field to given value.

### HasObjectFilter

`func (o *PluginsInventoryAuditFlowpagesCreateRequest) HasObjectFilter() bool`

HasObjectFilter returns a boolean if a field has been set.

### SetObjectFilterNil

`func (o *PluginsInventoryAuditFlowpagesCreateRequest) SetObjectFilterNil(b bool)`

 SetObjectFilterNil sets the value for ObjectFilter to be an explicit nil

### UnsetObjectFilter
`func (o *PluginsInventoryAuditFlowpagesCreateRequest) UnsetObjectFilter()`

UnsetObjectFilter ensures that no value is present for ObjectFilter, not even an explicit nil
### GetOwner

`func (o *PluginsInventoryAuditFlowpagesCreateRequest) GetOwner() ASNRangeRequestOwner`

GetOwner returns the Owner field if non-nil, zero value otherwise.

### GetOwnerOk

`func (o *PluginsInventoryAuditFlowpagesCreateRequest) GetOwnerOk() (*ASNRangeRequestOwner, bool)`

GetOwnerOk returns a tuple with the Owner field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwner

`func (o *PluginsInventoryAuditFlowpagesCreateRequest) SetOwner(v ASNRangeRequestOwner)`

SetOwner sets Owner field to given value.

### HasOwner

`func (o *PluginsInventoryAuditFlowpagesCreateRequest) HasOwner() bool`

HasOwner returns a boolean if a field has been set.

### SetOwnerNil

`func (o *PluginsInventoryAuditFlowpagesCreateRequest) SetOwnerNil(b bool)`

 SetOwnerNil sets the value for Owner to be an explicit nil

### UnsetOwner
`func (o *PluginsInventoryAuditFlowpagesCreateRequest) UnsetOwner()`

UnsetOwner ensures that no value is present for Owner, not even an explicit nil
### GetComments

`func (o *PluginsInventoryAuditFlowpagesCreateRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *PluginsInventoryAuditFlowpagesCreateRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *PluginsInventoryAuditFlowpagesCreateRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *PluginsInventoryAuditFlowpagesCreateRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *PluginsInventoryAuditFlowpagesCreateRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *PluginsInventoryAuditFlowpagesCreateRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *PluginsInventoryAuditFlowpagesCreateRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *PluginsInventoryAuditFlowpagesCreateRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *PluginsInventoryAuditFlowpagesCreateRequest) GetCustomFields() map[string]map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *PluginsInventoryAuditFlowpagesCreateRequest) GetCustomFieldsOk() (*map[string]map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *PluginsInventoryAuditFlowpagesCreateRequest) SetCustomFields(v map[string]map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *PluginsInventoryAuditFlowpagesCreateRequest) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


