# PluginsBgpRoutingPolicyRuleCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Index** | **int32** |  | 
**Action** | [**ASPathListRuleAction**](ASPathListRuleAction.md) |  | 
**MatchIpAddress** | Pointer to **[]int32** |  | [optional] 
**RoutingPolicy** | [**PatchedRoutingPolicyRuleRequestRoutingPolicy**](PatchedRoutingPolicyRuleRequestRoutingPolicy.md) |  | 
**MatchCommunity** | Pointer to **[]int32** |  | [optional] 
**MatchCommunityList** | Pointer to **[]int32** |  | [optional] 
**MatchAspathList** | Pointer to **[]int32** |  | [optional] 
**MatchCustom** | Pointer to **interface{}** |  | [optional] 
**SetActions** | Pointer to **interface{}** |  | [optional] 
**MatchIpv6Address** | Pointer to **[]int32** |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**ContinueEntry** | Pointer to **NullableInt32** |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to [**[]NestedTagRequest**](NestedTagRequest.md) |  | [optional] 
**CustomFields** | Pointer to **map[string]map[string]interface{}** |  | [optional] 

## Methods

### NewPluginsBgpRoutingPolicyRuleCreateRequest

`func NewPluginsBgpRoutingPolicyRuleCreateRequest(index int32, action ASPathListRuleAction, routingPolicy PatchedRoutingPolicyRuleRequestRoutingPolicy, ) *PluginsBgpRoutingPolicyRuleCreateRequest`

NewPluginsBgpRoutingPolicyRuleCreateRequest instantiates a new PluginsBgpRoutingPolicyRuleCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPluginsBgpRoutingPolicyRuleCreateRequestWithDefaults

`func NewPluginsBgpRoutingPolicyRuleCreateRequestWithDefaults() *PluginsBgpRoutingPolicyRuleCreateRequest`

NewPluginsBgpRoutingPolicyRuleCreateRequestWithDefaults instantiates a new PluginsBgpRoutingPolicyRuleCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetIndex

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) GetIndex() int32`

GetIndex returns the Index field if non-nil, zero value otherwise.

### GetIndexOk

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) GetIndexOk() (*int32, bool)`

GetIndexOk returns a tuple with the Index field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIndex

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) SetIndex(v int32)`

SetIndex sets Index field to given value.


### GetAction

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) GetAction() ASPathListRuleAction`

GetAction returns the Action field if non-nil, zero value otherwise.

### GetActionOk

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) GetActionOk() (*ASPathListRuleAction, bool)`

GetActionOk returns a tuple with the Action field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAction

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) SetAction(v ASPathListRuleAction)`

SetAction sets Action field to given value.


### GetMatchIpAddress

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) GetMatchIpAddress() []*int32`

GetMatchIpAddress returns the MatchIpAddress field if non-nil, zero value otherwise.

### GetMatchIpAddressOk

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) GetMatchIpAddressOk() (*[]*int32, bool)`

GetMatchIpAddressOk returns a tuple with the MatchIpAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMatchIpAddress

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) SetMatchIpAddress(v []*int32)`

SetMatchIpAddress sets MatchIpAddress field to given value.

### HasMatchIpAddress

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) HasMatchIpAddress() bool`

HasMatchIpAddress returns a boolean if a field has been set.

### GetRoutingPolicy

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) GetRoutingPolicy() PatchedRoutingPolicyRuleRequestRoutingPolicy`

GetRoutingPolicy returns the RoutingPolicy field if non-nil, zero value otherwise.

### GetRoutingPolicyOk

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) GetRoutingPolicyOk() (*PatchedRoutingPolicyRuleRequestRoutingPolicy, bool)`

GetRoutingPolicyOk returns a tuple with the RoutingPolicy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRoutingPolicy

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) SetRoutingPolicy(v PatchedRoutingPolicyRuleRequestRoutingPolicy)`

SetRoutingPolicy sets RoutingPolicy field to given value.


### GetMatchCommunity

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) GetMatchCommunity() []*int32`

GetMatchCommunity returns the MatchCommunity field if non-nil, zero value otherwise.

### GetMatchCommunityOk

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) GetMatchCommunityOk() (*[]*int32, bool)`

GetMatchCommunityOk returns a tuple with the MatchCommunity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMatchCommunity

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) SetMatchCommunity(v []*int32)`

SetMatchCommunity sets MatchCommunity field to given value.

### HasMatchCommunity

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) HasMatchCommunity() bool`

HasMatchCommunity returns a boolean if a field has been set.

### GetMatchCommunityList

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) GetMatchCommunityList() []*int32`

