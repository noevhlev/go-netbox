# NatPoolRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**PoolType** | Pointer to [**BriefNatPoolPoolType**](BriefNatPoolPoolType.md) |  | [optional] 
**Status** | Pointer to [**BriefNatPoolStatus**](BriefNatPoolStatus.md) |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to [**[]NestedTagRequest**](NestedTagRequest.md) |  | [optional] 
**CustomFields** | Pointer to **map[string]interface{}** |  | [optional] 

## Methods

### NewNatPoolRequest

`func NewNatPoolRequest(name string, ) *NatPoolRequest`

NewNatPoolRequest instantiates a new NatPoolRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNatPoolRequestWithDefaults

`func NewNatPoolRequestWithDefaults() *NatPoolRequest`

NewNatPoolRequestWithDefaults instantiates a new NatPoolRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *NatPoolRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *NatPoolRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *NatPoolRequest) SetName(v string)`

SetName sets Name field to given value.


### GetPoolType

`func (o *NatPoolRequest) GetPoolType() BriefNatPoolPoolType`

GetPoolType returns the PoolType field if non-nil, zero value otherwise.

### GetPoolTypeOk

`func (o *NatPoolRequest) GetPoolTypeOk() (*BriefNatPoolPoolType, bool)`

GetPoolTypeOk returns a tuple with the PoolType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPoolType

`func (o *NatPoolRequest) SetPoolType(v BriefNatPoolPoolType)`

SetPoolType sets PoolType field to given value.

### HasPoolType

`func (o *NatPoolRequest) HasPoolType() bool`

HasPoolType returns a boolean if a field has been set.

### GetStatus

`func (o *NatPoolRequest) GetStatus() BriefNatPoolStatus`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *NatPoolRequest) GetStatusOk() (*BriefNatPoolStatus, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *NatPoolRequest) SetStatus(v BriefNatPoolStatus)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *NatPoolRequest) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetDescription

`func (o *NatPoolRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *NatPoolRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *NatPoolRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *NatPoolRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetComments

`func (o *NatPoolRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *NatPoolRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *NatPoolRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *NatPoolRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *NatPoolRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *NatPoolRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *NatPoolRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *NatPoolRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *NatPoolRequest) GetCustomFields() map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *NatPoolRequest) GetCustomFieldsOk() (*map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *NatPoolRequest) SetCustomFields(v map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *NatPoolRequest) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


