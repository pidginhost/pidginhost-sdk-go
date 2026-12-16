# MonitoringEvent

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | [readonly] 
**Kind** | [**MonitoringEventKindEnum**](MonitoringEventKindEnum.md) |  | 
**State** | [**MonitoringEventStateEnum**](MonitoringEventStateEnum.md) |  | 
**Created** | **string** |  | [readonly] 
**Message** | **string** |  | [readonly] 

## Methods

### NewMonitoringEvent

`func NewMonitoringEvent(id int32, kind MonitoringEventKindEnum, state MonitoringEventStateEnum, created string, message string, ) *MonitoringEvent`

NewMonitoringEvent instantiates a new MonitoringEvent object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMonitoringEventWithDefaults

`func NewMonitoringEventWithDefaults() *MonitoringEvent`

NewMonitoringEventWithDefaults instantiates a new MonitoringEvent object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *MonitoringEvent) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *MonitoringEvent) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *MonitoringEvent) SetId(v int32)`

SetId sets Id field to given value.


### GetKind

`func (o *MonitoringEvent) GetKind() MonitoringEventKindEnum`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *MonitoringEvent) GetKindOk() (*MonitoringEventKindEnum, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *MonitoringEvent) SetKind(v MonitoringEventKindEnum)`

SetKind sets Kind field to given value.


### GetState

`func (o *MonitoringEvent) GetState() MonitoringEventStateEnum`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *MonitoringEvent) GetStateOk() (*MonitoringEventStateEnum, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *MonitoringEvent) SetState(v MonitoringEventStateEnum)`

SetState sets State field to given value.


### GetCreated

`func (o *MonitoringEvent) GetCreated() string`

GetCreated returns the Created field if non-nil, zero value otherwise.

### GetCreatedOk

`func (o *MonitoringEvent) GetCreatedOk() (*string, bool)`

GetCreatedOk returns a tuple with the Created field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreated

`func (o *MonitoringEvent) SetCreated(v string)`

SetCreated sets Created field to given value.


### GetMessage

`func (o *MonitoringEvent) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *MonitoringEvent) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *MonitoringEvent) SetMessage(v string)`

SetMessage sets Message field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


