# AuditFlowPageAssignment

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | [readonly] 
**Url** | **string** |  | [readonly] 
**Display** | **string** |  | [readonly] 
**Flow** | [**BriefAuditFlow**](BriefAuditFlow.md) |  | 
**Page** | [**BriefAuditFlowPage**](BriefAuditFlowPage.md) |  | 
**Weight** | Pointer to **int32** | Assignments with higher weights appear later in an audit flow. | [optional] 
**Created** | Pointer to **NullableTime** |  | [optional] [readonly] 
**LastUpdated** | Pointer to **NullableTime** |  | [optional] [readonly] 

## Methods

### NewAuditFlowPageAssignment

`func NewAuditFlowPageAssignment(id int32, url string, display string, flow BriefAuditFlow, page BriefAuditFlowPage, ) *AuditFlowPageAssignment`

NewAuditFlowPageAssignment instantiates a new AuditFlowPageAssignment object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAuditFlowPageAssignmentWithDefaults

`func NewAuditFlowPageAssignmentWithDefaults() *AuditFlowPageAssignment`

NewAuditFlowPageAssignmentWithDefaults instantiates a new AuditFlowPageAssignment object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *AuditFlowPageAssignment) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AuditFlowPageAssignment) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AuditFlowPageAssignment) SetId(v int32)`

SetId sets Id field to given value.


### GetUrl

`func (o *AuditFlowPageAssignment) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *AuditFlowPageAssignment) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *AuditFlowPageAssignment) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetDisplay

`func (o *AuditFlowPageAssignment) GetDisplay() string`

GetDisplay returns the Display field if non-nil, zero value otherwise.

### GetDisplayOk

`func (o *AuditFlowPageAssignment) GetDisplayOk() (*string, bool)`

GetDisplayOk returns a tuple with the Display field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplay

`func (o *AuditFlowPageAssignment) SetDisplay(v string)`

SetDisplay sets Display field to given value.


### GetFlow

`func (o *AuditFlowPageAssignment) GetFlow() BriefAuditFlow`

GetFlow returns the Flow field if non-nil, zero value otherwise.

### GetFlowOk

`func (o *AuditFlowPageAssignment) GetFlowOk() (*BriefAuditFlow, bool)`

GetFlowOk returns a tuple with the Flow field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFlow

`func (o *AuditFlowPageAssignment) SetFlow(v BriefAuditFlow)`

SetFlow sets Flow field to given value.


### GetPage

`func (o *AuditFlowPageAssignment) GetPage() BriefAuditFlowPage`

GetPage returns the Page field if non-nil, zero value otherwise.

### GetPageOk

`func (o *AuditFlowPageAssignment) GetPageOk() (*BriefAuditFlowPage, bool)`

GetPageOk returns a tuple with the Page field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPage

`func (o *AuditFlowPageAssignment) SetPage(v BriefAuditFlowPage)`

SetPage sets Page field to given value.


### GetWeight

`func (o *AuditFlowPageAssignment) GetWeight() int32`

GetWeight returns the Weight field if non-nil, zero value otherwise.

### GetWeightOk

`func (o *AuditFlowPageAssignment) GetWeightOk() (*int32, bool)`

GetWeightOk returns a tuple with the Weight field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWeight

`func (o *AuditFlowPageAssignment) SetWeight(v int32)`

SetWeight sets Weight field to given value.

### HasWeight

`func (o *AuditFlowPageAssignment) HasWeight() bool`

HasWeight returns a boolean if a field has been set.

### GetCreated

`func (o *AuditFlowPageAssignment) GetCreated() time.Time`

GetCreated returns the Created field if non-nil, zero value otherwise.

### GetCreatedOk

`func (o *AuditFlowPageAssignment) GetCreatedOk() (*time.Time, bool)`

GetCreatedOk returns a tuple with the Created field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreated

`func (o *AuditFlowPageAssignment) SetCreated(v time.Time)`

SetCreated sets Created field to given value.

### HasCreated

`func (o *AuditFlowPageAssignment) HasCreated() bool`

HasCreated returns a boolean if a field has been set.

### SetCreatedNil

`func (o *AuditFlowPageAssignment) SetCreatedNil(b bool)`

 SetCreatedNil sets the value for Created to be an explicit nil

### UnsetCreated
`func (o *AuditFlowPageAssignment) UnsetCreated()`

UnsetCreated ensures that no value is present for Created, not even an explicit nil
### GetLastUpdated

`func (o *AuditFlowPageAssignment) GetLastUpdated() time.Time`

GetLastUpdated returns the LastUpdated field if non-nil, zero value otherwise.

### GetLastUpdatedOk

`func (o *AuditFlowPageAssignment) GetLastUpdatedOk() (*time.Time, bool)`

GetLastUpdatedOk returns a tuple with the LastUpdated field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastUpdated

`func (o *AuditFlowPageAssignment) SetLastUpdated(v time.Time)`

SetLastUpdated sets LastUpdated field to given value.

### HasLastUpdated

`func (o *AuditFlowPageAssignment) HasLastUpdated() bool`

HasLastUpdated returns a boolean if a field has been set.

### SetLastUpdatedNil

`func (o *AuditFlowPageAssignment) SetLastUpdatedNil(b bool)`

 SetLastUpdatedNil sets the value for LastUpdated to be an explicit nil

### UnsetLastUpdated
`func (o *AuditFlowPageAssignment) UnsetLastUpdated()`

UnsetLastUpdated ensures that no value is present for LastUpdated, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


