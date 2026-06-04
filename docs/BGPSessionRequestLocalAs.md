# BGPSessionRequestLocalAs

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Asn** | **int64** | 16- or 32-bit autonomous system number | 
**Description** | Pointer to **string** |  | [optional] 

## Methods

### NewBGPSessionRequestLocalAs

`func NewBGPSessionRequestLocalAs(asn int64, ) *BGPSessionRequestLocalAs`

NewBGPSessionRequestLocalAs instantiates a new BGPSessionRequestLocalAs object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBGPSessionRequestLocalAsWithDefaults

`func NewBGPSessionRequestLocalAsWithDefaults() *BGPSessionRequestLocalAs`

NewBGPSessionRequestLocalAsWithDefaults instantiates a new BGPSessionRequestLocalAs object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAsn

`func (o *BGPSessionRequestLocalAs) GetAsn() int64`

GetAsn returns the Asn field if non-nil, zero value otherwise.

### GetAsnOk

`func (o *BGPSessionRequestLocalAs) GetAsnOk() (*int64, bool)`

GetAsnOk returns a tuple with the Asn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAsn

`func (o *BGPSessionRequestLocalAs) SetAsn(v int64)`

SetAsn sets Asn field to given value.


### GetDescription

`func (o *BGPSessionRequestLocalAs) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *BGPSessionRequestLocalAs) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *BGPSessionRequestLocalAs) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *BGPSessionRequestLocalAs) HasDescription() bool`

HasDescription returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


