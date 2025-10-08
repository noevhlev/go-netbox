# ASPathListRule

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | [readonly] 
**Description** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to [**[]NestedTag**](NestedTag.md) |  | [optional] 
**CustomFields** | Pointer to **map[string]interface{}** |  | [optional] 
**Display** | **string** |  | [readonly] 
**AspathList** | [**BriefASPathList**](BriefASPathList.md) |  | 
**Created** | Pointer to **NullableTime** |  | [optional] [readonly] 
**LastUpdated** | Pointer to **NullableTime** |  | [optional] [readonly] 
**Index** | **int32** |  | 
**Action** | [**ASPathListRuleAction**](ASPathListRuleAction.md) |  | 
**Pattern** | **string** |  | 
**Comments** | Pointer to **string** |  | [optional] 

## Methods

### NewASPathListRule

`func NewASPathListRule(id int32, display string, aspathList BriefASPathList, index int32, action ASPathListRuleAction, pattern string, ) *ASPathListRule`

NewASPathListRule instantiates a new ASPathListRule object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewASPathListRuleWithDefaults

`func NewASPathListRuleWithDefaults() *ASPathListRule`

NewASPathListRuleWithDefaults instantiates a new ASPathListRule object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ASPathListRule) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ASPathListRule) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ASPathListRule) SetId(v int32)`

SetId sets Id field to given value.


### GetDescription

`func (o *ASPathListRule) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *ASPathListRule) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *ASPathListRule) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *ASPathListRule) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetTags

`func (o *ASPathListRule) GetTags() []NestedTag`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *ASPathListRule) GetTagsOk() (*[]NestedTag, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *ASPathListRule) SetTags(v []NestedTag)`

SetTags sets Tags field to given value.

### HasTags

`func (o *ASPathListRule) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *ASPathListRule) GetCustomFields() map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *ASPathListRule) GetCustomFieldsOk() (*map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *ASPathListRule) SetCustomFields(v map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *ASPathListRule) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.

### GetDisplay

`func (o *ASPathListRule) GetDisplay() string`

GetDisplay returns the Display field if non-nil, zero value otherwise.

### GetDisplayOk

`func (o *ASPathListRule) GetDisplayOk() (*string, bool)`

GetDisplayOk returns a tuple with the Display field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplay

`func (o *ASPathListRule) SetDisplay(v string)`

SetDisplay sets Display field to given value.


### GetAspathList

`func (o *ASPathListRule) GetAspathList() BriefASPathList`

GetAspathList returns the AspathList field if non-nil, zero value otherwise.

### GetAspathListOk

`func (o *ASPathListRule) GetAspathListOk() (*BriefASPathList, bool)`

GetAspathListOk returns a tuple with the AspathList field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAspathList

`func (o *ASPathListRule) SetAspathList(v BriefASPathList)`

SetAspathList sets AspathList field to given value.


### GetCreated

`func (o *ASPathListRule) GetCreated() time.Time`

GetCreated returns the Created field if non-nil, zero value otherwise.

### GetCreatedOk

`func (o *ASPathListRule) GetCreatedOk() (*time.Time, bool)`

GetCreatedOk returns a tuple with the Created field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreated

`func (o *ASPathListRule) SetCreated(v time.Time)`

SetCreated sets Created field to given value.

### HasCreated

`func (o *ASPathListRule) HasCreated() bool`

HasCreated returns a boolean if a field has been set.

### SetCreatedNil

`func (o *ASPathListRule) SetCreatedNil(b bool)`

 SetCreatedNil sets the value for Created to be an explicit nil

### UnsetCreated
`func (o *ASPathListRule) UnsetCreated()`

UnsetCreated ensures that no value is present for Created, not even an explicit nil
### GetLastUpdated

`func (o *ASPathListRule) GetLastUpdated() time.Time`

GetLastUpdated returns the LastUpdated field if non-nil, zero value otherwise.

### GetLastUpdatedOk

`func (o *ASPathListRule) GetLastUpdatedOk() (*time.Time, bool)`

GetLastUpdatedOk returns a tuple with the LastUpdated field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastUpdated

`func (o *ASPathListRule) SetLastUpdated(v time.Time)`

SetLastUpdated sets LastUpdated field to given value.

### HasLastUpdated

`func (o *ASPathListRule) HasLastUpdated() bool`

HasLastUpdated returns a boolean if a field has been set.

### SetLastUpdatedNil

`func (o *ASPathListRule) SetLastUpdatedNil(b bool)`

 SetLastUpdatedNil sets the value for LastUpdated to be an explicit nil

### UnsetLastUpdated
`func (o *ASPathListRule) UnsetLastUpdated()`

UnsetLastUpdated ensures that no value is present for LastUpdated, not even an explicit nil
### GetIndex

`func (o *ASPathListRule) GetIndex() int32`

GetIndex returns the Index field if non-nil, zero value otherwise.

### GetIndexOk

`func (o *ASPathListRule) GetIndexOk() (*int32, bool)`

GetIndexOk returns a tuple with the Index field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIndex

`func (o *ASPathListRule) SetIndex(v int32)`

SetIndex sets Index field to given value.


### GetAction

`func (o *ASPathListRule) GetAction() ASPathListRuleAction`

GetAction returns the Action field if non-nil, zero value otherwise.

### GetActionOk

`func (o *ASPathListRule) GetActionOk() (*ASPathListRuleAction, bool)`

GetActionOk returns a tuple with the Action field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAction

`func (o *ASPathListRule) SetAction(v ASPathListRuleAction)`

SetAction sets Action field to given value.


### GetPattern

`func (o *ASPathListRule) GetPattern() string`

GetPattern returns the Pattern field if non-nil, zero value otherwise.

### GetPatternOk

`func (o *ASPathListRule) GetPatternOk() (*string, bool)`

GetPatternOk returns a tuple with the Pattern field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPattern

`func (o *ASPathListRule) SetPattern(v string)`

SetPattern sets Pattern field to given value.


### GetComments

`func (o *ASPathListRule) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *ASPathListRule) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *ASPathListRule) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *ASPathListRule) HasComments() bool`

HasComments returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


