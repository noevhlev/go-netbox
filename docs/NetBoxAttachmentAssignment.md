# NetBoxAttachmentAssignment

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | [readonly] 
**Url** | **string** |  | [readonly] 
**Display** | **string** |  | [readonly] 
**Attachment** | **int32** |  | 
**ObjectType** | **string** |  | 
**ObjectId** | **int64** |  | 
**Parent** | **string** |  | [readonly] 
**Tags** | Pointer to [**[]NestedTag**](NestedTag.md) |  | [optional] 
**Created** | Pointer to **NullableTime** |  | [optional] [readonly] 
**LastUpdated** | Pointer to **NullableTime** |  | [optional] [readonly] 

## Methods

### NewNetBoxAttachmentAssignment

`func NewNetBoxAttachmentAssignment(id int32, url string, display string, attachment int32, objectType string, objectId int64, parent string, ) *NetBoxAttachmentAssignment`

NewNetBoxAttachmentAssignment instantiates a new NetBoxAttachmentAssignment object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNetBoxAttachmentAssignmentWithDefaults

`func NewNetBoxAttachmentAssignmentWithDefaults() *NetBoxAttachmentAssignment`

NewNetBoxAttachmentAssignmentWithDefaults instantiates a new NetBoxAttachmentAssignment object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *NetBoxAttachmentAssignment) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *NetBoxAttachmentAssignment) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *NetBoxAttachmentAssignment) SetId(v int32)`

SetId sets Id field to given value.


### GetUrl

`func (o *NetBoxAttachmentAssignment) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *NetBoxAttachmentAssignment) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *NetBoxAttachmentAssignment) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetDisplay

`func (o *NetBoxAttachmentAssignment) GetDisplay() string`

GetDisplay returns the Display field if non-nil, zero value otherwise.

### GetDisplayOk

`func (o *NetBoxAttachmentAssignment) GetDisplayOk() (*string, bool)`

GetDisplayOk returns a tuple with the Display field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplay

`func (o *NetBoxAttachmentAssignment) SetDisplay(v string)`

SetDisplay sets Display field to given value.


### GetAttachment

`func (o *NetBoxAttachmentAssignment) GetAttachment() int32`

GetAttachment returns the Attachment field if non-nil, zero value otherwise.

### GetAttachmentOk

`func (o *NetBoxAttachmentAssignment) GetAttachmentOk() (*int32, bool)`

GetAttachmentOk returns a tuple with the Attachment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttachment

`func (o *NetBoxAttachmentAssignment) SetAttachment(v int32)`

SetAttachment sets Attachment field to given value.


### GetObjectType

`func (o *NetBoxAttachmentAssignment) GetObjectType() string`

GetObjectType returns the ObjectType field if non-nil, zero value otherwise.

### GetObjectTypeOk

`func (o *NetBoxAttachmentAssignment) GetObjectTypeOk() (*string, bool)`

GetObjectTypeOk returns a tuple with the ObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectType

`func (o *NetBoxAttachmentAssignment) SetObjectType(v string)`

SetObjectType sets ObjectType field to given value.


### GetObjectId

`func (o *NetBoxAttachmentAssignment) GetObjectId() int64`

GetObjectId returns the ObjectId field if non-nil, zero value otherwise.

### GetObjectIdOk

`func (o *NetBoxAttachmentAssignment) GetObjectIdOk() (*int64, bool)`

GetObjectIdOk returns a tuple with the ObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectId

`func (o *NetBoxAttachmentAssignment) SetObjectId(v int64)`

SetObjectId sets ObjectId field to given value.


### GetParent

`func (o *NetBoxAttachmentAssignment) GetParent() string`

GetParent returns the Parent field if non-nil, zero value otherwise.

### GetParentOk

`func (o *NetBoxAttachmentAssignment) GetParentOk() (*string, bool)`

GetParentOk returns a tuple with the Parent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetParent

`func (o *NetBoxAttachmentAssignment) SetParent(v string)`

SetParent sets Parent field to given value.


### GetTags

`func (o *NetBoxAttachmentAssignment) GetTags() []NestedTag`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *NetBoxAttachmentAssignment) GetTagsOk() (*[]NestedTag, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *NetBoxAttachmentAssignment) SetTags(v []NestedTag)`

SetTags sets Tags field to given value.

### HasTags

`func (o *NetBoxAttachmentAssignment) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCreated

`func (o *NetBoxAttachmentAssignment) GetCreated() time.Time`

GetCreated returns the Created field if non-nil, zero value otherwise.

### GetCreatedOk

`func (o *NetBoxAttachmentAssignment) GetCreatedOk() (*time.Time, bool)`

GetCreatedOk returns a tuple with the Created field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreated

`func (o *NetBoxAttachmentAssignment) SetCreated(v time.Time)`

SetCreated sets Created field to given value.

### HasCreated

`func (o *NetBoxAttachmentAssignment) HasCreated() bool`

HasCreated returns a boolean if a field has been set.

### SetCreatedNil

`func (o *NetBoxAttachmentAssignment) SetCreatedNil(b bool)`

 SetCreatedNil sets the value for Created to be an explicit nil

### UnsetCreated
`func (o *NetBoxAttachmentAssignment) UnsetCreated()`

UnsetCreated ensures that no value is present for Created, not even an explicit nil
### GetLastUpdated

`func (o *NetBoxAttachmentAssignment) GetLastUpdated() time.Time`

GetLastUpdated returns the LastUpdated field if non-nil, zero value otherwise.

### GetLastUpdatedOk

`func (o *NetBoxAttachmentAssignment) GetLastUpdatedOk() (*time.Time, bool)`

GetLastUpdatedOk returns a tuple with the LastUpdated field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastUpdated

`func (o *NetBoxAttachmentAssignment) SetLastUpdated(v time.Time)`

SetLastUpdated sets LastUpdated field to given value.

### HasLastUpdated

`func (o *NetBoxAttachmentAssignment) HasLastUpdated() bool`

HasLastUpdated returns a boolean if a field has been set.

### SetLastUpdatedNil

`func (o *NetBoxAttachmentAssignment) SetLastUpdatedNil(b bool)`

 SetLastUpdatedNil sets the value for LastUpdated to be an explicit nil

### UnsetLastUpdated
`func (o *NetBoxAttachmentAssignment) UnsetLastUpdated()`

UnsetLastUpdated ensures that no value is present for LastUpdated, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