GetMatchCommunityList returns the MatchCommunityList field if non-nil, zero value otherwise.

### GetMatchCommunityListOk

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) GetMatchCommunityListOk() (*[]*int32, bool)`

GetMatchCommunityListOk returns a tuple with the MatchCommunityList field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMatchCommunityList

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) SetMatchCommunityList(v []*int32)`

SetMatchCommunityList sets MatchCommunityList field to given value.

### HasMatchCommunityList

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) HasMatchCommunityList() bool`

HasMatchCommunityList returns a boolean if a field has been set.

### GetMatchAspathList

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) GetMatchAspathList() []*int32`

GetMatchAspathList returns the MatchAspathList field if non-nil, zero value otherwise.

### GetMatchAspathListOk

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) GetMatchAspathListOk() (*[]*int32, bool)`

GetMatchAspathListOk returns a tuple with the MatchAspathList field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMatchAspathList

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) SetMatchAspathList(v []*int32)`

SetMatchAspathList sets MatchAspathList field to given value.

### HasMatchAspathList

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) HasMatchAspathList() bool`

HasMatchAspathList returns a boolean if a field has been set.

### GetMatchCustom

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) GetMatchCustom() interface{}`

GetMatchCustom returns the MatchCustom field if non-nil, zero value otherwise.

### GetMatchCustomOk

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) GetMatchCustomOk() (*interface{}, bool)`

GetMatchCustomOk returns a tuple with the MatchCustom field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMatchCustom

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) SetMatchCustom(v interface{})`

SetMatchCustom sets MatchCustom field to given value.

### HasMatchCustom

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) HasMatchCustom() bool`

HasMatchCustom returns a boolean if a field has been set.

### SetMatchCustomNil

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) SetMatchCustomNil(b bool)`

 SetMatchCustomNil sets the value for MatchCustom to be an explicit nil

### UnsetMatchCustom
`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) UnsetMatchCustom()`

UnsetMatchCustom ensures that no value is present for MatchCustom, not even an explicit nil
### GetSetActions

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) GetSetActions() interface{}`

GetSetActions returns the SetActions field if non-nil, zero value otherwise.

### GetSetActionsOk

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) GetSetActionsOk() (*interface{}, bool)`

GetSetActionsOk returns a tuple with the SetActions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSetActions

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) SetSetActions(v interface{})`

SetSetActions sets SetActions field to given value.

### HasSetActions

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) HasSetActions() bool`

HasSetActions returns a boolean if a field has been set.

### SetSetActionsNil

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) SetSetActionsNil(b bool)`

 SetSetActionsNil sets the value for SetActions to be an explicit nil

### UnsetSetActions
`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) UnsetSetActions()`

UnsetSetActions ensures that no value is present for SetActions, not even an explicit nil
### GetMatchIpv6Address

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) GetMatchIpv6Address() []*int32`

GetMatchIpv6Address returns the MatchIpv6Address field if non-nil, zero value otherwise.

### GetMatchIpv6AddressOk

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) GetMatchIpv6AddressOk() (*[]*int32, bool)`

GetMatchIpv6AddressOk returns a tuple with the MatchIpv6Address field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMatchIpv6Address

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) SetMatchIpv6Address(v []*int32)`

SetMatchIpv6Address sets MatchIpv6Address field to given value.

### HasMatchIpv6Address

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) HasMatchIpv6Address() bool`

HasMatchIpv6Address returns a boolean if a field has been set.

### GetDescription

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetContinueEntry

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) GetContinueEntry() int32`

GetContinueEntry returns the ContinueEntry field if non-nil, zero value otherwise.

### GetContinueEntryOk

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) GetContinueEntryOk() (*int32, bool)`

GetContinueEntryOk returns a tuple with the ContinueEntry field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContinueEntry

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) SetContinueEntry(v int32)`

SetContinueEntry sets ContinueEntry field to given value.

### HasContinueEntry

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) HasContinueEntry() bool`

HasContinueEntry returns a boolean if a field has been set.

### SetContinueEntryNil

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) SetContinueEntryNil(b bool)`

 SetContinueEntryNil sets the value for ContinueEntry to be an explicit nil

### UnsetContinueEntry
`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) UnsetContinueEntry()`

UnsetContinueEntry ensures that no value is present for ContinueEntry, not even an explicit nil
### GetComments

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) GetCustomFields() map[string]map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) GetCustomFieldsOk() (*map[string]map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) SetCustomFields(v map[string]map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *PluginsBgpRoutingPolicyRuleCreateRequest) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


