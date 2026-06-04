# BGPSessionRequestLocalAddress

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Address** | **string** |  | 
**Description** | Pointer to **string** |  | [optional] 

## Methods

### NewBGPSessionRequestLocalAddress

`func NewBGPSessionRequestLocalAddress(address string, ) *BGPSessionRequestLocalAddress`

NewBGPSessionRequestLocalAddress instantiates a new BGPSessionRequestLocalAddress object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBGPSessionRequestLocalAddressWithDefaults

`func NewBGPSessionRequestLocalAddressWithDefaults() *BGPSessionRequestLocalAddress`

NewBGPSessionRequestLocalAddressWithDefaults instantiates a new BGPSessionRequestLocalAddress object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAddress

`func (o *BGPSessionRequestLocalAddress) GetAddress() string`

GetAddress returns the Address field if non-nil, zero value otherwise.

### GetAddressOk

`func (o *BGPSessionRequestLocalAddress) GetAddressOk() (*string, bool)`

GetAddressOk returns a tuple with the Address field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddress

`func (o *BGPSessionRequestLocalAddress) SetAddress(v string)`

SetAddress sets Address field to given value.


### GetDescription

`func (o *BGPSessionRequestLocalAddress) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *BGPSessionRequestLocalAddress) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *BGPSessionRequestLocalAddress) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *BGPSessionRequestLocalAddress) HasDescription() bool`

HasDescription returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


