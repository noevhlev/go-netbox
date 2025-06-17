# BriefDelivery

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | [readonly] 
**Url** | **string** |  | [readonly] 
**Display** | **string** |  | [readonly] 
**Name** | **string** |  | 
**Date** | Pointer to **NullableString** | Date when this delivery was made | [optional] 
**Description** | Pointer to **string** |  | [optional] 

## Methods

### NewBriefDelivery

`func NewBriefDelivery(id int32, url string, display string, name string, ) *BriefDelivery`

NewBriefDelivery instantiates a new BriefDelivery object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBriefDeliveryWithDefaults

`func NewBriefDeliveryWithDefaults() *BriefDelivery`

NewBriefDeliveryWithDefaults instantiates a new BriefDelivery object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *BriefDelivery) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *BriefDelivery) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *BriefDelivery) SetId(v int32)`

SetId sets Id field to given value.


### GetUrl

`func (o *BriefDelivery) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *BriefDelivery) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *BriefDelivery) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetDisplay

`func (o *BriefDelivery) GetDisplay() string`

GetDisplay returns the Display field if non-nil, zero value otherwise.

### GetDisplayOk

`func (o *BriefDelivery) GetDisplayOk() (*string, bool)`

GetDisplayOk returns a tuple with the Display field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplay

`func (o *BriefDelivery) SetDisplay(v string)`

SetDisplay sets Display field to given value.


### GetName

`func (o *BriefDelivery) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *BriefDelivery) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *BriefDelivery) SetName(v string)`

SetName sets Name field to given value.


### GetDate

`func (o *BriefDelivery) GetDate() string`

GetDate returns the Date field if non-nil, zero value otherwise.

### GetDateOk

`func (o *BriefDelivery) GetDateOk() (*string, bool)`

GetDateOk returns a tuple with the Date field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDate

`func (o *BriefDelivery) SetDate(v string)`

SetDate sets Date field to given value.

### HasDate

`func (o *BriefDelivery) HasDate() bool`

HasDate returns a boolean if a field has been set.

### SetDateNil

`func (o *BriefDelivery) SetDateNil(b bool)`

 SetDateNil sets the value for Date to be an explicit nil

### UnsetDate
`func (o *BriefDelivery) UnsetDate()`

UnsetDate ensures that no value is present for Date, not even an explicit nil
### GetDescription

`func (o *BriefDelivery) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *BriefDelivery) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *BriefDelivery) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *BriefDelivery) HasDescription() bool`

HasDescription returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


