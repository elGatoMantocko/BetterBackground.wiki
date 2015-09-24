## Design Inspection Defects

ID | Modules Interacting | Design Defect | Solution | Severity
--- | --- | --- | --- | ---
1 | GUI - Background Manager | User selected channels on the GUI are queued up, if channel selection occurs to quickly the queue may stall. | After a change in selected channels is done, we will wait set amount of time before registering newly selected channels | 3
2 | GUI - API (Auth. Listener) |  | After a change in selected channels is done, we will wait set amount of time before registering newly selected channels | 1
3 | GUI - Background Manager | User selects new channel, but old channels that are still cached continue to display | The cached images will be removed immediately after the new channel is selected | 1