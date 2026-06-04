# PatchedAddressAssignmentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Address** | Pointer to [**AddressAssignmentRequestAddress**](AddressAssignmentRequestAddress.md) |  | [optional] 
**AssignedObjectType** | Pointer to **string** |  | [optional] 
**AssignedObjectId** | Pointer to **int64** |  | [optional] 

## Methods

### NewPatchedAddressAssignmentRequest

`func NewPatchedAddressAssignmentRequest() *PatchedAddressAssignmentRequest`

NewPatchedAddressAssignmentRequest instantiates a new PatchedAddressAssignmentRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPatchedAddressAssignmentRequestWithDefaults

`func NewPatchedAddressAssignmentRequestWithDefaults() *PatchedAddressAssignmentRequest`

NewPatchedAddressAssignmentRequestWithDefaults instantiates a new PatchedAddressAssignmentRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAddress

`func (o *PatchedAddressAssignmentRequest) GetAddress() AddressAssignmentRequestAddress`

GetAddress returns the Address field if non-nil, zero value otherwise.

### GetAddressOk

`func (o *PatchedAddressAssignmentRequest) GetAddressOk() (*AddressAssignmentRequestAddress, bool)`

GetAddressOk returns a tuple with the Address field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddress

`func (o *PatchedAddressAssignmentRequest) SetAddress(v AddressAssignmentRequestAddress)`

SetAddress sets Address field to given value.

### HasAddress

`func (o *PatchedAddressAssignmentRequest) HasAddress() bool`

HasAddress returns a boolean if a field has been set.

### GetAssignedObjectType

`func (o *PatchedAddressAssignmentRequest) GetAssignedObjectType() string`

GetAssignedObjectType returns the AssignedObjectType field if non-nil, zero value otherwise.

### GetAssignedObjectTypeOk

`func (o *PatchedAddressAssignmentRequest) GetAssignedObjectTypeOk() (*string, bool)`

GetAssignedObjectTypeOk returns a tuple with the AssignedObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectType

`func (o *PatchedAddressAssignmentRequest) SetAssignedObjectType(v string)`

SetAssignedObjectType sets AssignedObjectType field to given value.

### HasAssignedObjectType

`func (o *PatchedAddressAssignmentRequest) HasAssignedObjectType() bool`

HasAssignedObjectType returns a boolean if a field has been set.

### GetAssignedObjectId

`func (o *PatchedAddressAssignmentRequest) GetAssignedObjectId() int64`

GetAssignedObjectId returns the AssignedObjectId field if non-nil, zero value otherwise.

### GetAssignedObjectIdOk

`func (o *PatchedAddressAssignmentRequest) GetAssignedObjectIdOk() (*int64, bool)`

GetAssignedObjectIdOk returns a tuple with the AssignedObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectId

`func (o *PatchedAddressAssignmentRequest) SetAssignedObjectId(v int64)`

SetAssignedObjectId sets AssignedObjectId field to given value.

### HasAssignedObjectId

`func (o *PatchedAddressAssignmentRequest) HasAssignedObjectId() bool`

HasAssignedObjectId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


