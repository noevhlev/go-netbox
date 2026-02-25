# PluginsBgpPrefixListRuleCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Description** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to [**[]NestedTagRequest**](NestedTagRequest.md) |  | [optional] 
**CustomFields** | Pointer to **map[string]map[string]interface{}** |  | [optional] 
**PrefixList** | [**PatchedPrefixListRuleRequestPrefixList**](PatchedPrefixListRuleRequestPrefixList.md) |  | 
**Index** | **int32** |  | 
**Action** | [**ASPathListRuleAction**](ASPathListRuleAction.md) |  | 
**PrefixCustom** | Pointer to **NullableString** |  | [optional] 
**Ge** | Pointer to **NullableInt32** |  | [optional] 
**Le** | Pointer to **NullableInt32** |  | [optional] 
**Prefix** | Pointer to [**NullablePatchedPrefixListRuleRequestPrefix**](PatchedPrefixListRuleRequestPrefix.md) |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 

## Methods

### NewPluginsBgpPrefixListRuleCreateRequest

`func NewPluginsBgpPrefixListRuleCreateRequest(prefixList PatchedPrefixListRuleRequestPrefixList, index int32, action ASPathListRuleAction, ) *PluginsBgpPrefixListRuleCreateRequest`

NewPluginsBgpPrefixListRuleCreateRequest instantiates a new PluginsBgpPrefixListRuleCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPluginsBgpPrefixListRuleCreateRequestWithDefaults

`func NewPluginsBgpPrefixListRuleCreateRequestWithDefaults() *PluginsBgpPrefixListRuleCreateRequest`

NewPluginsBgpPrefixListRuleCreateRequestWithDefaults instantiates a new PluginsBgpPrefixListRuleCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDescription

`func (o *PluginsBgpPrefixListRuleCreateRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PluginsBgpPrefixListRuleCreateRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PluginsBgpPrefixListRuleCreateRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PluginsBgpPrefixListRuleCreateRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetTags

`func (o *PluginsBgpPrefixListRuleCreateRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *PluginsBgpPrefixListRuleCreateRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *PluginsBgpPrefixListRuleCreateRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *PluginsBgpPrefixListRuleCreateRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *PluginsBgpPrefixListRuleCreateRequest) GetCustomFields() map[string]map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *PluginsBgpPrefixListRuleCreateRequest) GetCustomFieldsOk() (*map[string]map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *PluginsBgpPrefixListRuleCreateRequest) SetCustomFields(v map[string]map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *PluginsBgpPrefixListRuleCreateRequest) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.

### GetPrefixList

`func (o *PluginsBgpPrefixListRuleCreateRequest) GetPrefixList() PatchedPrefixListRuleRequestPrefixList`

GetPrefixList returns the PrefixList field if non-nil, zero value otherwise.

### GetPrefixListOk

`func (o *PluginsBgpPrefixListRuleCreateRequest) GetPrefixListOk() (*PatchedPrefixListRuleRequestPrefixList, bool)`

GetPrefixListOk returns a tuple with the PrefixList field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrefixList

`func (o *PluginsBgpPrefixListRuleCreateRequest) SetPrefixList(v PatchedPrefixListRuleRequestPrefixList)`

SetPrefixList sets PrefixList field to given value.


### GetIndex

`func (o *PluginsBgpPrefixListRuleCreateRequest) GetIndex() int32`

GetIndex returns the Index field if non-nil, zero value otherwise.

### GetIndexOk

`func (o *PluginsBgpPrefixListRuleCreateRequest) GetIndexOk() (*int32, bool)`

GetIndexOk returns a tuple with the Index field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIndex

`func (o *PluginsBgpPrefixListRuleCreateRequest) SetIndex(v int32)`

SetIndex sets Index field to given value.


### GetAction

`func (o *PluginsBgpPrefixListRuleCreateRequest) GetAction() ASPathListRuleAction`

GetAction returns the Action field if non-nil, zero value otherwise.

### GetActionOk

`func (o *PluginsBgpPrefixListRuleCreateRequest) GetActionOk() (*ASPathListRuleAction, bool)`

GetActionOk returns a tuple with the Action field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAction

`func (o *PluginsBgpPrefixListRuleCreateRequest) SetAction(v ASPathListRuleAction)`

SetAction sets Action field to given value.


### GetPrefixCustom

`func (o *PluginsBgpPrefixListRuleCreateRequest) GetPrefixCustom() string`

GetPrefixCustom returns the PrefixCustom field if non-nil, zero value otherwise.

