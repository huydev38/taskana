# Taskana User Manual

This manual describes the Taskana web interface in this repository. Available menu items and
actions depend on the roles assigned to your account and on which optional backend services are
enabled.

## 1. Sign in and navigate

Open the Taskana website and sign in on the login page. In the demo seed configuration, the
example accounts are:

| Username | Password | Access |
| --- | --- | --- |
| `admin` | `admin` | Workplace and all administration and monitor sections |
| `user` | `user` | Workplace |

These are demo credentials only. Do not use them for a public or production deployment.

After signing in, use the menu button in the upper-left corner to open the navigation drawer.
Choose a section there, or log out with the exit icon. Taskana uses hash-based routes; these links
can also be opened directly:

| Section | URL |
| --- | --- |
| Workplace | `/#/taskana/workplace/tasks` |
| Monitor | `/#/taskana/monitor/tasks-priority` |
| History | `/#/taskana/history` |
| Administration: workbaskets | `/#/taskana/administration/workbaskets` |
| Administration: classifications | `/#/taskana/administration/classifications` |
| Administration: access items | `/#/taskana/administration/access-items-management` |
| Administration: task routing | `/#/taskana/administration/task-routing` |
| Settings | `/#/taskana/settings` |

Some sections are hidden or redirect you if your account lacks access. Administration and Settings
require the `ADMIN` or `BUSINESS_ADMIN` role. Workplace requires `ADMIN` or `USER`. Monitor requires
`ADMIN` or `MONITOR`. History also requires the backend history provider to be enabled.

## 2. Understand the basic terms

- **Task:** a unit of work, with details such as a name, priority, due date, status, and a reference
  to the business object it concerns.
- **Workbasket:** an inbox or queue that holds tasks. A workbasket can be personal, group, or topic
  type. Access permissions determine who can read, open, edit, transfer, or distribute its tasks.
- **Classification:** a reusable description of a task or document type. It can provide a category,
  priority, and service-level target. A task selects a classification.
- **Domain:** a partition used to separate business data and configuration. Choose the appropriate
  domain in Administration before creating or editing domain-specific configuration.
- **Access ID:** a user or group identifier used when granting workbasket permissions.

The demo data uses a `DEMO` domain, a `Support inbox` workbasket, and a `Review request`
classification.

## 3. Work with tasks

### Find a workbasket and its tasks

1. Open **Workplace**.
2. Select the **Workbaskets** tab.
3. Type a workbasket name into **Select Workbasket**, choose a suggestion, and click the search
   button.
4. Select a task from the list. The list shows its name, owner (if assigned), status, priority, and
   due date.
5. To narrow results, expand the filter panel. You can filter by task name, priority, owner, or
   status. Click the search button to apply the filter; use the clear button to remove it.
6. Use the sort menu and pagination controls to change the order or move through results.

The **Task search** tab searches tasks you are allowed to access. Select filters, then click the
search button. The **Add** button becomes available after a search.

### Create a task

1. In Workplace, open **Task search**, run a search, and click **Add**.
2. Enter a task **Name** and the required reference fields: **System**, **Reference type**,
   **Company**, **System Instance**, and **Reference value**.
3. Select a **Classification**. A classification is required.
4. Optionally set the owner, due date, priority, business-process IDs, or note.
5. Click **Save**.

The task is created in the currently selected workbasket. You need sufficient permissions on that
workbasket. If a required field is missing or a save fails, correct the displayed validation or
permission error and save again.

### View or edit a task

Select a task in the list to open its details. The tabs provide:

- **Information:** task name, reference, classification, owner, due date, priority, and note.
- **Status Details:** read-only status and timestamps.
- **Custom Fields**, **Custom Attributes**, and **Callback Information:** additional task data,
  when configured.

Edit fields on the Information or custom-data tabs and click **Save**. **Undo changes** restores the
last saved version. Use the more-actions menu to **Close**, **Delete**, or choose **Open** to work
on the task.

### Claim, complete, cancel a claim, or transfer

Task status is changed by task actions, not by typing into Status Details:

- **Open** claims the task for you and opens the application entry point configured for its
  classification. This normally changes the status from `READY` to `CLAIMED`.
- **Complete Task** marks the task `COMPLETED`.
- **Cancel claim** releases your claim and returns the task to `READY`.
- **Transfer Task** moves the task to another workbasket selected from the menu.

