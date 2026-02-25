# DcimCableTerminationsCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Cable** | **int32** |  | 
**CableEnd** | Pointer to [**End1**](End1.md) |  | [optional] 
**TerminationType** | **string** |  | 
**TerminationId** | **int64** |  | 

## Methods

### NewDcimCableTerminationsCreateRequest

`func NewDcimCableTerminationsCreateRequest(cable int32, terminationType string, terminationId int64, ) *DcimCableTerminationsCreateRequest`

NewDcimCableTerminationsCreateRequest instantiates a new DcimCableTerminationsCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDcimCableTerminationsCreateRequestWithDefaults

`func NewDcimCableTerminationsCreateRequestWithDefaults() *DcimCableTerminationsCreateRequest`

NewDcimCableTerminationsCreateRequestWithDefaults instantiates a new DcimCableTerminationsCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCable

`func (o *DcimCableTerminationsCreateRequest) GetCable() int32`

GetCable returns the Cable field if non-nil, zero value otherwise.

### GetCableOk

`func (o *DcimCableTerminationsCreateRequest) GetCableOk() (*int32, bool)`

GetCableOk returns a tuple with the Cable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCable

`func (o *DcimCableTerminationsCreateRequest) SetCable(v int32)`

SetCable sets Cable field to given value.


### GetCableEnd

`func (o *DcimCableTerminationsCreateRequest) GetCableEnd() End1`

GetCableEnd returns the CableEnd field if non-nil, zero value otherwise.

### GetCableEndOk

`func (o *DcimCableTerminationsCreateRequest) GetCableEndOk() (*End1, bool)`

GetCableEndOk returns a tuple with the CableEnd field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCableEnd

`func (o *DcimCableTerminationsCreateRequest) SetCableEnd(v End1)`

SetCableEnd sets CableEnd field to given value.

### HasCableEnd

`func (o *DcimCableTerminationsCreateRequest) HasCableEnd() bool`

HasCableEnd returns a boolean if a field has been set.

### GetTerminationType

`func (o *DcimCableTerminationsCreateRequest) GetTerminationType() string`

GetTerminationType returns the TerminationType field if non-nil, zero value otherwise.

### GetTerminationTypeOk

`func (o *DcimCableTerminationsCreateRequest) GetTerminationTypeOk() (*string, bool)`

GetTerminationTypeOk returns a tuple with the TerminationType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTerminationType

`func (o *DcimCableTerminationsCreateRequest) SetTerminationType(v string)`

SetTerminationType sets TerminationType field to given value.


### GetTerminationId

`func (o *DcimCableTerminationsCreateRequest) GetTerminationId() int64`

GetTerminationId returns the TerminationId field if non-nil, zero value otherwise.

### GetTerminationIdOk

`func (o *DcimCableTerminationsCreateRequest) GetTerminationIdOk() (*int64, bool)`

GetTerminationIdOk returns a tuple with the TerminationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTerminationId

`func (o *DcimCableTerminationsCreateRequest) SetTerminationId(v int64)`

SetTerminationId sets TerminationId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


