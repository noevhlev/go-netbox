# PatchedAuditTrailRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ObjectType** | Pointer to **string** |  | [optional] 
**ObjectId** | Pointer to **int64** |  | [optional] 
**Source** | Pointer to [**NullableAuditTrailRequestSource**](AuditTrailRequestSource.md) |  | [optional] 

## Methods

### NewPatchedAuditTrailRequest

`func NewPatchedAuditTrailRequest() *PatchedAuditTrailRequest`

NewPatchedAuditTrailRequest instantiates a new PatchedAuditTrailRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPatchedAuditTrailRequestWithDefaults

`func NewPatchedAuditTrailRequestWithDefaults() *PatchedAuditTrailRequest`

NewPatchedAuditTrailRequestWithDefaults instantiates a new PatchedAuditTrailRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetObjectType

`func (o *PatchedAuditTrailRequest) GetObjectType() string`

GetObjectType returns the ObjectType field if non-nil, zero value otherwise.

### GetObjectTypeOk

`func (o *PatchedAuditTrailRequest) GetObjectTypeOk() (*string, bool)`

GetObjectTypeOk returns a tuple with the ObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectType

`func (o *PatchedAuditTrailRequest) SetObjectType(v string)`

SetObjectType sets ObjectType field to given value.

### HasObjectType

`func (o *PatchedAuditTrailRequest) HasObjectType() bool`

HasObjectType returns a boolean if a field has been set.

### GetObjectId

`func (o *PatchedAuditTrailRequest) GetObjectId() int64`

GetObjectId returns the ObjectId field if non-nil, zero value otherwise.

### GetObjectIdOk

`func (o *PatchedAuditTrailRequest) GetObjectIdOk() (*int64, bool)`

GetObjectIdOk returns a tuple with the ObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectId

`func (o *PatchedAuditTrailRequest) SetObjectId(v int64)`

SetObjectId sets ObjectId field to given value.

### HasObjectId

`func (o *PatchedAuditTrailRequest) HasObjectId() bool`

HasObjectId returns a boolean if a field has been set.

### GetSource

`func (o *PatchedAuditTrailRequest) GetSource() AuditTrailRequestSource`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *PatchedAuditTrailRequest) GetSourceOk() (*AuditTrailRequestSource, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *PatchedAuditTrailRequest) SetSource(v AuditTrailRequestSource)`

SetSource sets Source field to given value.

### HasSource

`func (o *PatchedAuditTrailRequest) HasSource() bool`

HasSource returns a boolean if a field has been set.

### SetSourceNil

`func (o *PatchedAuditTrailRequest) SetSourceNil(b bool)`

 SetSourceNil sets the value for Source to be an explicit nil

### UnsetSource
`func (o *PatchedAuditTrailRequest) UnsetSource()`

UnsetSource ensures that no value is present for Source, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


