# NatRuleSetRequest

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
**CustomFields** | Pointer to **map[string]interface{}** |  | [optional] 

## Methods

### NewNatRuleSetRequest

`func NewNatRuleSetRequest(name string, ) *NatRuleSetRequest`

NewNatRuleSetRequest instantiates a new NatRuleSetRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNatRuleSetRequestWithDefaults

`func NewNatRuleSetRequestWithDefaults() *NatRuleSetRequest`

NewNatRuleSetRequestWithDefaults instantiates a new NatRuleSetRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *NatRuleSetRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *NatRuleSetRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *NatRuleSetRequest) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *NatRuleSetRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *NatRuleSetRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *NatRuleSetRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *NatRuleSetRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetNatType

`func (o *NatRuleSetRequest) GetNatType() BriefNatRuleSetNatType`

GetNatType returns the NatType field if non-nil, zero value otherwise.

### GetNatTypeOk

`func (o *NatRuleSetRequest) GetNatTypeOk() (*BriefNatRuleSetNatType, bool)`

GetNatTypeOk returns a tuple with the NatType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNatType

`func (o *NatRuleSetRequest) SetNatType(v BriefNatRuleSetNatType)`

SetNatType sets NatType field to given value.

### HasNatType

`func (o *NatRuleSetRequest) HasNatType() bool`

HasNatType returns a boolean if a field has been set.

### GetDirection

`func (o *NatRuleSetRequest) GetDirection() BriefNatRuleSetDirection`

GetDirection returns the Direction field if non-nil, zero value otherwise.

### GetDirectionOk

`func (o *NatRuleSetRequest) GetDirectionOk() (*BriefNatRuleSetDirection, bool)`

GetDirectionOk returns a tuple with the Direction field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDirection

`func (o *NatRuleSetRequest) SetDirection(v BriefNatRuleSetDirection)`

SetDirection sets Direction field to given value.

### HasDirection

`func (o *NatRuleSetRequest) HasDirection() bool`

HasDirection returns a boolean if a field has been set.

### GetSourceZones

`func (o *NatRuleSetRequest) GetSourceZones() []BriefSecurityZoneRequest`

GetSourceZones returns the SourceZones field if non-nil, zero value otherwise.

### GetSourceZonesOk

`func (o *NatRuleSetRequest) GetSourceZonesOk() (*[]BriefSecurityZoneRequest, bool)`

GetSourceZonesOk returns a tuple with the SourceZones field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceZones

`func (o *NatRuleSetRequest) SetSourceZones(v []BriefSecurityZoneRequest)`

SetSourceZones sets SourceZones field to given value.

### HasSourceZones

`func (o *NatRuleSetRequest) HasSourceZones() bool`

HasSourceZones returns a boolean if a field has been set.

### SetSourceZonesNil

`func (o *NatRuleSetRequest) SetSourceZonesNil(b bool)`

 SetSourceZonesNil sets the value for SourceZones to be an explicit nil

### UnsetSourceZones
`func (o *NatRuleSetRequest) UnsetSourceZones()`

UnsetSourceZones ensures that no value is present for SourceZones, not even an explicit nil
### GetDestinationZones

`func (o *NatRuleSetRequest) GetDestinationZones() []BriefSecurityZoneRequest`

GetDestinationZones returns the DestinationZones field if non-nil, zero value otherwise.

### GetDestinationZonesOk

`func (o *NatRuleSetRequest) GetDestinationZonesOk() (*[]BriefSecurityZoneRequest, bool)`

GetDestinationZonesOk returns a tuple with the DestinationZones field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationZones

`func (o *NatRuleSetRequest) SetDestinationZones(v []BriefSecurityZoneRequest)`

SetDestinationZones sets DestinationZones field to given value.

### HasDestinationZones

`func (o *NatRuleSetRequest) HasDestinationZones() bool`

HasDestinationZones returns a boolean if a field has been set.

### SetDestinationZonesNil

`func (o *NatRuleSetRequest) SetDestinationZonesNil(b bool)`

 SetDestinationZonesNil sets the value for DestinationZones to be an explicit nil

### UnsetDestinationZones
`func (o *NatRuleSetRequest) UnsetDestinationZones()`

UnsetDestinationZones ensures that no value is present for DestinationZones, not even an explicit nil
### GetComments

`func (o *NatRuleSetRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *NatRuleSetRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *NatRuleSetRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *NatRuleSetRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *NatRuleSetRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *NatRuleSetRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *NatRuleSetRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *NatRuleSetRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *NatRuleSetRequest) GetCustomFields() map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *NatRuleSetRequest) GetCustomFieldsOk() (*map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *NatRuleSetRequest) SetCustomFields(v map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *NatRuleSetRequest) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


