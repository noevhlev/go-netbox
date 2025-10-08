# AuditTrailRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ObjectType** | **string** |  | 
**ObjectId** | **int64** |  | 
**Source** | Pointer to [**NullableAuditTrailRequestSource**](AuditTrailRequestSource.md) |  | [optional] 

## Methods

### NewAuditTrailRequest

`func NewAuditTrailRequest(objectType string, objectId int64, ) *AuditTrailRequest`

NewAuditTrailRequest instantiates a new AuditTrailRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAuditTrailRequestWithDefaults

`func NewAuditTrailRequestWithDefaults() *AuditTrailRequest`

NewAuditTrailRequestWithDefaults instantiates a new AuditTrailRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetObjectType

`func (o *AuditTrailRequest) GetObjectType() string`

GetObjectType returns the ObjectType field if non-nil, zero value otherwise.

### GetObjectTypeOk

`func (o *AuditTrailRequest) GetObjectTypeOk() (*string, bool)`

GetObjectTypeOk returns a tuple with the ObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectType

`func (o *AuditTrailRequest) SetObjectType(v string)`

SetObjectType sets ObjectType field to given value.


### GetObjectId

`func (o *AuditTrailRequest) GetObjectId() int64`

GetObjectId returns the ObjectId field if non-nil, zero value otherwise.

### GetObjectIdOk

`func (o *AuditTrailRequest) GetObjectIdOk() (*int64, bool)`

GetObjectIdOk returns a tuple with the ObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectId

`func (o *AuditTrailRequest) SetObjectId(v int64)`

SetObjectId sets ObjectId field to given value.


### GetSource

`func (o *AuditTrailRequest) GetSource() AuditTrailRequestSource`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *AuditTrailRequest) GetSourceOk() (*AuditTrailRequestSource, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *AuditTrailRequest) SetSource(v AuditTrailRequestSource)`

SetSource sets Source field to given value.

### HasSource

`func (o *AuditTrailRequest) HasSource() bool`

HasSource returns a boolean if a field has been set.

### SetSourceNil

`func (o *AuditTrailRequest) SetSourceNil(b bool)`

 SetSourceNil sets the value for Source to be an explicit nil

### UnsetSource
`func (o *AuditTrailRequest) UnsetSource()`

UnsetSource ensures that no value is present for Source, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