Other statuses include `CANCELLED` and `TERMINATED`. Status fields and dates in **Status Details**
are intentionally read-only. Actions may be unavailable if your account lacks permission or the
task is in a state that does not allow the action.

The demo classification does not configure an external application entry point. In that case the
example frontend uses its built-in fallback search page when you choose **Open**; this is not a
Taskana task-status screen.

## 4. Administration

Administration is for users with `ADMIN` or `BUSINESS_ADMIN` access. Choose the domain selector at
the top of the page before managing domain-specific configuration. The **Master** domain is shown
as `MASTER DOMAIN`.

### Workbaskets

1. Open **Administration → Workbaskets** and select a domain.
2. Use **Add** to create a workbasket, or select an existing one from the list.
3. In **Information**, provide a unique **Key**, **Name**, optional **Owner** and **Description**,
   and choose a type:
   - **Personal:** for an individual.
   - **Group:** for a team or shared queue.
   - **Topic:** for work grouped by subject or category.
4. Save the workbasket.
5. Open its **Access** tab to add user/group access IDs and set permissions. The permission columns
   include Read, Read tasks, Open, Edit tasks, Append, Transfer, Distribute, and any configured
   custom permissions.
6. Open **Distribution Targets** to configure which other workbaskets can receive distributed
   tasks.

Changes are not saved until you click **Save**. **Undo Changes** discards unsaved edits. The
more-actions menu also offers Copy, Delete, and Remove as distribution target. Deletion can be
blocked while tasks still use the workbasket.

### Classifications

1. Open **Administration → Classifications** and select a domain.
2. Filter the list by text, category, or type. Choose **Add** to create a classification or select
   one to edit it.
3. Set its **Key**, **Name**, **Description**, **Type** (`TASK` or `DOCUMENT`), **Category**,
   **Priority**, and **Service Level**.
4. Click **Save**. Use **Undo Changes** to discard edits. The more-actions menu provides Copy,
   Delete, and Close.

Service level must be a positive whole-day ISO-8601 duration in `PnD` format:

- `P1D` means one day.
- `P3D` means three days.
- `1`, `PT24H`, and `P0D` are not valid service-level values.

For example, if classification `HR` in domain `DEMO` has service level `1`, edit it to `P1D` (or
another intended number of whole days) and save.

### Access Items Management

Open **Administration → Access Items** and search for a user or group Access ID. The page shows its
groups, permissions, and workbasket authorizations. You can filter the authorization list and
change permission checkboxes. Use **Revoke access** only when you intend to remove the selected
access.

This section inspects and manages access across workbaskets. To configure access while editing one
workbasket, use that workbasket's **Access** tab instead.

### Task Routing

If custom routing is enabled, open **Administration → Task Routing** and upload the supported Excel
`.xlsx` rules file by clicking the upload area or dragging the file onto it. Routing availability
depends on the backend deployment and its routing configuration.

### Import and export

Where the Import/Export controls are available for workbaskets or classifications:

- **Export** downloads JSON for all domains or the selected domain.
- **Import** accepts a JSON file for the selected resource type.

Export before making a large configuration change. Import can change configuration; use a file
from a trusted source and the correct domain.

## 5. Monitor reports

Open **Monitor** if your account has `ADMIN` or `MONITOR` access. Reports are read-only summaries;
they do not edit tasks.

- **Tasks by Priority:** task counts grouped by priority and workbasket. Use its filter controls to
  narrow the report.
- **Tasks by Status:** a chart and table of task states.
- **Workbaskets:** compare workload by due date or planned date.
- **Classifications:** view classification-related task counts and report data.
- **Timestamp:** inspect task timestamps over time.

Report filters vary by report. The generated report heading shows its name and generation time.

## 6. History and Settings

- **History** displays task history events such as task IDs, business-process IDs, event type,
  timestamp, user, domain, workbasket, classification, and changed values. It is only available
  when the backend history provider is enabled.
- **Settings** displays configurable settings grouped by category. Change only settings you
  understand, click **Save** to apply, or **Undo changes** to restore the values loaded from the
  backend.

## 7. Demo environment notes

The example backend is configured with an in-memory H2 database and sample-data generation. Its
data is for demonstration, not production storage; a backend restart can reset it and reload the
startup sample. The demo usernames and passwords are intentionally simple and must be replaced
before public use.

If a section is missing, a page redirects, or an action fails, check your account roles, workbasket
permissions, selected domain, task status, and whether the corresponding optional backend service
is enabled.
