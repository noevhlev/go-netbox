# PatchedAddressListAssignmentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AddressList** | Pointer to [**AddressListAssignmentRequestAddressList**](AddressListAssignmentRequestAddressList.md) |  | [optional] 
**AssignedObjectType** | Pointer to **string** |  | [optional] 
**AssignedObjectId** | Pointer to **int64** |  | [optional] 

## Methods

### NewPatchedAddressListAssignmentRequest

`func NewPatchedAddressListAssignmentRequest() *PatchedAddressListAssignmentRequest`

NewPatchedAddressListAssignmentRequest instantiates a new PatchedAddressListAssignmentRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPatchedAddressListAssignmentRequestWithDefaults

`func NewPatchedAddressListAssignmentRequestWithDefaults() *PatchedAddressListAssignmentRequest`

NewPatchedAddressListAssignmentRequestWithDefaults instantiates a new PatchedAddressListAssignmentRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAddressList

`func (o *PatchedAddressListAssignmentRequest) GetAddressList() AddressListAssignmentRequestAddressList`

GetAddressList returns the AddressList field if non-nil, zero value otherwise.

### GetAddressListOk

`func (o *PatchedAddressListAssignmentRequest) GetAddressListOk() (*AddressListAssignmentRequestAddressList, bool)`

GetAddressListOk returns a tuple with the AddressList field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddressList

`func (o *PatchedAddressListAssignmentRequest) SetAddressList(v AddressListAssignmentRequestAddressList)`

SetAddressList sets AddressList field to given value.

### HasAddressList

`func (o *PatchedAddressListAssignmentRequest) HasAddressList() bool`

HasAddressList returns a boolean if a field has been set.

### GetAssignedObjectType

`func (o *PatchedAddressListAssignmentRequest) GetAssignedObjectType() string`

GetAssignedObjectType returns the AssignedObjectType field if non-nil, zero value otherwise.

### GetAssignedObjectTypeOk

`func (o *PatchedAddressListAssignmentRequest) GetAssignedObjectTypeOk() (*string, bool)`

GetAssignedObjectTypeOk returns a tuple with the AssignedObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectType

`func (o *PatchedAddressListAssignmentRequest) SetAssignedObjectType(v string)`

SetAssignedObjectType sets AssignedObjectType field to given value.

### HasAssignedObjectType

`func (o *PatchedAddressListAssignmentRequest) HasAssignedObjectType() bool`

HasAssignedObjectType returns a boolean if a field has been set.

### GetAssignedObjectId

`func (o *PatchedAddressListAssignmentRequest) GetAssignedObjectId() int64`

GetAssignedObjectId returns the AssignedObjectId field if non-nil, zero value otherwise.

### GetAssignedObjectIdOk

`func (o *PatchedAddressListAssignmentRequest) GetAssignedObjectIdOk() (*int64, bool)`

GetAssignedObjectIdOk returns a tuple with the AssignedObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectId

`func (o *PatchedAddressListAssignmentRequest) SetAssignedObjectId(v int64)`

SetAssignedObjectId sets AssignedObjectId field to given value.

### HasAssignedObjectId

`func (o *PatchedAddressListAssignmentRequest) HasAssignedObjectId() bool`

HasAssignedObjectId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


