# ASPathListRuleRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Description** | Pointer to **string** |  | [optional] 
**AspathList** | [**ASPathListRuleRequestAspathList**](ASPathListRuleRequestAspathList.md) |  | 
**Index** | **int32** |  | 
**Action** | [**ASPathListRuleAction**](ASPathListRuleAction.md) |  | 
**Pattern** | **string** |  | 
**Comments** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to [**[]NestedTagRequest**](NestedTagRequest.md) |  | [optional] 
**CustomFields** | Pointer to **map[string]interface{}** |  | [optional] 

## Methods

### NewASPathListRuleRequest

`func NewASPathListRuleRequest(aspathList ASPathListRuleRequestAspathList, index int32, action ASPathListRuleAction, pattern string, ) *ASPathListRuleRequest`

NewASPathListRuleRequest instantiates a new ASPathListRuleRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewASPathListRuleRequestWithDefaults

`func NewASPathListRuleRequestWithDefaults() *ASPathListRuleRequest`

NewASPathListRuleRequestWithDefaults instantiates a new ASPathListRuleRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDescription

`func (o *ASPathListRuleRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *ASPathListRuleRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *ASPathListRuleRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *ASPathListRuleRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetAspathList

`func (o *ASPathListRuleRequest) GetAspathList() ASPathListRuleRequestAspathList`

GetAspathList returns the AspathList field if non-nil, zero value otherwise.

### GetAspathListOk

`func (o *ASPathListRuleRequest) GetAspathListOk() (*ASPathListRuleRequestAspathList, bool)`

GetAspathListOk returns a tuple with the AspathList field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAspathList

`func (o *ASPathListRuleRequest) SetAspathList(v ASPathListRuleRequestAspathList)`

SetAspathList sets AspathList field to given value.


### GetIndex

`func (o *ASPathListRuleRequest) GetIndex() int32`

GetIndex returns the Index field if non-nil, zero value otherwise.

### GetIndexOk

`func (o *ASPathListRuleRequest) GetIndexOk() (*int32, bool)`

GetIndexOk returns a tuple with the Index field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIndex

`func (o *ASPathListRuleRequest) SetIndex(v int32)`

SetIndex sets Index field to given value.


### GetAction

`func (o *ASPathListRuleRequest) GetAction() ASPathListRuleAction`

GetAction returns the Action field if non-nil, zero value otherwise.

### GetActionOk

`func (o *ASPathListRuleRequest) GetActionOk() (*ASPathListRuleAction, bool)`

GetActionOk returns a tuple with the Action field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAction

`func (o *ASPathListRuleRequest) SetAction(v ASPathListRuleAction)`

SetAction sets Action field to given value.


### GetPattern

`func (o *ASPathListRuleRequest) GetPattern() string`

GetPattern returns the Pattern field if non-nil, zero value otherwise.

### GetPatternOk

`func (o *ASPathListRuleRequest) GetPatternOk() (*string, bool)`

GetPatternOk returns a tuple with the Pattern field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPattern

`func (o *ASPathListRuleRequest) SetPattern(v string)`

SetPattern sets Pattern field to given value.


### GetComments

`func (o *ASPathListRuleRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *ASPathListRuleRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *ASPathListRuleRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *ASPathListRuleRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *ASPathListRuleRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *ASPathListRuleRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *ASPathListRuleRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *ASPathListRuleRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *ASPathListRuleRequest) GetCustomFields() map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *ASPathListRuleRequest) GetCustomFieldsOk() (*map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *ASPathListRuleRequest) SetCustomFields(v map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *ASPathListRuleRequest) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


