# PluginsInventoryAuditFlowpageAssignmentsCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Flow** | [**AuditFlowPageAssignmentRequestFlow**](AuditFlowPageAssignmentRequestFlow.md) |  | 
**Page** | [**AuditFlowPageAssignmentRequestPage**](AuditFlowPageAssignmentRequestPage.md) |  | 
**Weight** | Pointer to **int32** | Assignments with higher weights appear later in an audit flow. | [optional] 

## Methods

### NewPluginsInventoryAuditFlowpageAssignmentsCreateRequest

`func NewPluginsInventoryAuditFlowpageAssignmentsCreateRequest(flow AuditFlowPageAssignmentRequestFlow, page AuditFlowPageAssignmentRequestPage, ) *PluginsInventoryAuditFlowpageAssignmentsCreateRequest`

NewPluginsInventoryAuditFlowpageAssignmentsCreateRequest instantiates a new PluginsInventoryAuditFlowpageAssignmentsCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPluginsInventoryAuditFlowpageAssignmentsCreateRequestWithDefaults

`func NewPluginsInventoryAuditFlowpageAssignmentsCreateRequestWithDefaults() *PluginsInventoryAuditFlowpageAssignmentsCreateRequest`

NewPluginsInventoryAuditFlowpageAssignmentsCreateRequestWithDefaults instantiates a new PluginsInventoryAuditFlowpageAssignmentsCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFlow

`func (o *PluginsInventoryAuditFlowpageAssignmentsCreateRequest) GetFlow() AuditFlowPageAssignmentRequestFlow`

GetFlow returns the Flow field if non-nil, zero value otherwise.

### GetFlowOk

`func (o *PluginsInventoryAuditFlowpageAssignmentsCreateRequest) GetFlowOk() (*AuditFlowPageAssignmentRequestFlow, bool)`

GetFlowOk returns a tuple with the Flow field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFlow

`func (o *PluginsInventoryAuditFlowpageAssignmentsCreateRequest) SetFlow(v AuditFlowPageAssignmentRequestFlow)`

SetFlow sets Flow field to given value.


### GetPage

`func (o *PluginsInventoryAuditFlowpageAssignmentsCreateRequest) GetPage() AuditFlowPageAssignmentRequestPage`

GetPage returns the Page field if non-nil, zero value otherwise.

### GetPageOk

`func (o *PluginsInventoryAuditFlowpageAssignmentsCreateRequest) GetPageOk() (*AuditFlowPageAssignmentRequestPage, bool)`

GetPageOk returns a tuple with the Page field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPage

`func (o *PluginsInventoryAuditFlowpageAssignmentsCreateRequest) SetPage(v AuditFlowPageAssignmentRequestPage)`

SetPage sets Page field to given value.


### GetWeight

`func (o *PluginsInventoryAuditFlowpageAssignmentsCreateRequest) GetWeight() int32`

GetWeight returns the Weight field if non-nil, zero value otherwise.

### GetWeightOk

`func (o *PluginsInventoryAuditFlowpageAssignmentsCreateRequest) GetWeightOk() (*int32, bool)`

GetWeightOk returns a tuple with the Weight field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWeight

`func (o *PluginsInventoryAuditFlowpageAssignmentsCreateRequest) SetWeight(v int32)`

SetWeight sets Weight field to given value.

### HasWeight

`func (o *PluginsInventoryAuditFlowpageAssignmentsCreateRequest) HasWeight() bool`

HasWeight returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


