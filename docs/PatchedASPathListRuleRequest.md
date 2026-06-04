# PatchedASPathListRuleRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Description** | Pointer to **string** |  | [optional] 
**AspathList** | Pointer to [**ASPathListRuleRequestAspathList**](ASPathListRuleRequestAspathList.md) |  | [optional] 
**Index** | Pointer to **int32** |  | [optional] 
**Action** | Pointer to [**ASPathListRuleAction**](ASPathListRuleAction.md) |  | [optional] 
**Pattern** | Pointer to **string** |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to [**[]NestedTagRequest**](NestedTagRequest.md) |  | [optional] 
**CustomFields** | Pointer to **map[string]interface{}** |  | [optional] 

## Methods

### NewPatchedASPathListRuleRequest

`func NewPatchedASPathListRuleRequest() *PatchedASPathListRuleRequest`

NewPatchedASPathListRuleRequest instantiates a new PatchedASPathListRuleRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPatchedASPathListRuleRequestWithDefaults

`func NewPatchedASPathListRuleRequestWithDefaults() *PatchedASPathListRuleRequest`

NewPatchedASPathListRuleRequestWithDefaults instantiates a new PatchedASPathListRuleRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDescription

`func (o *PatchedASPathListRuleRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PatchedASPathListRuleRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PatchedASPathListRuleRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PatchedASPathListRuleRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetAspathList

`func (o *PatchedASPathListRuleRequest) GetAspathList() ASPathListRuleRequestAspathList`

GetAspathList returns the AspathList field if non-nil, zero value otherwise.

### GetAspathListOk

`func (o *PatchedASPathListRuleRequest) GetAspathListOk() (*ASPathListRuleRequestAspathList, bool)`

GetAspathListOk returns a tuple with the AspathList field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAspathList

`func (o *PatchedASPathListRuleRequest) SetAspathList(v ASPathListRuleRequestAspathList)`

SetAspathList sets AspathList field to given value.

### HasAspathList

`func (o *PatchedASPathListRuleRequest) HasAspathList() bool`

HasAspathList returns a boolean if a field has been set.

### GetIndex

`func (o *PatchedASPathListRuleRequest) GetIndex() int32`

GetIndex returns the Index field if non-nil, zero value otherwise.

### GetIndexOk

`func (o *PatchedASPathListRuleRequest) GetIndexOk() (*int32, bool)`

GetIndexOk returns a tuple with the Index field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIndex

`func (o *PatchedASPathListRuleRequest) SetIndex(v int32)`

SetIndex sets Index field to given value.

### HasIndex

`func (o *PatchedASPathListRuleRequest) HasIndex() bool`

HasIndex returns a boolean if a field has been set.

### GetAction

`func (o *PatchedASPathListRuleRequest) GetAction() ASPathListRuleAction`

GetAction returns the Action field if non-nil, zero value otherwise.

### GetActionOk

`func (o *PatchedASPathListRuleRequest) GetActionOk() (*ASPathListRuleAction, bool)`

GetActionOk returns a tuple with the Action field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAction

`func (o *PatchedASPathListRuleRequest) SetAction(v ASPathListRuleAction)`

SetAction sets Action field to given value.

### HasAction

`func (o *PatchedASPathListRuleRequest) HasAction() bool`

HasAction returns a boolean if a field has been set.

### GetPattern

`func (o *PatchedASPathListRuleRequest) GetPattern() string`

GetPattern returns the Pattern field if non-nil, zero value otherwise.

### GetPatternOk

`func (o *PatchedASPathListRuleRequest) GetPatternOk() (*string, bool)`

GetPatternOk returns a tuple with the Pattern field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPattern

`func (o *PatchedASPathListRuleRequest) SetPattern(v string)`

SetPattern sets Pattern field to given value.

### HasPattern

`func (o *PatchedASPathListRuleRequest) HasPattern() bool`

HasPattern returns a boolean if a field has been set.

### GetComments

`func (o *PatchedASPathListRuleRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *PatchedASPathListRuleRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *PatchedASPathListRuleRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *PatchedASPathListRuleRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *PatchedASPathListRuleRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *PatchedASPathListRuleRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *PatchedASPathListRuleRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *PatchedASPathListRuleRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *PatchedASPathListRuleRequest) GetCustomFields() map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *PatchedASPathListRuleRequest) GetCustomFieldsOk() (*map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *PatchedASPathListRuleRequest) SetCustomFields(v map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *PatchedASPathListRuleRequest) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


