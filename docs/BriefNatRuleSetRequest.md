# BriefNatRuleSetRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**Description** | Pointer to **string** |  | [optional] 
**NatType** | Pointer to [**BriefNatRuleSetNatType**](BriefNatRuleSetNatType.md) |  | [optional] 
**Direction** | Pointer to [**BriefNatRuleSetDirection**](BriefNatRuleSetDirection.md) |  | [optional] 

## Methods

### NewBriefNatRuleSetRequest

`func NewBriefNatRuleSetRequest(name string, ) *BriefNatRuleSetRequest`

NewBriefNatRuleSetRequest instantiates a new BriefNatRuleSetRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBriefNatRuleSetRequestWithDefaults

`func NewBriefNatRuleSetRequestWithDefaults() *BriefNatRuleSetRequest`

NewBriefNatRuleSetRequestWithDefaults instantiates a new BriefNatRuleSetRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *BriefNatRuleSetRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *BriefNatRuleSetRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *BriefNatRuleSetRequest) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *BriefNatRuleSetRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *BriefNatRuleSetRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *BriefNatRuleSetRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *BriefNatRuleSetRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetNatType

`func (o *BriefNatRuleSetRequest) GetNatType() BriefNatRuleSetNatType`

GetNatType returns the NatType field if non-nil, zero value otherwise.

### GetNatTypeOk

`func (o *BriefNatRuleSetRequest) GetNatTypeOk() (*BriefNatRuleSetNatType, bool)`

GetNatTypeOk returns a tuple with the NatType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNatType

`func (o *BriefNatRuleSetRequest) SetNatType(v BriefNatRuleSetNatType)`

SetNatType sets NatType field to given value.

### HasNatType

`func (o *BriefNatRuleSetRequest) HasNatType() bool`

HasNatType returns a boolean if a field has been set.

### GetDirection

`func (o *BriefNatRuleSetRequest) GetDirection() BriefNatRuleSetDirection`

GetDirection returns the Direction field if non-nil, zero value otherwise.

### GetDirectionOk

`func (o *BriefNatRuleSetRequest) GetDirectionOk() (*BriefNatRuleSetDirection, bool)`

GetDirectionOk returns a tuple with the Direction field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDirection

`func (o *BriefNatRuleSetRequest) SetDirection(v BriefNatRuleSetDirection)`

SetDirection sets Direction field to given value.

### HasDirection

`func (o *BriefNatRuleSetRequest) HasDirection() bool`

HasDirection returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


