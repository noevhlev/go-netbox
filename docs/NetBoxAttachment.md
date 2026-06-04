# NetBoxAttachment

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | [readonly] 
**Url** | **string** |  | [readonly] 
**Display** | **string** |  | [readonly] 
**Name** | Pointer to **string** |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**File** | **string** |  | 
**Size** | Pointer to **NullableInt32** | Size of the file in bytes | [optional] [readonly] 
**Owner** | Pointer to [**NullableBriefOwner**](BriefOwner.md) |  | [optional] 
**Assignments** | [**[]NetBoxAttachmentAssignment**](NetBoxAttachmentAssignment.md) |  | [readonly] 
**Created** | Pointer to **NullableTime** |  | [optional] [readonly] 
**LastUpdated** | Pointer to **NullableTime** |  | [optional] [readonly] 
**Comments** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to [**[]NestedTag**](NestedTag.md) |  | [optional] 

## Methods

### NewNetBoxAttachment

`func NewNetBoxAttachment(id int32, url string, display string, file string, assignments []NetBoxAttachmentAssignment, ) *NetBoxAttachment`

NewNetBoxAttachment instantiates a new NetBoxAttachment object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNetBoxAttachmentWithDefaults

`func NewNetBoxAttachmentWithDefaults() *NetBoxAttachment`

NewNetBoxAttachmentWithDefaults instantiates a new NetBoxAttachment object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *NetBoxAttachment) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *NetBoxAttachment) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *NetBoxAttachment) SetId(v int32)`

SetId sets Id field to given value.


### GetUrl

`func (o *NetBoxAttachment) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *NetBoxAttachment) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *NetBoxAttachment) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetDisplay

`func (o *NetBoxAttachment) GetDisplay() string`

GetDisplay returns the Display field if non-nil, zero value otherwise.

### GetDisplayOk

`func (o *NetBoxAttachment) GetDisplayOk() (*string, bool)`

GetDisplayOk returns a tuple with the Display field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplay

`func (o *NetBoxAttachment) SetDisplay(v string)`

SetDisplay sets Display field to given value.


### GetName

`func (o *NetBoxAttachment) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *NetBoxAttachment) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *NetBoxAttachment) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *NetBoxAttachment) HasName() bool`

HasName returns a boolean if a field has been set.

### GetDescription

`func (o *NetBoxAttachment) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *NetBoxAttachment) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *NetBoxAttachment) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *NetBoxAttachment) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetFile

`func (o *NetBoxAttachment) GetFile() string`

GetFile returns the File field if non-nil, zero value otherwise.

### GetFileOk

`func (o *NetBoxAttachment) GetFileOk() (*string, bool)`

GetFileOk returns a tuple with the File field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFile

`func (o *NetBoxAttachment) SetFile(v string)`

SetFile sets File field to given value.


### GetSize

`func (o *NetBoxAttachment) GetSize() int32`

GetSize returns the Size field if non-nil, zero value otherwise.

### GetSizeOk

`func (o *NetBoxAttachment) GetSizeOk() (*int32, bool)`

GetSizeOk returns a tuple with the Size field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSize

`func (o *NetBoxAttachment) SetSize(v int32)`

SetSize sets Size field to given value.

### HasSize

`func (o *NetBoxAttachment) HasSize() bool`

HasSize returns a boolean if a field has been set.

### SetSizeNil

`func (o *NetBoxAttachment) SetSizeNil(b bool)`

 SetSizeNil sets the value for Size to be an explicit nil

### UnsetSize
`func (o *NetBoxAttachment) UnsetSize()`

UnsetSize ensures that no value is present for Size, not even an explicit nil
### GetOwner

`func (o *NetBoxAttachment) GetOwner() BriefOwner`

GetOwner returns the Owner field if non-nil, zero value otherwise.

### GetOwnerOk

`func (o *NetBoxAttachment) GetOwnerOk() (*BriefOwner, bool)`

GetOwnerOk returns a tuple with the Owner field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwner

`func (o *NetBoxAttachment) SetOwner(v BriefOwner)`

SetOwner sets Owner field to given value.

### HasOwner

`func (o *NetBoxAttachment) HasOwner() bool`

HasOwner returns a boolean if a field has been set.

### SetOwnerNil

`func (o *NetBoxAttachment) SetOwnerNil(b bool)`

 SetOwnerNil sets the value for Owner to be an explicit nil

### UnsetOwner
`func (o *NetBoxAttachment) UnsetOwner()`

UnsetOwner ensures that no value is present for Owner, not even an explicit nil
### GetAssignments

`func (o *NetBoxAttachment) GetAssignments() []NetBoxAttachmentAssignment`

GetAssignments returns the Assignments field if non-nil, zero value otherwise.

### GetAssignmentsOk

`func (o *NetBoxAttachment) GetAssignmentsOk() (*[]NetBoxAttachmentAssignment, bool)`

GetAssignmentsOk returns a tuple with the Assignments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignments

`func (o *NetBoxAttachment) SetAssignments(v []NetBoxAttachmentAssignment)`

SetAssignments sets Assignments field to given value.


### GetCreated

`func (o *NetBoxAttachment) GetCreated() time.Time`

GetCreated returns the Created field if non-nil, zero value otherwise.

### GetCreatedOk

`func (o *NetBoxAttachment) GetCreatedOk() (*time.Time, bool)`

GetCreatedOk returns a tuple with the Created field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreated

`func (o *NetBoxAttachment) SetCreated(v time.Time)`

SetCreated sets Created field to given value.

### HasCreated

`func (o *NetBoxAttachment) HasCreated() bool`

HasCreated returns a boolean if a field has been set.

### SetCreatedNil

`func (o *NetBoxAttachment) SetCreatedNil(b bool)`

 SetCreatedNil sets the value for Created to be an explicit nil

### UnsetCreated
`func (o *NetBoxAttachment) UnsetCreated()`

UnsetCreated ensures that no value is present for Created, not even an explicit nil
### GetLastUpdated

`func (o *NetBoxAttachment) GetLastUpdated() time.Time`

GetLastUpdated returns the LastUpdated field if non-nil, zero value otherwise.

### GetLastUpdatedOk

`func (o *NetBoxAttachment) GetLastUpdatedOk() (*time.Time, bool)`

GetLastUpdatedOk returns a tuple with the LastUpdated field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastUpdated

`func (o *NetBoxAttachment) SetLastUpdated(v time.Time)`

SetLastUpdated sets LastUpdated field to given value.

### HasLastUpdated

`func (o *NetBoxAttachment) HasLastUpdated() bool`

HasLastUpdated returns a boolean if a field has been set.

### SetLastUpdatedNil

`func (o *NetBoxAttachment) SetLastUpdatedNil(b bool)`

 SetLastUpdatedNil sets the value for LastUpdated to be an explicit nil

### UnsetLastUpdated
`func (o *NetBoxAttachment) UnsetLastUpdated()`

UnsetLastUpdated ensures that no value is present for LastUpdated, not even an explicit nil
### GetComments

`func (o *NetBoxAttachment) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *NetBoxAttachment) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *NetBoxAttachment) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *NetBoxAttachment) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *NetBoxAttachment) GetTags() []NestedTag`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *NetBoxAttachment) GetTagsOk() (*[]NestedTag, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *NetBoxAttachment) SetTags(v []NestedTag)`

SetTags sets Tags field to given value.

### HasTags

`func (o *NetBoxAttachment) HasTags() bool`

HasTags returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


