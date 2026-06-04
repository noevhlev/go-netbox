# PaginatedFirewallRuleThenSettingList

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Count** | **int32** |  | 
**Next** | Pointer to **NullableString** |  | [optional] 
**Previous** | Pointer to **NullableString** |  | [optional] 
**Results** | [**[]FirewallRuleThenSetting**](FirewallRuleThenSetting.md) |  | 

## Methods

### NewPaginatedFirewallRuleThenSettingList

`func NewPaginatedFirewallRuleThenSettingList(count int32, results []FirewallRuleThenSetting, ) *PaginatedFirewallRuleThenSettingList`

NewPaginatedFirewallRuleThenSettingList instantiates a new PaginatedFirewallRuleThenSettingList object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPaginatedFirewallRuleThenSettingListWithDefaults

`func NewPaginatedFirewallRuleThenSettingListWithDefaults() *PaginatedFirewallRuleThenSettingList`

NewPaginatedFirewallRuleThenSettingListWithDefaults instantiates a new PaginatedFirewallRuleThenSettingList object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCount

`func (o *PaginatedFirewallRuleThenSettingList) GetCount() int32`

GetCount returns the Count field if non-nil, zero value otherwise.

### GetCountOk

`func (o *PaginatedFirewallRuleThenSettingList) GetCountOk() (*int32, bool)`

GetCountOk returns a tuple with the Count field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCount

`func (o *PaginatedFirewallRuleThenSettingList) SetCount(v int32)`

SetCount sets Count field to given value.


### GetNext

`func (o *PaginatedFirewallRuleThenSettingList) GetNext() string`

GetNext returns the Next field if non-nil, zero value otherwise.

### GetNextOk

`func (o *PaginatedFirewallRuleThenSettingList) GetNextOk() (*string, bool)`

GetNextOk returns a tuple with the Next field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNext

`func (o *PaginatedFirewallRuleThenSettingList) SetNext(v string)`

SetNext sets Next field to given value.

### HasNext

`func (o *PaginatedFirewallRuleThenSettingList) HasNext() bool`

HasNext returns a boolean if a field has been set.

### SetNextNil

`func (o *PaginatedFirewallRuleThenSettingList) SetNextNil(b bool)`

 SetNextNil sets the value for Next to be an explicit nil

### UnsetNext
`func (o *PaginatedFirewallRuleThenSettingList) UnsetNext()`

UnsetNext ensures that no value is present for Next, not even an explicit nil
### GetPrevious

`func (o *PaginatedFirewallRuleThenSettingList) GetPrevious() string`

GetPrevious returns the Previous field if non-nil, zero value otherwise.

### GetPreviousOk

`func (o *PaginatedFirewallRuleThenSettingList) GetPreviousOk() (*string, bool)`

GetPreviousOk returns a tuple with the Previous field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrevious

`func (o *PaginatedFirewallRuleThenSettingList) SetPrevious(v string)`

SetPrevious sets Previous field to given value.

### HasPrevious

`func (o *PaginatedFirewallRuleThenSettingList) HasPrevious() bool`

HasPrevious returns a boolean if a field has been set.

### SetPreviousNil

`func (o *PaginatedFirewallRuleThenSettingList) SetPreviousNil(b bool)`

 SetPreviousNil sets the value for Previous to be an explicit nil

### UnsetPrevious
`func (o *PaginatedFirewallRuleThenSettingList) UnsetPrevious()`

UnsetPrevious ensures that no value is present for Previous, not even an explicit nil
### GetResults

`func (o *PaginatedFirewallRuleThenSettingList) GetResults() []FirewallRuleThenSetting`

GetResults returns the Results field if non-nil, zero value otherwise.

### GetResultsOk

`func (o *PaginatedFirewallRuleThenSettingList) GetResultsOk() (*[]FirewallRuleThenSetting, bool)`

GetResultsOk returns a tuple with the Results field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResults

`func (o *PaginatedFirewallRuleThenSettingList) SetResults(v []FirewallRuleThenSetting)`

SetResults sets Results field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


