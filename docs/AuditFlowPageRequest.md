# AuditFlowPageRequest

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

## Methods

### NewAuditFlowPageRequest

`func NewAuditFlowPageRequest(name string, objectType string, ) *AuditFlowPageRequest`

NewAuditFlowPageRequest instantiates a new AuditFlowPageRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAuditFlowPageRequestWithDefaults

`func NewAuditFlowPageRequestWithDefaults() *AuditFlowPageRequest`

NewAuditFlowPageRequestWithDefaults instantiates a new AuditFlowPageRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *AuditFlowPageRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *AuditFlowPageRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *AuditFlowPageRequest) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *AuditFlowPageRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *AuditFlowPageRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *AuditFlowPageRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *AuditFlowPageRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetObjectType

`func (o *AuditFlowPageRequest) GetObjectType() string`

GetObjectType returns the ObjectType field if non-nil, zero value otherwise.

### GetObjectTypeOk

`func (o *AuditFlowPageRequest) GetObjectTypeOk() (*string, bool)`

GetObjectTypeOk returns a tuple with the ObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectType

`func (o *AuditFlowPageRequest) SetObjectType(v string)`

SetObjectType sets ObjectType field to given value.


### GetObjectFilter

`func (o *AuditFlowPageRequest) GetObjectFilter() interface{}`

GetObjectFilter returns the ObjectFilter field if non-nil, zero value otherwise.

### GetObjectFilterOk

`func (o *AuditFlowPageRequest) GetObjectFilterOk() (*interface{}, bool)`

GetObjectFilterOk returns a tuple with the ObjectFilter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectFilter

`func (o *AuditFlowPageRequest) SetObjectFilter(v interface{})`

SetObjectFilter sets ObjectFilter field to given value.

### HasObjectFilter

`func (o *AuditFlowPageRequest) HasObjectFilter() bool`

HasObjectFilter returns a boolean if a field has been set.

### SetObjectFilterNil

`func (o *AuditFlowPageRequest) SetObjectFilterNil(b bool)`

 SetObjectFilterNil sets the value for ObjectFilter to be an explicit nil

### UnsetObjectFilter
`func (o *AuditFlowPageRequest) UnsetObjectFilter()`

UnsetObjectFilter ensures that no value is present for ObjectFilter, not even an explicit nil
### GetOwner

`func (o *AuditFlowPageRequest) GetOwner() ASNRangeRequestOwner`

GetOwner returns the Owner field if non-nil, zero value otherwise.

### GetOwnerOk

`func (o *AuditFlowPageRequest) GetOwnerOk() (*ASNRangeRequestOwner, bool)`

GetOwnerOk returns a tuple with the Owner field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwner

`func (o *AuditFlowPageRequest) SetOwner(v ASNRangeRequestOwner)`

SetOwner sets Owner field to given value.

### HasOwner

`func (o *AuditFlowPageRequest) HasOwner() bool`

HasOwner returns a boolean if a field has been set.

### SetOwnerNil

`func (o *AuditFlowPageRequest) SetOwnerNil(b bool)`

 SetOwnerNil sets the value for Owner to be an explicit nil

### UnsetOwner
`func (o *AuditFlowPageRequest) UnsetOwner()`

UnsetOwner ensures that no value is present for Owner, not even an explicit nil
### GetComments

`func (o *AuditFlowPageRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *AuditFlowPageRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *AuditFlowPageRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *AuditFlowPageRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *AuditFlowPageRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *AuditFlowPageRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *AuditFlowPageRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *AuditFlowPageRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *AuditFlowPageRequest) GetCustomFields() map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *AuditFlowPageRequest) GetCustomFieldsOk() (*map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *AuditFlowPageRequest) SetCustomFields(v map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *AuditFlowPageRequest) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


