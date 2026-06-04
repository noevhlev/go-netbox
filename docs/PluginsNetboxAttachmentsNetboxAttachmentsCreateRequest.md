# PluginsNetboxAttachmentsNetboxAttachmentsCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**File** | ***os.File** |  | 
**Owner** | Pointer to [**NullableASNRangeRequestOwner**](ASNRangeRequestOwner.md) |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to [**[]NestedTagRequest**](NestedTagRequest.md) |  | [optional] 

## Methods

### NewPluginsNetboxAttachmentsNetboxAttachmentsCreateRequest

`func NewPluginsNetboxAttachmentsNetboxAttachmentsCreateRequest(file *os.File, ) *PluginsNetboxAttachmentsNetboxAttachmentsCreateRequest`

NewPluginsNetboxAttachmentsNetboxAttachmentsCreateRequest instantiates a new PluginsNetboxAttachmentsNetboxAttachmentsCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPluginsNetboxAttachmentsNetboxAttachmentsCreateRequestWithDefaults

`func NewPluginsNetboxAttachmentsNetboxAttachmentsCreateRequestWithDefaults() *PluginsNetboxAttachmentsNetboxAttachmentsCreateRequest`

NewPluginsNetboxAttachmentsNetboxAttachmentsCreateRequestWithDefaults instantiates a new PluginsNetboxAttachmentsNetboxAttachmentsCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *PluginsNetboxAttachmentsNetboxAttachmentsCreateRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PluginsNetboxAttachmentsNetboxAttachmentsCreateRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PluginsNetboxAttachmentsNetboxAttachmentsCreateRequest) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *PluginsNetboxAttachmentsNetboxAttachmentsCreateRequest) HasName() bool`

HasName returns a boolean if a field has been set.

### GetDescription

`func (o *PluginsNetboxAttachmentsNetboxAttachmentsCreateRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PluginsNetboxAttachmentsNetboxAttachmentsCreateRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PluginsNetboxAttachmentsNetboxAttachmentsCreateRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PluginsNetboxAttachmentsNetboxAttachmentsCreateRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetFile

`func (o *PluginsNetboxAttachmentsNetboxAttachmentsCreateRequest) GetFile() *os.File`

GetFile returns the File field if non-nil, zero value otherwise.

### GetFileOk

`func (o *PluginsNetboxAttachmentsNetboxAttachmentsCreateRequest) GetFileOk() (**os.File, bool)`

GetFileOk returns a tuple with the File field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFile

`func (o *PluginsNetboxAttachmentsNetboxAttachmentsCreateRequest) SetFile(v *os.File)`

SetFile sets File field to given value.


### GetOwner

`func (o *PluginsNetboxAttachmentsNetboxAttachmentsCreateRequest) GetOwner() ASNRangeRequestOwner`

GetOwner returns the Owner field if non-nil, zero value otherwise.

### GetOwnerOk

`func (o *PluginsNetboxAttachmentsNetboxAttachmentsCreateRequest) GetOwnerOk() (*ASNRangeRequestOwner, bool)`

GetOwnerOk returns a tuple with the Owner field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwner

`func (o *PluginsNetboxAttachmentsNetboxAttachmentsCreateRequest) SetOwner(v ASNRangeRequestOwner)`

SetOwner sets Owner field to given value.

### HasOwner

`func (o *PluginsNetboxAttachmentsNetboxAttachmentsCreateRequest) HasOwner() bool`

HasOwner returns a boolean if a field has been set.

### SetOwnerNil

`func (o *PluginsNetboxAttachmentsNetboxAttachmentsCreateRequest) SetOwnerNil(b bool)`

 SetOwnerNil sets the value for Owner to be an explicit nil

### UnsetOwner
`func (o *PluginsNetboxAttachmentsNetboxAttachmentsCreateRequest) UnsetOwner()`

UnsetOwner ensures that no value is present for Owner, not even an explicit nil
### GetComments

`func (o *PluginsNetboxAttachmentsNetboxAttachmentsCreateRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *PluginsNetboxAttachmentsNetboxAttachmentsCreateRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *PluginsNetboxAttachmentsNetboxAttachmentsCreateRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *PluginsNetboxAttachmentsNetboxAttachmentsCreateRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *PluginsNetboxAttachmentsNetboxAttachmentsCreateRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *PluginsNetboxAttachmentsNetboxAttachmentsCreateRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *PluginsNetboxAttachmentsNetboxAttachmentsCreateRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *PluginsNetboxAttachmentsNetboxAttachmentsCreateRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


