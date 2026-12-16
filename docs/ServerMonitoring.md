# ServerMonitoring

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Enabled** | **bool** | Email the account when this server stops unexpectedly or its host stops responding. Free. | 
**CpuPercent** | Pointer to **NullableInt32** | Email when CPU usage stays above this percent for 10 minutes. Null turns it off. | [optional] 
**RamPercent** | Pointer to **NullableInt32** | Email when memory usage stays above this percent for 10 minutes. Null turns it off. | [optional] 
**NetOutMbps** | Pointer to **NullableInt32** | Email when outbound traffic stays above this many Mbps for 10 minutes. Null turns it off. | [optional] 

## Methods

### NewServerMonitoring

`func NewServerMonitoring(enabled bool, ) *ServerMonitoring`

NewServerMonitoring instantiates a new ServerMonitoring object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewServerMonitoringWithDefaults

`func NewServerMonitoringWithDefaults() *ServerMonitoring`

NewServerMonitoringWithDefaults instantiates a new ServerMonitoring object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEnabled

`func (o *ServerMonitoring) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *ServerMonitoring) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *ServerMonitoring) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetCpuPercent

`func (o *ServerMonitoring) GetCpuPercent() int32`

GetCpuPercent returns the CpuPercent field if non-nil, zero value otherwise.

### GetCpuPercentOk

`func (o *ServerMonitoring) GetCpuPercentOk() (*int32, bool)`

GetCpuPercentOk returns a tuple with the CpuPercent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCpuPercent

`func (o *ServerMonitoring) SetCpuPercent(v int32)`

SetCpuPercent sets CpuPercent field to given value.

### HasCpuPercent

`func (o *ServerMonitoring) HasCpuPercent() bool`

HasCpuPercent returns a boolean if a field has been set.

### SetCpuPercentNil

`func (o *ServerMonitoring) SetCpuPercentNil(b bool)`

 SetCpuPercentNil sets the value for CpuPercent to be an explicit nil

### UnsetCpuPercent
`func (o *ServerMonitoring) UnsetCpuPercent()`

UnsetCpuPercent ensures that no value is present for CpuPercent, not even an explicit nil
### GetRamPercent

`func (o *ServerMonitoring) GetRamPercent() int32`

GetRamPercent returns the RamPercent field if non-nil, zero value otherwise.

### GetRamPercentOk

`func (o *ServerMonitoring) GetRamPercentOk() (*int32, bool)`

GetRamPercentOk returns a tuple with the RamPercent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRamPercent

`func (o *ServerMonitoring) SetRamPercent(v int32)`

SetRamPercent sets RamPercent field to given value.

### HasRamPercent

`func (o *ServerMonitoring) HasRamPercent() bool`

HasRamPercent returns a boolean if a field has been set.

### SetRamPercentNil

`func (o *ServerMonitoring) SetRamPercentNil(b bool)`

 SetRamPercentNil sets the value for RamPercent to be an explicit nil

### UnsetRamPercent
`func (o *ServerMonitoring) UnsetRamPercent()`

UnsetRamPercent ensures that no value is present for RamPercent, not even an explicit nil
### GetNetOutMbps

`func (o *ServerMonitoring) GetNetOutMbps() int32`

GetNetOutMbps returns the NetOutMbps field if non-nil, zero value otherwise.

### GetNetOutMbpsOk

`func (o *ServerMonitoring) GetNetOutMbpsOk() (*int32, bool)`

GetNetOutMbpsOk returns a tuple with the NetOutMbps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNetOutMbps

`func (o *ServerMonitoring) SetNetOutMbps(v int32)`

SetNetOutMbps sets NetOutMbps field to given value.

### HasNetOutMbps

`func (o *ServerMonitoring) HasNetOutMbps() bool`

HasNetOutMbps returns a boolean if a field has been set.

### SetNetOutMbpsNil

`func (o *ServerMonitoring) SetNetOutMbpsNil(b bool)`

 SetNetOutMbpsNil sets the value for NetOutMbps to be an explicit nil

### UnsetNetOutMbps
`func (o *ServerMonitoring) UnsetNetOutMbps()`

UnsetNetOutMbps ensures that no value is present for NetOutMbps, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


