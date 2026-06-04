# PatchedAuditFlowPageAssignmentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Flow** | Pointer to [**AuditFlowPageAssignmentRequestFlow**](AuditFlowPageAssignmentRequestFlow.md) |  | [optional] 
**Page** | Pointer to [**AuditFlowPageAssignmentRequestPage**](AuditFlowPageAssignmentRequestPage.md) |  | [optional] 
**Weight** | Pointer to **int32** | Assignments with higher weights appear later in an audit flow. | [optional] 

## Methods

### NewPatchedAuditFlowPageAssignmentRequest

`func NewPatchedAuditFlowPageAssignmentRequest() *PatchedAuditFlowPageAssignmentRequest`

NewPatchedAuditFlowPageAssignmentRequest instantiates a new PatchedAuditFlowPageAssignmentRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPatchedAuditFlowPageAssignmentRequestWithDefaults

`func NewPatchedAuditFlowPageAssignmentRequestWithDefaults() *PatchedAuditFlowPageAssignmentRequest`

NewPatchedAuditFlowPageAssignmentRequestWithDefaults instantiates a new PatchedAuditFlowPageAssignmentRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFlow

`func (o *PatchedAuditFlowPageAssignmentRequest) GetFlow() AuditFlowPageAssignmentRequestFlow`

GetFlow returns the Flow field if non-nil, zero value otherwise.

### GetFlowOk

`func (o *PatchedAuditFlowPageAssignmentRequest) GetFlowOk() (*AuditFlowPageAssignmentRequestFlow, bool)`

GetFlowOk returns a tuple with the Flow field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFlow

`func (o *PatchedAuditFlowPageAssignmentRequest) SetFlow(v AuditFlowPageAssignmentRequestFlow)`

SetFlow sets Flow field to given value.

### HasFlow

`func (o *PatchedAuditFlowPageAssignmentRequest) HasFlow() bool`

HasFlow returns a boolean if a field has been set.

### GetPage

`func (o *PatchedAuditFlowPageAssignmentRequest) GetPage() AuditFlowPageAssignmentRequestPage`

GetPage returns the Page field if non-nil, zero value otherwise.

### GetPageOk

`func (o *PatchedAuditFlowPageAssignmentRequest) GetPageOk() (*AuditFlowPageAssignmentRequestPage, bool)`

GetPageOk returns a tuple with the Page field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPage

`func (o *PatchedAuditFlowPageAssignmentRequest) SetPage(v AuditFlowPageAssignmentRequestPage)`

SetPage sets Page field to given value.

### HasPage

`func (o *PatchedAuditFlowPageAssignmentRequest) HasPage() bool`

HasPage returns a boolean if a field has been set.

### GetWeight

`func (o *PatchedAuditFlowPageAssignmentRequest) GetWeight() int32`

GetWeight returns the Weight field if non-nil, zero value otherwise.

### GetWeightOk

`func (o *PatchedAuditFlowPageAssignmentRequest) GetWeightOk() (*int32, bool)`

GetWeightOk returns a tuple with the Weight field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWeight

`func (o *PatchedAuditFlowPageAssignmentRequest) SetWeight(v int32)`

SetWeight sets Weight field to given value.

### HasWeight

`func (o *PatchedAuditFlowPageAssignmentRequest) HasWeight() bool`

HasWeight returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


