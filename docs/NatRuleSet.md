# NatRuleSet

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | [readonly] 
**Url** | **string** |  | [readonly] 
**Display** | **string** |  | [readonly] 
**Name** | **string** |  | 
**Description** | Pointer to **string** |  | [optional] 
**NatType** | Pointer to [**BriefNatRuleSetNatType**](BriefNatRuleSetNatType.md) |  | [optional] 
**Direction** | Pointer to [**BriefNatRuleSetDirection**](BriefNatRuleSetDirection.md) |  | [optional] 
**SourceZones** | Pointer to [**[]BriefSecurityZone**](BriefSecurityZone.md) |  | [optional] 
**DestinationZones** | Pointer to [**[]BriefSecurityZone**](BriefSecurityZone.md) |  | [optional] 
**RuleCount** | **int32** |  | [readonly] 
**Comments** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to [**[]NestedTag**](NestedTag.md) |  | [optional] 
**CustomFields** | Pointer to **map[string]interface{}** |  | [optional] 
**Created** | Pointer to **NullableTime** |  | [optional] [readonly] 
**LastUpdated** | Pointer to **NullableTime** |  | [optional] [readonly] 

## Methods

### NewNatRuleSet

`func NewNatRuleSet(id int32, url string, display string, name string, ruleCount int32, ) *NatRuleSet`

NewNatRuleSet instantiates a new NatRuleSet object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNatRuleSetWithDefaults

`func NewNatRuleSetWithDefaults() *NatRuleSet`

NewNatRuleSetWithDefaults instantiates a new NatRuleSet object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *NatRuleSet) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *NatRuleSet) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *NatRuleSet) SetId(v int32)`

SetId sets Id field to given value.


### GetUrl

`func (o *NatRuleSet) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *NatRuleSet) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *NatRuleSet) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetDisplay

`func (o *NatRuleSet) GetDisplay() string`

GetDisplay returns the Display field if non-nil, zero value otherwise.

### GetDisplayOk

`func (o *NatRuleSet) GetDisplayOk() (*string, bool)`

GetDisplayOk returns a tuple with the Display field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplay

`func (o *NatRuleSet) SetDisplay(v string)`

SetDisplay sets Display field to given value.


### GetName