### GetPrefixCustomOk

`func (o *PluginsBgpPrefixListRuleCreateRequest) GetPrefixCustomOk() (*string, bool)`

GetPrefixCustomOk returns a tuple with the PrefixCustom field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrefixCustom

`func (o *PluginsBgpPrefixListRuleCreateRequest) SetPrefixCustom(v string)`

SetPrefixCustom sets PrefixCustom field to given value.

### HasPrefixCustom

`func (o *PluginsBgpPrefixListRuleCreateRequest) HasPrefixCustom() bool`

HasPrefixCustom returns a boolean if a field has been set.

### SetPrefixCustomNil

`func (o *PluginsBgpPrefixListRuleCreateRequest) SetPrefixCustomNil(b bool)`

 SetPrefixCustomNil sets the value for PrefixCustom to be an explicit nil

### UnsetPrefixCustom
`func (o *PluginsBgpPrefixListRuleCreateRequest) UnsetPrefixCustom()`

UnsetPrefixCustom ensures that no value is present for PrefixCustom, not even an explicit nil
### GetGe

`func (o *PluginsBgpPrefixListRuleCreateRequest) GetGe() int32`

GetGe returns the Ge field if non-nil, zero value otherwise.

### GetGeOk

`func (o *PluginsBgpPrefixListRuleCreateRequest) GetGeOk() (*int32, bool)`

GetGeOk returns a tuple with the Ge field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGe

`func (o *PluginsBgpPrefixListRuleCreateRequest) SetGe(v int32)`

SetGe sets Ge field to given value.

### HasGe

`func (o *PluginsBgpPrefixListRuleCreateRequest) HasGe() bool`

HasGe returns a boolean if a field has been set.

### SetGeNil

`func (o *PluginsBgpPrefixListRuleCreateRequest) SetGeNil(b bool)`

 SetGeNil sets the value for Ge to be an explicit nil

### UnsetGe
`func (o *PluginsBgpPrefixListRuleCreateRequest) UnsetGe()`

UnsetGe ensures that no value is present for Ge, not even an explicit nil
### GetLe

`func (o *PluginsBgpPrefixListRuleCreateRequest) GetLe() int32`

GetLe returns the Le field if non-nil, zero value otherwise.

### GetLeOk

`func (o *PluginsBgpPrefixListRuleCreateRequest) GetLeOk() (*int32, bool)`

GetLeOk returns a tuple with the Le field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLe

`func (o *PluginsBgpPrefixListRuleCreateRequest) SetLe(v int32)`

SetLe sets Le field to given value.

### HasLe

`func (o *PluginsBgpPrefixListRuleCreateRequest) HasLe() bool`

HasLe returns a boolean if a field has been set.

### SetLeNil

`func (o *PluginsBgpPrefixListRuleCreateRequest) SetLeNil(b bool)`

 SetLeNil sets the value for Le to be an explicit nil

### UnsetLe
`func (o *PluginsBgpPrefixListRuleCreateRequest) UnsetLe()`

UnsetLe ensures that no value is present for Le, not even an explicit nil
### GetPrefix

`func (o *PluginsBgpPrefixListRuleCreateRequest) GetPrefix() PatchedPrefixListRuleRequestPrefix`

GetPrefix returns the Prefix field if non-nil, zero value otherwise.

### GetPrefixOk

`func (o *PluginsBgpPrefixListRuleCreateRequest) GetPrefixOk() (*PatchedPrefixListRuleRequestPrefix, bool)`

GetPrefixOk returns a tuple with the Prefix field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrefix

`func (o *PluginsBgpPrefixListRuleCreateRequest) SetPrefix(v PatchedPrefixListRuleRequestPrefix)`

SetPrefix sets Prefix field to given value.

### HasPrefix

`func (o *PluginsBgpPrefixListRuleCreateRequest) HasPrefix() bool`

HasPrefix returns a boolean if a field has been set.

### SetPrefixNil

`func (o *PluginsBgpPrefixListRuleCreateRequest) SetPrefixNil(b bool)`

 SetPrefixNil sets the value for Prefix to be an explicit nil

### UnsetPrefix
`func (o *PluginsBgpPrefixListRuleCreateRequest) UnsetPrefix()`

UnsetPrefix ensures that no value is present for Prefix, not even an explicit nil
### GetComments

`func (o *PluginsBgpPrefixListRuleCreateRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *PluginsBgpPrefixListRuleCreateRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *PluginsBgpPrefixListRuleCreateRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *PluginsBgpPrefixListRuleCreateRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


