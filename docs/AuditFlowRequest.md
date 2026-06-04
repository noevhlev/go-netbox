# AuditFlowRequest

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
**CustomFields** | Pointer to **map[string]interface{}** |  | [optional] 
**Enabled** | Pointer to **bool** |  | [optional] 

## Methods

### NewAuditFlowRequest

`func NewAuditFlowRequest(name string, objectType string, ) *AuditFlowRequest`

NewAuditFlowRequest instantiates a new AuditFlowRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAuditFlowRequestWithDefaults

`func NewAuditFlowRequestWithDefaults() *AuditFlowRequest`

NewAuditFlowRequestWithDefaults instantiates a new AuditFlowRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *AuditFlowRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *AuditFlowRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *AuditFlowRequest) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *AuditFlowRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *AuditFlowRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *AuditFlowRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *AuditFlowRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetObjectType

`func (o *AuditFlowRequest) GetObjectType() string`

GetObjectType returns the ObjectType field if non-nil, zero value otherwise.

### GetObjectTypeOk

`func (o *AuditFlowRequest) GetObjectTypeOk() (*string, bool)`

GetObjectTypeOk returns a tuple with the ObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectType

`func (o *AuditFlowRequest) SetObjectType(v string)`

SetObjectType sets ObjectType field to given value.


### GetObjectFilter

`func (o *AuditFlowRequest) GetObjectFilter() interface{}`

GetObjectFilter returns the ObjectFilter field if non-nil, zero value otherwise.

### GetObjectFilterOk

`func (o *AuditFlowRequest) GetObjectFilterOk() (*interface{}, bool)`

GetObjectFilterOk returns a tuple with the ObjectFilter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectFilter

`func (o *AuditFlowRequest) SetObjectFilter(v interface{})`

SetObjectFilter sets ObjectFilter field to given value.

### HasObjectFilter

`func (o *AuditFlowRequest) HasObjectFilter() bool`

HasObjectFilter returns a boolean if a field has been set.

### SetObjectFilterNil

`func (o *AuditFlowRequest) SetObjectFilterNil(b bool)`

 SetObjectFilterNil sets the value for ObjectFilter to be an explicit nil

### UnsetObjectFilter
`func (o *AuditFlowRequest) UnsetObjectFilter()`

UnsetObjectFilter ensures that no value is present for ObjectFilter, not even an explicit nil
### GetOwner

`func (o *AuditFlowRequest) GetOwner() ASNRangeRequestOwner`

GetOwner returns the Owner field if non-nil, zero value otherwise.

### GetOwnerOk

`func (o *AuditFlowRequest) GetOwnerOk() (*ASNRangeRequestOwner, bool)`

GetOwnerOk returns a tuple with the Owner field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwner

`func (o *AuditFlowRequest) SetOwner(v ASNRangeRequestOwner)`

SetOwner sets Owner field to given value.

### HasOwner

`func (o *AuditFlowRequest) HasOwner() bool`

HasOwner returns a boolean if a field has been set.

### SetOwnerNil

`func (o *AuditFlowRequest) SetOwnerNil(b bool)`

 SetOwnerNil sets the value for Owner to be an explicit nil

### UnsetOwner
`func (o *AuditFlowRequest) UnsetOwner()`

UnsetOwner ensures that no value is present for Owner, not even an explicit nil
### GetComments

`func (o *AuditFlowRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *AuditFlowRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *AuditFlowRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *AuditFlowRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *AuditFlowRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *AuditFlowRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *AuditFlowRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *AuditFlowRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *AuditFlowRequest) GetCustomFields() map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *AuditFlowRequest) GetCustomFieldsOk() (*map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *AuditFlowRequest) SetCustomFields(v map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *AuditFlowRequest) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.

### GetEnabled

`func (o *AuditFlowRequest) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *AuditFlowRequest) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *AuditFlowRequest) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.

### HasEnabled

`func (o *AuditFlowRequest) HasEnabled() bool`

HasEnabled returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