`func (o *NatRuleSet) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *NatRuleSet) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *NatRuleSet) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *NatRuleSet) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *NatRuleSet) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *NatRuleSet) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *NatRuleSet) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetNatType

`func (o *NatRuleSet) GetNatType() BriefNatRuleSetNatType`

GetNatType returns the NatType field if non-nil, zero value otherwise.

### GetNatTypeOk

`func (o *NatRuleSet) GetNatTypeOk() (*BriefNatRuleSetNatType, bool)`

GetNatTypeOk returns a tuple with the NatType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNatType

`func (o *NatRuleSet) SetNatType(v BriefNatRuleSetNatType)`

SetNatType sets NatType field to given value.

### HasNatType

`func (o *NatRuleSet) HasNatType() bool`

HasNatType returns a boolean if a field has been set.

### GetDirection

`func (o *NatRuleSet) GetDirection() BriefNatRuleSetDirection`

GetDirection returns the Direction field if non-nil, zero value otherwise.

### GetDirectionOk

`func (o *NatRuleSet) GetDirectionOk() (*BriefNatRuleSetDirection, bool)`

GetDirectionOk returns a tuple with the Direction field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDirection

`func (o *NatRuleSet) SetDirection(v BriefNatRuleSetDirection)`

SetDirection sets Direction field to given value.

### HasDirection

`func (o *NatRuleSet) HasDirection() bool`

HasDirection returns a boolean if a field has been set.

### GetSourceZones

`func (o *NatRuleSet) GetSourceZones() []BriefSecurityZone`

GetSourceZones returns the SourceZones field if non-nil, zero value otherwise.

### GetSourceZonesOk

`func (o *NatRuleSet) GetSourceZonesOk() (*[]BriefSecurityZone, bool)`

GetSourceZonesOk returns a tuple with the SourceZones field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceZones

`func (o *NatRuleSet) SetSourceZones(v []BriefSecurityZone)`

SetSourceZones sets SourceZones field to given value.

### HasSourceZones

`func (o *NatRuleSet) HasSourceZones() bool`

HasSourceZones returns a boolean if a field has been set.

### SetSourceZonesNil

`func (o *NatRuleSet) SetSourceZonesNil(b bool)`

 SetSourceZonesNil sets the value for SourceZones to be an explicit nil

### UnsetSourceZones
`func (o *NatRuleSet) UnsetSourceZones()`

UnsetSourceZones ensures that no value is present for SourceZones, not even an explicit nil
### GetDestinationZones

`func (o *NatRuleSet) GetDestinationZones() []BriefSecurityZone`

GetDestinationZones returns the DestinationZones field if non-nil, zero value otherwise.

### GetDestinationZonesOk

`func (o *NatRuleSet) GetDestinationZonesOk() (*[]BriefSecurityZone, bool)`

GetDestinationZonesOk returns a tuple with the DestinationZones field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationZones

`func (o *NatRuleSet) SetDestinationZones(v []BriefSecurityZone)`

SetDestinationZones sets DestinationZones field to given value.

### HasDestinationZones

`func (o *NatRuleSet) HasDestinationZones() bool`

HasDestinationZones returns a boolean if a field has been set.

### SetDestinationZonesNil

`func (o *NatRuleSet) SetDestinationZonesNil(b bool)`

 SetDestinationZonesNil sets the value for DestinationZones to be an explicit nil

### UnsetDestinationZones
`func (o *NatRuleSet) UnsetDestinationZones()`

UnsetDestinationZones ensures that no value is present for DestinationZones, not even an explicit nil
### GetRuleCount

`func (o *NatRuleSet) GetRuleCount() int32`

GetRuleCount returns the RuleCount field if non-nil, zero value otherwise.

### GetRuleCountOk

`func (o *NatRuleSet) GetRuleCountOk() (*int32, bool)`

GetRuleCountOk returns a tuple with the RuleCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRuleCount

`func (o *NatRuleSet) SetRuleCount(v int32)`

SetRuleCount sets RuleCount field to given value.


### GetComments

`func (o *NatRuleSet) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *NatRuleSet) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *NatRuleSet) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *NatRuleSet) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *NatRuleSet) GetTags() []NestedTag`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *NatRuleSet) GetTagsOk() (*[]NestedTag, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *NatRuleSet) SetTags(v []NestedTag)`

SetTags sets Tags field to given value.

### HasTags

`func (o *NatRuleSet) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *NatRuleSet) GetCustomFields() map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *NatRuleSet) GetCustomFieldsOk() (*map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *NatRuleSet) SetCustomFields(v map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *NatRuleSet) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.

### GetCreated

`func (o *NatRuleSet) GetCreated() time.Time`

GetCreated returns the Created field if non-nil, zero value otherwise.

### GetCreatedOk

`func (o *NatRuleSet) GetCreatedOk() (*time.Time, bool)`

GetCreatedOk returns a tuple with the Created field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreated

`func (o *NatRuleSet) SetCreated(v time.Time)`

SetCreated sets Created field to given value.

### HasCreated

`func (o *NatRuleSet) HasCreated() bool`

HasCreated returns a boolean if a field has been set.

### SetCreatedNil

`func (o *NatRuleSet) SetCreatedNil(b bool)`

 SetCreatedNil sets the value for Created to be an explicit nil

### UnsetCreated
`func (o *NatRuleSet) UnsetCreated()`

UnsetCreated ensures that no value is present for Created, not even an explicit nil
### GetLastUpdated

`func (o *NatRuleSet) GetLastUpdated() time.Time`

GetLastUpdated returns the LastUpdated field if non-nil, zero value otherwise.

### GetLastUpdatedOk

`func (o *NatRuleSet) GetLastUpdatedOk() (*time.Time, bool)`

GetLastUpdatedOk returns a tuple with the LastUpdated field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastUpdated

`func (o *NatRuleSet) SetLastUpdated(v time.Time)`

SetLastUpdated sets LastUpdated field to given value.

### HasLastUpdated

`func (o *NatRuleSet) HasLastUpdated() bool`

HasLastUpdated returns a boolean if a field has been set.

### SetLastUpdatedNil

`func (o *NatRuleSet) SetLastUpdatedNil(b bool)`

 SetLastUpdatedNil sets the value for LastUpdated to be an explicit nil

### UnsetLastUpdated
`func (o *NatRuleSet) UnsetLastUpdated()`

UnsetLastUpdated ensures that no value is present for LastUpdated, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


