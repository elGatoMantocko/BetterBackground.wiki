## Design Inspection Defects

ID | Modules Interacting | Design Defect | Solution | Severity
--- | --- | --- | --- | ---
1 | GUI - Background Manager | User selected channels on the GUI are queued up, if channel selection occurs to quickly the queue may stall. | After a change in selected channels is done, we will wait set amount of time before registering newly selected channels | 1