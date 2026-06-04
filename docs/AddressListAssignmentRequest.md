# AddressListAssignmentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AddressList** | [**AddressListAssignmentRequestAddressList**](AddressListAssignmentRequestAddressList.md) |  | 
**AssignedObjectType** | **string** |  | 
**AssignedObjectId** | **int64** |  | 

## Methods

### NewAddressListAssignmentRequest

`func NewAddressListAssignmentRequest(addressList AddressListAssignmentRequestAddressList, assignedObjectType string, assignedObjectId int64, ) *AddressListAssignmentRequest`

NewAddressListAssignmentRequest instantiates a new AddressListAssignmentRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAddressListAssignmentRequestWithDefaults

`func NewAddressListAssignmentRequestWithDefaults() *AddressListAssignmentRequest`

NewAddressListAssignmentRequestWithDefaults instantiates a new AddressListAssignmentRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAddressList

`func (o *AddressListAssignmentRequest) GetAddressList() AddressListAssignmentRequestAddressList`

GetAddressList returns the AddressList field if non-nil, zero value otherwise.

### GetAddressListOk

`func (o *AddressListAssignmentRequest) GetAddressListOk() (*AddressListAssignmentRequestAddressList, bool)`

GetAddressListOk returns a tuple with the AddressList field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddressList

`func (o *AddressListAssignmentRequest) SetAddressList(v AddressListAssignmentRequestAddressList)`

SetAddressList sets AddressList field to given value.


### GetAssignedObjectType

`func (o *AddressListAssignmentRequest) GetAssignedObjectType() string`

GetAssignedObjectType returns the AssignedObjectType field if non-nil, zero value otherwise.

### GetAssignedObjectTypeOk

`func (o *AddressListAssignmentRequest) GetAssignedObjectTypeOk() (*string, bool)`

GetAssignedObjectTypeOk returns a tuple with the AssignedObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectType

`func (o *AddressListAssignmentRequest) SetAssignedObjectType(v string)`

SetAssignedObjectType sets AssignedObjectType field to given value.


### GetAssignedObjectId

`func (o *AddressListAssignmentRequest) GetAssignedObjectId() int64`

GetAssignedObjectId returns the AssignedObjectId field if non-nil, zero value otherwise.

### GetAssignedObjectIdOk

`func (o *AddressListAssignmentRequest) GetAssignedObjectIdOk() (*int64, bool)`

GetAssignedObjectIdOk returns a tuple with the AssignedObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectId

`func (o *AddressListAssignmentRequest) SetAssignedObjectId(v int64)`

SetAssignedObjectId sets AssignedObjectId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


