# BriefFirewallFilterRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**Family** | Pointer to [**NullableBriefFirewallFilterFamily**](BriefFirewallFilterFamily.md) |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 

## Methods

### NewBriefFirewallFilterRequest

`func NewBriefFirewallFilterRequest(name string, ) *BriefFirewallFilterRequest`

NewBriefFirewallFilterRequest instantiates a new BriefFirewallFilterRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBriefFirewallFilterRequestWithDefaults

`func NewBriefFirewallFilterRequestWithDefaults() *BriefFirewallFilterRequest`

NewBriefFirewallFilterRequestWithDefaults instantiates a new BriefFirewallFilterRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *BriefFirewallFilterRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *BriefFirewallFilterRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *BriefFirewallFilterRequest) SetName(v string)`

SetName sets Name field to given value.


### GetFamily

`func (o *BriefFirewallFilterRequest) GetFamily() BriefFirewallFilterFamily`

GetFamily returns the Family field if non-nil, zero value otherwise.

### GetFamilyOk

`func (o *BriefFirewallFilterRequest) GetFamilyOk() (*BriefFirewallFilterFamily, bool)`

GetFamilyOk returns a tuple with the Family field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFamily

`func (o *BriefFirewallFilterRequest) SetFamily(v BriefFirewallFilterFamily)`

SetFamily sets Family field to given value.

### HasFamily

`func (o *BriefFirewallFilterRequest) HasFamily() bool`

HasFamily returns a boolean if a field has been set.

### SetFamilyNil

`func (o *BriefFirewallFilterRequest) SetFamilyNil(b bool)`

 SetFamilyNil sets the value for Family to be an explicit nil

### UnsetFamily
`func (o *BriefFirewallFilterRequest) UnsetFamily()`

UnsetFamily ensures that no value is present for Family, not even an explicit nil
### GetDescription

`func (o *BriefFirewallFilterRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *BriefFirewallFilterRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *BriefFirewallFilterRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *BriefFirewallFilterRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


