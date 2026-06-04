# PluginsBgpAspathListRuleCreateRequest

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
**CustomFields** | Pointer to **map[string]map[string]interface{}** |  | [optional] 

## Methods

### NewPluginsBgpAspathListRuleCreateRequest

`func NewPluginsBgpAspathListRuleCreateRequest(aspathList ASPathListRuleRequestAspathList, index int32, action ASPathListRuleAction, pattern string, ) *PluginsBgpAspathListRuleCreateRequest`

NewPluginsBgpAspathListRuleCreateRequest instantiates a new PluginsBgpAspathListRuleCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPluginsBgpAspathListRuleCreateRequestWithDefaults

`func NewPluginsBgpAspathListRuleCreateRequestWithDefaults() *PluginsBgpAspathListRuleCreateRequest`

NewPluginsBgpAspathListRuleCreateRequestWithDefaults instantiates a new PluginsBgpAspathListRuleCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDescription

`func (o *PluginsBgpAspathListRuleCreateRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PluginsBgpAspathListRuleCreateRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PluginsBgpAspathListRuleCreateRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PluginsBgpAspathListRuleCreateRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetAspathList

`func (o *PluginsBgpAspathListRuleCreateRequest) GetAspathList() ASPathListRuleRequestAspathList`

GetAspathList returns the AspathList field if non-nil, zero value otherwise.

### GetAspathListOk

`func (o *PluginsBgpAspathListRuleCreateRequest) GetAspathListOk() (*ASPathListRuleRequestAspathList, bool)`

GetAspathListOk returns a tuple with the AspathList field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAspathList

`func (o *PluginsBgpAspathListRuleCreateRequest) SetAspathList(v ASPathListRuleRequestAspathList)`

SetAspathList sets AspathList field to given value.


### GetIndex

`func (o *PluginsBgpAspathListRuleCreateRequest) GetIndex() int32`

GetIndex returns the Index field if non-nil, zero value otherwise.

### GetIndexOk

`func (o *PluginsBgpAspathListRuleCreateRequest) GetIndexOk() (*int32, bool)`

GetIndexOk returns a tuple with the Index field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIndex

`func (o *PluginsBgpAspathListRuleCreateRequest) SetIndex(v int32)`

SetIndex sets Index field to given value.


### GetAction

`func (o *PluginsBgpAspathListRuleCreateRequest) GetAction() ASPathListRuleAction`

GetAction returns the Action field if non-nil, zero value otherwise.

### GetActionOk

`func (o *PluginsBgpAspathListRuleCreateRequest) GetActionOk() (*ASPathListRuleAction, bool)`

GetActionOk returns a tuple with the Action field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAction

`func (o *PluginsBgpAspathListRuleCreateRequest) SetAction(v ASPathListRuleAction)`

SetAction sets Action field to given value.


### GetPattern

`func (o *PluginsBgpAspathListRuleCreateRequest) GetPattern() string`

GetPattern returns the Pattern field if non-nil, zero value otherwise.

### GetPatternOk

`func (o *PluginsBgpAspathListRuleCreateRequest) GetPatternOk() (*string, bool)`

GetPatternOk returns a tuple with the Pattern field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPattern

`func (o *PluginsBgpAspathListRuleCreateRequest) SetPattern(v string)`

SetPattern sets Pattern field to given value.


### GetComments

`func (o *PluginsBgpAspathListRuleCreateRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *PluginsBgpAspathListRuleCreateRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *PluginsBgpAspathListRuleCreateRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *PluginsBgpAspathListRuleCreateRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *PluginsBgpAspathListRuleCreateRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *PluginsBgpAspathListRuleCreateRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *PluginsBgpAspathListRuleCreateRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *PluginsBgpAspathListRuleCreateRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *PluginsBgpAspathListRuleCreateRequest) GetCustomFields() map[string]map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *PluginsBgpAspathListRuleCreateRequest) GetCustomFieldsOk() (*map[string]map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *PluginsBgpAspathListRuleCreateRequest) SetCustomFields(v map[string]map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *PluginsBgpAspathListRuleCreateRequest) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


