# DokuWiki plugins adjustment process

This page gives an overview of all known plugins with ODT support and their state regarding the adjustment process. The list is taken from https://www.dokuwiki.org/plugin:odt:rendersupport.

## Designated workflow

This is the designated work flow:

1. State **To check** :question:: It first needs to be tested if the plugin is still working or not. If it works the next state is **Still works**. If not, the next state is **Needs Adjustment**.
1. **Needs Adjustment** :boom:: The plugin needs an adjustment and "waits" for someone taking the task. If someone wants to start working on the plugin he/she should set his/her username in the "Assigned to" column and set the state to **In Progress**
1. **In Progress** :hourglass:: The adjustment process is in progress. If finished the next state should be **Pull-Request** if a pull-request is pending or **Done** if a new version of the plugin including the adjustments has been released.
1. **Pull-Request** :ballot_box_with_check:: A pull-request with the adjustments is pending and needs to be merged/released.
1. **Done** :white_check_mark:: A new release with the adjustments for the plugin has been published an work is finished.
1. **Still works** :ok:: The plugin was tested with the redesign branch and still works. No changes are required.

The **Remarks** column can be used to give some more  detailed information about the current state but is optional. It could be used to e.g. describe what works and what not. Or, if work is in progress, it could be used to give an indication about the progress, e.g. "50% done".

## Plugin list

| Plugin name    | State                       | Assigned to   | Remarks                                   |
| -------------- | --------------------------- | ------------- | ----------------------------------------- |
| Changemarks    | Pull-Request :ballot_box_with_check: | LarsDW223 | Unfortunately backwards compatibility to previous ODT plugin versions will be broken but some code duplication could be removed and the code is smaller (no helper required any more). |
| Chem           | To check:question:          |               |                                           |
| Color          | To check:question:          |               |                                           |
| Columns        | To check:question:          |               |                                           |
| Comment        | To check:question:          |               |                                           |
| Definitionlist | To check:question:          |               |                                           |
| DivAlign2      | To check:question:          |               |                                           |
| Emphasis       | Pull-Request :ballot_box_with_check: | LarsDW223    |                                   |
| Exttab3        | Done :white_check_mark:     | LarsDW223    | The old code also worked with the branch redesign but I added new code because it looks nicer and is closer to the XHTML code.                                  |
| Fields         | To check:question:          |               |                                           |
| Filelist       | Needs Adjustment :boom:     |               |                                           |
| Geotag         | To check:question:          |               |                                           |
| Include        | To check:question:          |               |                                           |
| Keyboard       | To check:question:          |               |                                           |
| LaTex          | To check:question:          |               |                                           |
| Math2          | To check:question:          |               |                                           |
| Mimetex        | Still works :ok:            |               | No action required.                       |
| Note           | To check:question:          |               |                                           |
| Nspages        | To check:question:          |               |                                           |
| Pagebreak      | Still works :ok:            |               | No action required.                       |
| Sapnotelink    | To check:question:          |               |                                           |
| Stars2         | To check:question:          |               |                                           |
| Typography     | To check:question:          |               |                                           |
| Wrap           | To check:question:          |               |                                           |
| Switchpanel    | Still works :ok:            |               | No action required.                       |
| Var            | Still works :ok:            |               | No action required.                       |
