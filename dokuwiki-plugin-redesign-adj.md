# DokuWiki plugins adjustment process

This page gives an overview of all known plugins with ODT support and their state regarding the adjustment process. The list is taken from https://www.dokuwiki.org/plugin:odt:rendersupport.

## Designated workflow

This is the designated work flow:

1. State **To check**: It first needs to be tested if the plugin is still working or not. If it works the next state is **Still works**. If not, the next state is **Needs Adjustment**.
1. **Needs Adjustment**: The plugin needs an adjustment and "waits" for someone taking the task. If someone wants to start working on the plugin he/she should set his/her username in the "Assigned to" column and set the state to **In Progress**
1. **In Progress**: The adjustment process is in progress. If finished the next state should be **Pull-Request** if a pull-request is pending or **Done** if a new version of the plugin including the adjustments has been released.
1. **Pull-Request**: A pull-request with the adjustments is pending and needs to be merged/released.
1. **Done**: A new release with the adjustments for the plugin has been published an work is finished.
1. **Still works**: The plugin was tested with the redesign branch and still works. No changes are required.

The **Remarks** column can be used to give some more  detailed information about the current state but is optional. It could be used to e.g. describe what works and what not. Or, if work is in progress, it could be used to give an indication about the progress, e.g. "50% done".

## Plugin list

| Plugin name    | State         | Assigned to   | Remarks                                   |
| -------------- | ------------- | ------------- | ----------------------------------------- |
| Changemarks    | To check      |               |                                           |
| Chem           | To check      |               |                                           |
| Color          | To check      |               |                                           |
| Columns        | To check      |               |                                           |
| Comment        | To check      |               |                                           |
| Definitionlist | To check      |               |                                           |
| DivAlign2      | To check      |               |                                           |
| Emphasis       | To check      |               |                                           |
| Exttab3        | To check      |               |                                           |
| Fields         | To check      |               |                                           |
| Filelist       | To check      |               |                                           |
| Geotag         | To check      |               |                                           |
| Include        | To check      |               |                                           |
| Keyboard       | To check      |               |                                           |
| LaTex          | To check      |               |                                           |
| Math2          | To check      |               |                                           |
| Mimetex        | To check      |               |                                           |
| Note           | To check      |               |                                           |
| Nspages        | To check      |               |                                           |
| Pagebreak      | To check      |               |                                           |
| Sapnotelink    | To check      |               |                                           |
| Stars2         | To check      |               |                                           |
| Typography     | To check      |               |                                           |
| Wrap           | To check      |               |                                           |
| Switchpanel    | To check      |               |                                           |
| Var            | To check      |               |                                           |
