# ApplicationSetAssignment

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | [readonly] 
**Url** | **string** |  | [readonly] 
**Display** | **string** |  | [readonly] 
**ApplicationSet** | [**BriefApplicationSet**](BriefApplicationSet.md) |  | 
**AssignedObjectType** | **string** |  | 
**AssignedObjectId** | **int64** |  | 
**AssignedObject** | Pointer to **interface{}** |  | [optional] [readonly] 
**Created** | Pointer to **NullableTime** |  | [optional] [readonly] 
**LastUpdated** | Pointer to **NullableTime** |  | [optional] [readonly] 

## Methods

### NewApplicationSetAssignment

`func NewApplicationSetAssignment(id int32, url string, display string, applicationSet BriefApplicationSet, assignedObjectType string, assignedObjectId int64, ) *ApplicationSetAssignment`

NewApplicationSetAssignment instantiates a new ApplicationSetAssignment object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewApplicationSetAssignmentWithDefaults

`func NewApplicationSetAssignmentWithDefaults() *ApplicationSetAssignment`

NewApplicationSetAssignmentWithDefaults instantiates a new ApplicationSetAssignment object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ApplicationSetAssignment) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ApplicationSetAssignment) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ApplicationSetAssignment) SetId(v int32)`

SetId sets Id field to given value.


### GetUrl

`func (o *ApplicationSetAssignment) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *ApplicationSetAssignment) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *ApplicationSetAssignment) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetDisplay

`func (o *ApplicationSetAssignment) GetDisplay() string`

GetDisplay returns the Display field if non-nil, zero value otherwise.

### GetDisplayOk

`func (o *ApplicationSetAssignment) GetDisplayOk() (*string, bool)`

GetDisplayOk returns a tuple with the Display field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplay

`func (o *ApplicationSetAssignment) SetDisplay(v string)`

SetDisplay sets Display field to given value.


### GetApplicationSet

`func (o *ApplicationSetAssignment) GetApplicationSet() BriefApplicationSet`

GetApplicationSet returns the ApplicationSet field if non-nil, zero value otherwise.

### GetApplicationSetOk

`func (o *ApplicationSetAssignment) GetApplicationSetOk() (*BriefApplicationSet, bool)`

GetApplicationSetOk returns a tuple with the ApplicationSet field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplicationSet

`func (o *ApplicationSetAssignment) SetApplicationSet(v BriefApplicationSet)`

SetApplicationSet sets ApplicationSet field to given value.


### GetAssignedObjectType

`func (o *ApplicationSetAssignment) GetAssignedObjectType() string`

GetAssignedObjectType returns the AssignedObjectType field if non-nil, zero value otherwise.

### GetAssignedObjectTypeOk

`func (o *ApplicationSetAssignment) GetAssignedObjectTypeOk() (*string, bool)`

GetAssignedObjectTypeOk returns a tuple with the AssignedObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectType

`func (o *ApplicationSetAssignment) SetAssignedObjectType(v string)`

SetAssignedObjectType sets AssignedObjectType field to given value.


### GetAssignedObjectId

`func (o *ApplicationSetAssignment) GetAssignedObjectId() int64`

GetAssignedObjectId returns the AssignedObjectId field if non-nil, zero value otherwise.

### GetAssignedObjectIdOk

`func (o *ApplicationSetAssignment) GetAssignedObjectIdOk() (*int64, bool)`

GetAssignedObjectIdOk returns a tuple with the AssignedObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectId

`func (o *ApplicationSetAssignment) SetAssignedObjectId(v int64)`

SetAssignedObjectId sets AssignedObjectId field to given value.


### GetAssignedObject

`func (o *ApplicationSetAssignment) GetAssignedObject() interface{}`

GetAssignedObject returns the AssignedObject field if non-nil, zero value otherwise.

### GetAssignedObjectOk

`func (o *ApplicationSetAssignment) GetAssignedObjectOk() (*interface{}, bool)`

GetAssignedObjectOk returns a tuple with the AssignedObject field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObject

`func (o *ApplicationSetAssignment) SetAssignedObject(v interface{})`

SetAssignedObject sets AssignedObject field to given value.

### HasAssignedObject

`func (o *ApplicationSetAssignment) HasAssignedObject() bool`

HasAssignedObject returns a boolean if a field has been set.

### SetAssignedObjectNil

`func (o *ApplicationSetAssignment) SetAssignedObjectNil(b bool)`

 SetAssignedObjectNil sets the value for AssignedObject to be an explicit nil

### UnsetAssignedObject
`func (o *ApplicationSetAssignment) UnsetAssignedObject()`

UnsetAssignedObject ensures that no value is present for AssignedObject, not even an explicit nil
### GetCreated

`func (o *ApplicationSetAssignment) GetCreated() time.Time`

GetCreated returns the Created field if non-nil, zero value otherwise.

### GetCreatedOk

`func (o *ApplicationSetAssignment) GetCreatedOk() (*time.Time, bool)`

GetCreatedOk returns a tuple with the Created field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreated

`func (o *ApplicationSetAssignment) SetCreated(v time.Time)`

SetCreated sets Created field to given value.

### HasCreated

`func (o *ApplicationSetAssignment) HasCreated() bool`

HasCreated returns a boolean if a field has been set.

### SetCreatedNil

`func (o *ApplicationSetAssignment) SetCreatedNil(b bool)`

 SetCreatedNil sets the value for Created to be an explicit nil

### UnsetCreated
`func (o *ApplicationSetAssignment) UnsetCreated()`

UnsetCreated ensures that no value is present for Created, not even an explicit nil
### GetLastUpdated

`func (o *ApplicationSetAssignment) GetLastUpdated() time.Time`

GetLastUpdated returns the LastUpdated field if non-nil, zero value otherwise.

### GetLastUpdatedOk

`func (o *ApplicationSetAssignment) GetLastUpdatedOk() (*time.Time, bool)`

GetLastUpdatedOk returns a tuple with the LastUpdated field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastUpdated

`func (o *ApplicationSetAssignment) SetLastUpdated(v time.Time)`

SetLastUpdated sets LastUpdated field to given value.

### HasLastUpdated

`func (o *ApplicationSetAssignment) HasLastUpdated() bool`

HasLastUpdated returns a boolean if a field has been set.

### SetLastUpdatedNil

`func (o *ApplicationSetAssignment) SetLastUpdatedNil(b bool)`

 SetLastUpdatedNil sets the value for LastUpdated to be an explicit nil

### UnsetLastUpdated
`func (o *ApplicationSetAssignment) UnsetLastUpdated()`

UnsetLastUpdated ensures that no value is present for LastUpdated, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


