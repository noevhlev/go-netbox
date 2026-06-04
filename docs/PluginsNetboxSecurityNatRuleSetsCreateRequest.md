# PluginsNetboxSecurityNatRuleSetsCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**Description** | Pointer to **string** |  | [optional] 
**NatType** | Pointer to [**BriefNatRuleSetNatType**](BriefNatRuleSetNatType.md) |  | [optional] 
**Direction** | Pointer to [**BriefNatRuleSetDirection**](BriefNatRuleSetDirection.md) |  | [optional] 
**SourceZones** | Pointer to [**[]BriefSecurityZoneRequest**](BriefSecurityZoneRequest.md) |  | [optional] 
**DestinationZones** | Pointer to [**[]BriefSecurityZoneRequest**](BriefSecurityZoneRequest.md) |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to [**[]NestedTagRequest**](NestedTagRequest.md) |  | [optional] 
**CustomFields** | Pointer to **map[string]map[string]interface{}** |  | [optional] 

## Methods

### NewPluginsNetboxSecurityNatRuleSetsCreateRequest

`func NewPluginsNetboxSecurityNatRuleSetsCreateRequest(name string, ) *PluginsNetboxSecurityNatRuleSetsCreateRequest`

NewPluginsNetboxSecurityNatRuleSetsCreateRequest instantiates a new PluginsNetboxSecurityNatRuleSetsCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPluginsNetboxSecurityNatRuleSetsCreateRequestWithDefaults

`func NewPluginsNetboxSecurityNatRuleSetsCreateRequestWithDefaults() *PluginsNetboxSecurityNatRuleSetsCreateRequest`

NewPluginsNetboxSecurityNatRuleSetsCreateRequestWithDefaults instantiates a new PluginsNetboxSecurityNatRuleSetsCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetNatType

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) GetNatType() BriefNatRuleSetNatType`

GetNatType returns the NatType field if non-nil, zero value otherwise.

### GetNatTypeOk

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) GetNatTypeOk() (*BriefNatRuleSetNatType, bool)`

GetNatTypeOk returns a tuple with the NatType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNatType

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) SetNatType(v BriefNatRuleSetNatType)`

SetNatType sets NatType field to given value.

### HasNatType

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) HasNatType() bool`

HasNatType returns a boolean if a field has been set.

### GetDirection

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) GetDirection() BriefNatRuleSetDirection`

GetDirection returns the Direction field if non-nil, zero value otherwise.

### GetDirectionOk

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) GetDirectionOk() (*BriefNatRuleSetDirection, bool)`

GetDirectionOk returns a tuple with the Direction field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDirection

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) SetDirection(v BriefNatRuleSetDirection)`

SetDirection sets Direction field to given value.

### HasDirection

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) HasDirection() bool`

HasDirection returns a boolean if a field has been set.

### GetSourceZones

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) GetSourceZones() []BriefSecurityZoneRequest`

GetSourceZones returns the SourceZones field if non-nil, zero value otherwise.

### GetSourceZonesOk

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) GetSourceZonesOk() (*[]BriefSecurityZoneRequest, bool)`

GetSourceZonesOk returns a tuple with the SourceZones field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceZones

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) SetSourceZones(v []BriefSecurityZoneRequest)`

SetSourceZones sets SourceZones field to given value.

### HasSourceZones

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) HasSourceZones() bool`

HasSourceZones returns a boolean if a field has been set.

### SetSourceZonesNil

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) SetSourceZonesNil(b bool)`

 SetSourceZonesNil sets the value for SourceZones to be an explicit nil

### UnsetSourceZones
`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) UnsetSourceZones()`

UnsetSourceZones ensures that no value is present for SourceZones, not even an explicit nil
### GetDestinationZones

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) GetDestinationZones() []BriefSecurityZoneRequest`

GetDestinationZones returns the DestinationZones field if non-nil, zero value otherwise.

### GetDestinationZonesOk

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) GetDestinationZonesOk() (*[]BriefSecurityZoneRequest, bool)`

GetDestinationZonesOk returns a tuple with the DestinationZones field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationZones

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) SetDestinationZones(v []BriefSecurityZoneRequest)`

SetDestinationZones sets DestinationZones field to given value.

### HasDestinationZones

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) HasDestinationZones() bool`

HasDestinationZones returns a boolean if a field has been set.

### SetDestinationZonesNil

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) SetDestinationZonesNil(b bool)`

 SetDestinationZonesNil sets the value for DestinationZones to be an explicit nil

### UnsetDestinationZones
`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) UnsetDestinationZones()`

UnsetDestinationZones ensures that no value is present for DestinationZones, not even an explicit nil
### GetComments

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) GetCustomFields() map[string]map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) GetCustomFieldsOk() (*map[string]map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) SetCustomFields(v map[string]map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *PluginsNetboxSecurityNatRuleSetsCreateRequest) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


