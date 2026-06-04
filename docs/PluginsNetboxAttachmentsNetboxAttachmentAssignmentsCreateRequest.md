# PluginsNetboxAttachmentsNetboxAttachmentAssignmentsCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Attachment** | **int32** |  | 
**ObjectType** | **string** |  | 
**ObjectId** | **int64** |  | 
**Tags** | Pointer to [**[]NestedTagRequest**](NestedTagRequest.md) |  | [optional] 

## Methods

### NewPluginsNetboxAttachmentsNetboxAttachmentAssignmentsCreateRequest

`func NewPluginsNetboxAttachmentsNetboxAttachmentAssignmentsCreateRequest(attachment int32, objectType string, objectId int64, ) *PluginsNetboxAttachmentsNetboxAttachmentAssignmentsCreateRequest`

NewPluginsNetboxAttachmentsNetboxAttachmentAssignmentsCreateRequest instantiates a new PluginsNetboxAttachmentsNetboxAttachmentAssignmentsCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPluginsNetboxAttachmentsNetboxAttachmentAssignmentsCreateRequestWithDefaults

`func NewPluginsNetboxAttachmentsNetboxAttachmentAssignmentsCreateRequestWithDefaults() *PluginsNetboxAttachmentsNetboxAttachmentAssignmentsCreateRequest`

NewPluginsNetboxAttachmentsNetboxAttachmentAssignmentsCreateRequestWithDefaults instantiates a new PluginsNetboxAttachmentsNetboxAttachmentAssignmentsCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAttachment

`func (o *PluginsNetboxAttachmentsNetboxAttachmentAssignmentsCreateRequest) GetAttachment() int32`

GetAttachment returns the Attachment field if non-nil, zero value otherwise.

### GetAttachmentOk

`func (o *PluginsNetboxAttachmentsNetboxAttachmentAssignmentsCreateRequest) GetAttachmentOk() (*int32, bool)`

GetAttachmentOk returns a tuple with the Attachment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttachment

`func (o *PluginsNetboxAttachmentsNetboxAttachmentAssignmentsCreateRequest) SetAttachment(v int32)`

SetAttachment sets Attachment field to given value.


### GetObjectType

`func (o *PluginsNetboxAttachmentsNetboxAttachmentAssignmentsCreateRequest) GetObjectType() string`

GetObjectType returns the ObjectType field if non-nil, zero value otherwise.

### GetObjectTypeOk

`func (o *PluginsNetboxAttachmentsNetboxAttachmentAssignmentsCreateRequest) GetObjectTypeOk() (*string, bool)`

GetObjectTypeOk returns a tuple with the ObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectType

`func (o *PluginsNetboxAttachmentsNetboxAttachmentAssignmentsCreateRequest) SetObjectType(v string)`

SetObjectType sets ObjectType field to given value.


### GetObjectId

`func (o *PluginsNetboxAttachmentsNetboxAttachmentAssignmentsCreateRequest) GetObjectId() int64`

GetObjectId returns the ObjectId field if non-nil, zero value otherwise.

### GetObjectIdOk

`func (o *PluginsNetboxAttachmentsNetboxAttachmentAssignmentsCreateRequest) GetObjectIdOk() (*int64, bool)`

GetObjectIdOk returns a tuple with the ObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectId

`func (o *PluginsNetboxAttachmentsNetboxAttachmentAssignmentsCreateRequest) SetObjectId(v int64)`

SetObjectId sets ObjectId field to given value.


### GetTags

`func (o *PluginsNetboxAttachmentsNetboxAttachmentAssignmentsCreateRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *PluginsNetboxAttachmentsNetboxAttachmentAssignmentsCreateRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *PluginsNetboxAttachmentsNetboxAttachmentAssignmentsCreateRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *PluginsNetboxAttachmentsNetboxAttachmentAssignmentsCreateRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


