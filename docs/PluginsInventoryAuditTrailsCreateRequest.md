# PluginsInventoryAuditTrailsCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ObjectType** | **string** |  | 
**ObjectId** | **int64** |  | 
**Source** | Pointer to [**NullableAuditTrailRequestSource**](AuditTrailRequestSource.md) |  | [optional] 

## Methods

### NewPluginsInventoryAuditTrailsCreateRequest

`func NewPluginsInventoryAuditTrailsCreateRequest(objectType string, objectId int64, ) *PluginsInventoryAuditTrailsCreateRequest`

NewPluginsInventoryAuditTrailsCreateRequest instantiates a new PluginsInventoryAuditTrailsCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPluginsInventoryAuditTrailsCreateRequestWithDefaults

`func NewPluginsInventoryAuditTrailsCreateRequestWithDefaults() *PluginsInventoryAuditTrailsCreateRequest`

NewPluginsInventoryAuditTrailsCreateRequestWithDefaults instantiates a new PluginsInventoryAuditTrailsCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetObjectType

`func (o *PluginsInventoryAuditTrailsCreateRequest) GetObjectType() string`

GetObjectType returns the ObjectType field if non-nil, zero value otherwise.

### GetObjectTypeOk

`func (o *PluginsInventoryAuditTrailsCreateRequest) GetObjectTypeOk() (*string, bool)`

GetObjectTypeOk returns a tuple with the ObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectType

`func (o *PluginsInventoryAuditTrailsCreateRequest) SetObjectType(v string)`

SetObjectType sets ObjectType field to given value.


### GetObjectId

`func (o *PluginsInventoryAuditTrailsCreateRequest) GetObjectId() int64`

GetObjectId returns the ObjectId field if non-nil, zero value otherwise.

### GetObjectIdOk

`func (o *PluginsInventoryAuditTrailsCreateRequest) GetObjectIdOk() (*int64, bool)`

GetObjectIdOk returns a tuple with the ObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectId

`func (o *PluginsInventoryAuditTrailsCreateRequest) SetObjectId(v int64)`

SetObjectId sets ObjectId field to given value.


### GetSource

`func (o *PluginsInventoryAuditTrailsCreateRequest) GetSource() AuditTrailRequestSource`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *PluginsInventoryAuditTrailsCreateRequest) GetSourceOk() (*AuditTrailRequestSource, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *PluginsInventoryAuditTrailsCreateRequest) SetSource(v AuditTrailRequestSource)`

SetSource sets Source field to given value.

### HasSource

`func (o *PluginsInventoryAuditTrailsCreateRequest) HasSource() bool`

HasSource returns a boolean if a field has been set.

### SetSourceNil

`func (o *PluginsInventoryAuditTrailsCreateRequest) SetSourceNil(b bool)`

 SetSourceNil sets the value for Source to be an explicit nil

### UnsetSource
`func (o *PluginsInventoryAuditTrailsCreateRequest) UnsetSource()`

UnsetSource ensures that no value is present for Source, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


