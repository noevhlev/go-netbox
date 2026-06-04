# PatchedNetBoxAttachmentAssignmentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Attachment** | Pointer to **int32** |  | [optional] 
**ObjectType** | Pointer to **string** |  | [optional] 
**ObjectId** | Pointer to **int64** |  | [optional] 
**Tags** | Pointer to [**[]NestedTagRequest**](NestedTagRequest.md) |  | [optional] 

## Methods

### NewPatchedNetBoxAttachmentAssignmentRequest

`func NewPatchedNetBoxAttachmentAssignmentRequest() *PatchedNetBoxAttachmentAssignmentRequest`

NewPatchedNetBoxAttachmentAssignmentRequest instantiates a new PatchedNetBoxAttachmentAssignmentRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPatchedNetBoxAttachmentAssignmentRequestWithDefaults

`func NewPatchedNetBoxAttachmentAssignmentRequestWithDefaults() *PatchedNetBoxAttachmentAssignmentRequest`

NewPatchedNetBoxAttachmentAssignmentRequestWithDefaults instantiates a new PatchedNetBoxAttachmentAssignmentRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAttachment

`func (o *PatchedNetBoxAttachmentAssignmentRequest) GetAttachment() int32`

GetAttachment returns the Attachment field if non-nil, zero value otherwise.

### GetAttachmentOk

`func (o *PatchedNetBoxAttachmentAssignmentRequest) GetAttachmentOk() (*int32, bool)`

GetAttachmentOk returns a tuple with the Attachment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttachment

`func (o *PatchedNetBoxAttachmentAssignmentRequest) SetAttachment(v int32)`

SetAttachment sets Attachment field to given value.

### HasAttachment

`func (o *PatchedNetBoxAttachmentAssignmentRequest) HasAttachment() bool`

HasAttachment returns a boolean if a field has been set.

### GetObjectType

`func (o *PatchedNetBoxAttachmentAssignmentRequest) GetObjectType() string`

GetObjectType returns the ObjectType field if non-nil, zero value otherwise.

### GetObjectTypeOk

`func (o *PatchedNetBoxAttachmentAssignmentRequest) GetObjectTypeOk() (*string, bool)`

GetObjectTypeOk returns a tuple with the ObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectType

`func (o *PatchedNetBoxAttachmentAssignmentRequest) SetObjectType(v string)`

SetObjectType sets ObjectType field to given value.

### HasObjectType

`func (o *PatchedNetBoxAttachmentAssignmentRequest) HasObjectType() bool`

HasObjectType returns a boolean if a field has been set.

### GetObjectId

`func (o *PatchedNetBoxAttachmentAssignmentRequest) GetObjectId() int64`

GetObjectId returns the ObjectId field if non-nil, zero value otherwise.

### GetObjectIdOk

`func (o *PatchedNetBoxAttachmentAssignmentRequest) GetObjectIdOk() (*int64, bool)`

GetObjectIdOk returns a tuple with the ObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectId

`func (o *PatchedNetBoxAttachmentAssignmentRequest) SetObjectId(v int64)`

SetObjectId sets ObjectId field to given value.

### HasObjectId

`func (o *PatchedNetBoxAttachmentAssignmentRequest) HasObjectId() bool`

HasObjectId returns a boolean if a field has been set.

### GetTags

`func (o *PatchedNetBoxAttachmentAssignmentRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *PatchedNetBoxAttachmentAssignmentRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *PatchedNetBoxAttachmentAssignmentRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *PatchedNetBoxAttachmentAssignmentRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


