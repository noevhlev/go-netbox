# BriefSecurityZone

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | [readonly] 
**Url** | **string** |  | [readonly] 
**Display** | **string** |  | [readonly] 
**Name** | **string** |  | 
**Identifier** | Pointer to **NullableString** |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**SourcePolicyCount** | **int32** |  | [readonly] 
**DestinationPolicyCount** | **int32** |  | [readonly] 

## Methods

### NewBriefSecurityZone

`func NewBriefSecurityZone(id int32, url string, display string, name string, sourcePolicyCount int32, destinationPolicyCount int32, ) *BriefSecurityZone`

NewBriefSecurityZone instantiates a new BriefSecurityZone object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBriefSecurityZoneWithDefaults

`func NewBriefSecurityZoneWithDefaults() *BriefSecurityZone`

NewBriefSecurityZoneWithDefaults instantiates a new BriefSecurityZone object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *BriefSecurityZone) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *BriefSecurityZone) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *BriefSecurityZone) SetId(v int32)`

SetId sets Id field to given value.


### GetUrl

`func (o *BriefSecurityZone) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *BriefSecurityZone) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *BriefSecurityZone) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetDisplay

`func (o *BriefSecurityZone) GetDisplay() string`

GetDisplay returns the Display field if non-nil, zero value otherwise.

### GetDisplayOk

`func (o *BriefSecurityZone) GetDisplayOk() (*string, bool)`

GetDisplayOk returns a tuple with the Display field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplay

`func (o *BriefSecurityZone) SetDisplay(v string)`

SetDisplay sets Display field to given value.


### GetName

`func (o *BriefSecurityZone) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *BriefSecurityZone) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *BriefSecurityZone) SetName(v string)`

SetName sets Name field to given value.


### GetIdentifier

`func (o *BriefSecurityZone) GetIdentifier() string`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *BriefSecurityZone) GetIdentifierOk() (*string, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *BriefSecurityZone) SetIdentifier(v string)`

SetIdentifier sets Identifier field to given value.

### HasIdentifier

`func (o *BriefSecurityZone) HasIdentifier() bool`

HasIdentifier returns a boolean if a field has been set.

### SetIdentifierNil

`func (o *BriefSecurityZone) SetIdentifierNil(b bool)`

 SetIdentifierNil sets the value for Identifier to be an explicit nil

### UnsetIdentifier
`func (o *BriefSecurityZone) UnsetIdentifier()`

UnsetIdentifier ensures that no value is present for Identifier, not even an explicit nil
### GetDescription

`func (o *BriefSecurityZone) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *BriefSecurityZone) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *BriefSecurityZone) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *BriefSecurityZone) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetSourcePolicyCount

`func (o *BriefSecurityZone) GetSourcePolicyCount() int32`

GetSourcePolicyCount returns the SourcePolicyCount field if non-nil, zero value otherwise.

### GetSourcePolicyCountOk

`func (o *BriefSecurityZone) GetSourcePolicyCountOk() (*int32, bool)`

GetSourcePolicyCountOk returns a tuple with the SourcePolicyCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourcePolicyCount

`func (o *BriefSecurityZone) SetSourcePolicyCount(v int32)`

SetSourcePolicyCount sets SourcePolicyCount field to given value.


### GetDestinationPolicyCount

`func (o *BriefSecurityZone) GetDestinationPolicyCount() int32`

GetDestinationPolicyCount returns the DestinationPolicyCount field if non-nil, zero value otherwise.

### GetDestinationPolicyCountOk

`func (o *BriefSecurityZone) GetDestinationPolicyCountOk() (*int32, bool)`

GetDestinationPolicyCountOk returns a tuple with the DestinationPolicyCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationPolicyCount

`func (o *BriefSecurityZone) SetDestinationPolicyCount(v int32)`

SetDestinationPolicyCount sets DestinationPolicyCount field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


