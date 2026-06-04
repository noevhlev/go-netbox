# BriefNatPool

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | [readonly] 
**Url** | **string** |  | [readonly] 
**Display** | **string** |  | [readonly] 
**Name** | **string** |  | 
**PoolType** | Pointer to [**BriefNatPoolPoolType**](BriefNatPoolPoolType.md) |  | [optional] 
**Status** | Pointer to [**BriefNatPoolStatus**](BriefNatPoolStatus.md) |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**MemberCount** | Pointer to **int32** |  | [optional] [readonly] 

## Methods

### NewBriefNatPool

`func NewBriefNatPool(id int32, url string, display string, name string, ) *BriefNatPool`

NewBriefNatPool instantiates a new BriefNatPool object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBriefNatPoolWithDefaults

`func NewBriefNatPoolWithDefaults() *BriefNatPool`

NewBriefNatPoolWithDefaults instantiates a new BriefNatPool object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *BriefNatPool) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *BriefNatPool) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *BriefNatPool) SetId(v int32)`

SetId sets Id field to given value.


### GetUrl

`func (o *BriefNatPool) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *BriefNatPool) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *BriefNatPool) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetDisplay

`func (o *BriefNatPool) GetDisplay() string`

GetDisplay returns the Display field if non-nil, zero value otherwise.

### GetDisplayOk

`func (o *BriefNatPool) GetDisplayOk() (*string, bool)`

GetDisplayOk returns a tuple with the Display field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplay

`func (o *BriefNatPool) SetDisplay(v string)`

SetDisplay sets Display field to given value.


### GetName

`func (o *BriefNatPool) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *BriefNatPool) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *BriefNatPool) SetName(v string)`

SetName sets Name field to given value.


### GetPoolType

`func (o *BriefNatPool) GetPoolType() BriefNatPoolPoolType`

GetPoolType returns the PoolType field if non-nil, zero value otherwise.

### GetPoolTypeOk

`func (o *BriefNatPool) GetPoolTypeOk() (*BriefNatPoolPoolType, bool)`

GetPoolTypeOk returns a tuple with the PoolType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPoolType

`func (o *BriefNatPool) SetPoolType(v BriefNatPoolPoolType)`

SetPoolType sets PoolType field to given value.

### HasPoolType

`func (o *BriefNatPool) HasPoolType() bool`

HasPoolType returns a boolean if a field has been set.

### GetStatus

`func (o *BriefNatPool) GetStatus() BriefNatPoolStatus`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *BriefNatPool) GetStatusOk() (*BriefNatPoolStatus, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *BriefNatPool) SetStatus(v BriefNatPoolStatus)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *BriefNatPool) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetDescription

`func (o *BriefNatPool) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *BriefNatPool) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *BriefNatPool) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *BriefNatPool) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetMemberCount

`func (o *BriefNatPool) GetMemberCount() int32`

GetMemberCount returns the MemberCount field if non-nil, zero value otherwise.

### GetMemberCountOk

`func (o *BriefNatPool) GetMemberCountOk() (*int32, bool)`

GetMemberCountOk returns a tuple with the MemberCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMemberCount

`func (o *BriefNatPool) SetMemberCount(v int32)`

SetMemberCount sets MemberCount field to given value.

### HasMemberCount

`func (o *BriefNatPool) HasMemberCount() bool`

HasMemberCount returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


