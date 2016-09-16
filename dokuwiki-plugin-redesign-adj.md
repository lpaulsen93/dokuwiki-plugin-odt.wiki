# DokuWiki plugins adjustment process

This page gives an overview of all known plugins with ODT support and their state regarding the adjustment process. The list is taken from https://www.dokuwiki.org/plugin:odt:rendersupport.

## Designated workflow

This is the designated work flow:

1. :question: State **To check**: It first needs to be tested if the plugin is still working or not. 
    - If it works the next state is **Still works**. 
    - If not, the next state is **Needs Adjustment**.
1. :boom: **Needs Adjustment**: The plugin needs an adjustment and "waits" for someone taking the task. 
    - If someone wants to start working on the plugin he/she should set his/her username in the "Assigned to" column and set the state to **In Progress**
1. :hourglass: **In Progress**: The adjustment process is in progress. 
    - If finished the next state should be **Pull-Request** if a pull-request is pending 
    - or **Done** if a new version of the plugin including the adjustments has been released.
1. :ballot_box_with_check: **Pull-Request**: A pull-request with the adjustments is pending and needs to be merged/released.
1. :white_check_mark: **Done**: A new release with the adjustments for the plugin has been published an work is finished.
1. :ok: **Still works**: The plugin was tested with the redesign branch and still works. No changes are required.

The **Remarks** column can be used to give some more  detailed information about the current state but is optional. It could be used to e.g. describe what works and what not. Or, if work is in progress, it could be used to give an indication about the progress, e.g. "50% done".

## Plugin list

| Plugin name    | State                    | Assigned to   | Remarks                                   |
| -------------- | --------------------------- | ------------- | ----------------------------------------- |
| Changemarks    |  :ballot_box_with_check: see [PR][1] | LarsDW223 | Unfortunately backwards compatibility to previous ODT plugin versions will be broken but some code duplication could be removed and the code is smaller (no helper required any more). |
| Chem           | :ballot_box_with_check: see [PR][5] | LarsDW223     |  PR has been merged but not released yet.                                         |
| Color          | :white_check_mark: see [PR][6] | LarsDW223     |                                           |
| Columns        | :white_check_mark: Done see [PR][12] | LarsDW223 |                                    |
| Comment        | :ok: Still works            |               |  No action required.                    |
| Definitionlist | :white_check_mark: Done see [PR][16] | LarsDW223 |                                    |
| DivAlign2      | :ballot_box_with_check: see [PR][17] | LarsDW223 | Pull-request has been merged but not released.      |
| Emphasis       | :white_check_mark: see [PR][2]| LarsDW223    |                                   |
| Exttab3        | :white_check_mark: Done see [PR][3]| LarsDW223    | The old code also worked with the branch redesign but I added new code because it looks nicer and is closer to the XHTML code.                                  |
| Fields         | :white_check_mark: Done see [Commit][14] | LarsDW223 |                                   |
| Filelist       | :white_check_mark: Done see [PR][11] | LarsDW223 |                                       |
| Geotag         | :white_check_mark: Done see [PR][10] | LarsDW223 |                                       |
| Include        | :ok: Still works             |               |  No action required.                      |
| Keyboard       | :white_check_mark: Done see [PR][9]  | LarsDW223 |                                       |
| LaTex          | :ballot_box_with_check: see [PR][13] | LarsDW223 |                                       |
| Math2/Mathpublish | :ok: Still works          | LarsDW223     | No action required. |
| Mimetex        | :ok: Still works             |               | No action required.                       |
| Note           | :white_check_mark: Done see [Commit][15] | LarsDW223 |                                   |
| Nspages        | :ok: Still works             |               | No action required.                       |
| Pagebreak      | :ok: Still works             |               | No action required.                       |
| Sapnotelink    | :white_check_mark: see [Commit][4] | LMS235              | Add Support for old and new version                                          |
| Stars2         | :ok: Still works          |               | No action required.                 |
| Typography     | :white_check_mark: Done see [PR][8] | LarsDW223  |                                           |
| Wrap           | :ballot_box_with_check: see [PR][7] | LarsDW223  |                                           |
| Switchpanel    | :ok: Still works             |               | No action required.                       |
| Var            | :ok: Still works             |               | No action required.                       |


[1]: https://github.com/dokufreaks/plugin-changemarks/pull/5
[2]: https://github.com/Klap-in/dokuwiki-plugin-emphasis/pull/10
[3]: https://github.com/ssahara/dw-plugin-exttable/pull/11
[4]: https://github.com/LMS235/dokuwiki-plugin-sapnotelink/commit/5ecbbf5d00224a27784cf75e88f695cf5a29b69e
[5]: https://github.com/iobataya/dokuwiki-plugin-chem/pull/2
[6]: https://github.com/leeyc0/dokuwiki_plugin_color/pull/2
[7]: https://github.com/selfthinker/dokuwiki_plugin_wrap/pull/142
[8]: https://github.com/ssahara/dw-plugin-typography/pull/12
[9]: https://github.com/dokufreaks/plugin-keyboard/pull/14
[10]: https://github.com/mprins/dokuwiki-plugin-geotag/pull/8
[11]: https://github.com/dokufreaks/plugin-filelist/pull/26
[12]: https://github.com/dwp-forge/columns/pull/4
[13]: https://github.com/marklundeberg/dokuwiki-plugin-latex/pull/7
[14]: https://github.com/LarsGit223/dokuwiki-plugin-fields/commit/c6e922a4427970e5e6e1363055ea9cd5ca24100e
[15]: https://github.com/LarsGit223/dokuwiki_note/commit/a94870dc92776e7c84dac9f8c41fb85fa531527e
[16]: https://github.com/samwilson/dokuwiki-plugin-definitionlist/pull/9
[17]: https://github.com/lmachucab/dw-plugin-divalign2/pull/2