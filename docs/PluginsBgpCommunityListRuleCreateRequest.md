# PluginsBgpCommunityListRuleCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Description** | Pointer to **string** |  | [optional] 
**CommunityList** | [**CommunityListRuleRequestCommunityList**](CommunityListRuleRequestCommunityList.md) |  | 
**Action** | [**ASPathListRuleAction**](ASPathListRuleAction.md) |  | 
**Community** | Pointer to [**NullableCommunityListRuleRequestCommunity**](CommunityListRuleRequestCommunity.md) |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to [**[]NestedTagRequest**](NestedTagRequest.md) |  | [optional] 
**CustomFields** | Pointer to **map[string]map[string]interface{}** |  | [optional] 

## Methods

### NewPluginsBgpCommunityListRuleCreateRequest

`func NewPluginsBgpCommunityListRuleCreateRequest(communityList CommunityListRuleRequestCommunityList, action ASPathListRuleAction, ) *PluginsBgpCommunityListRuleCreateRequest`

NewPluginsBgpCommunityListRuleCreateRequest instantiates a new PluginsBgpCommunityListRuleCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPluginsBgpCommunityListRuleCreateRequestWithDefaults

`func NewPluginsBgpCommunityListRuleCreateRequestWithDefaults() *PluginsBgpCommunityListRuleCreateRequest`

NewPluginsBgpCommunityListRuleCreateRequestWithDefaults instantiates a new PluginsBgpCommunityListRuleCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDescription

`func (o *PluginsBgpCommunityListRuleCreateRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PluginsBgpCommunityListRuleCreateRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PluginsBgpCommunityListRuleCreateRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PluginsBgpCommunityListRuleCreateRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetCommunityList

`func (o *PluginsBgpCommunityListRuleCreateRequest) GetCommunityList() CommunityListRuleRequestCommunityList`

GetCommunityList returns the CommunityList field if non-nil, zero value otherwise.

### GetCommunityListOk

`func (o *PluginsBgpCommunityListRuleCreateRequest) GetCommunityListOk() (*CommunityListRuleRequestCommunityList, bool)`

GetCommunityListOk returns a tuple with the CommunityList field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCommunityList

`func (o *PluginsBgpCommunityListRuleCreateRequest) SetCommunityList(v CommunityListRuleRequestCommunityList)`

SetCommunityList sets CommunityList field to given value.


### GetAction

`func (o *PluginsBgpCommunityListRuleCreateRequest) GetAction() ASPathListRuleAction`

GetAction returns the Action field if non-nil, zero value otherwise.

### GetActionOk

`func (o *PluginsBgpCommunityListRuleCreateRequest) GetActionOk() (*ASPathListRuleAction, bool)`

GetActionOk returns a tuple with the Action field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAction

`func (o *PluginsBgpCommunityListRuleCreateRequest) SetAction(v ASPathListRuleAction)`

SetAction sets Action field to given value.


### GetCommunity

`func (o *PluginsBgpCommunityListRuleCreateRequest) GetCommunity() CommunityListRuleRequestCommunity`

GetCommunity returns the Community field if non-nil, zero value otherwise.

### GetCommunityOk

`func (o *PluginsBgpCommunityListRuleCreateRequest) GetCommunityOk() (*CommunityListRuleRequestCommunity, bool)`

GetCommunityOk returns a tuple with the Community field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCommunity

`func (o *PluginsBgpCommunityListRuleCreateRequest) SetCommunity(v CommunityListRuleRequestCommunity)`

SetCommunity sets Community field to given value.

### HasCommunity

`func (o *PluginsBgpCommunityListRuleCreateRequest) HasCommunity() bool`

HasCommunity returns a boolean if a field has been set.

### SetCommunityNil

`func (o *PluginsBgpCommunityListRuleCreateRequest) SetCommunityNil(b bool)`

 SetCommunityNil sets the value for Community to be an explicit nil

### UnsetCommunity
`func (o *PluginsBgpCommunityListRuleCreateRequest) UnsetCommunity()`

UnsetCommunity ensures that no value is present for Community, not even an explicit nil
### GetComments

`func (o *PluginsBgpCommunityListRuleCreateRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *PluginsBgpCommunityListRuleCreateRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *PluginsBgpCommunityListRuleCreateRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *PluginsBgpCommunityListRuleCreateRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *PluginsBgpCommunityListRuleCreateRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *PluginsBgpCommunityListRuleCreateRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *PluginsBgpCommunityListRuleCreateRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *PluginsBgpCommunityListRuleCreateRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *PluginsBgpCommunityListRuleCreateRequest) GetCustomFields() map[string]map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *PluginsBgpCommunityListRuleCreateRequest) GetCustomFieldsOk() (*map[string]map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *PluginsBgpCommunityListRuleCreateRequest) SetCustomFields(v map[string]map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *PluginsBgpCommunityListRuleCreateRequest) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


