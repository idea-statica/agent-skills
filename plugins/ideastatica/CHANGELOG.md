# Changelog

All notable changes to the `ideastatica` plugin. Versions follow
[Semantic Versioning](https://semver.org/); see `MAINTAINING.md` at the repository root for
what each part of the version means here.

## 1.3.0 - 2026-12-21

- `connection-api` covers the Connection REST API service 26.1.3 (`/api/5`).
- `connection-api`: deleting one operation. The agent removes a single operation and deletes
  from the top down when other operations refer to it; the service names what still needs an
  operation it refuses to delete. A bolt, anchor or pin grid made over the API is switched off
  instead.
- `connection-api`: materials. Adding a material or bolt assembly the project already holds
  answers that entry instead of adding a second one, and adding to the project's catalogue keeps
  the calculation results.
- `connection-api`: members. The agent sets which member is bearing and which members are
  switched off, and keeps the rules for a stiffness or horizontal-tying analysis, which also
  adds its own load effect. A member update with a cross-section the project does not hold is
  refused.
- `connection-api`: creating, copying or deleting a connection keeps the results of the other
  connections; a load effect naming a member the connection does not have is refused.
- `connection-api`: project settings that pick a library item are checked, and a settings
  update is applied whole or not at all; a cross-section built from dimensions follows the
  limits of the desktop section editor; a design-code conversion explains which anchors stop it.
- `connection-api`: the grip length and the shear plane of a bolt grid are read from the
  connection-data export directly.
- `connection-api`: corrections. The connection-data export answers XML when the request names
  no format, so the agent asks for JSON; a cut by a plate trims or dissects depending on the
  cutting method; plate placement, cross-section outlines and parameter updates are described as
  the service builds them.

## 1.2.0 - 2026-12-10

- `connection-api` covers the Connection REST API service 26.1.2 (`/api/5`).
- `connection-api`: reading results again without recalculating. The agent reads the stored
  results of the last calculation, for the whole connection or for one load effect, in the
  checked or the raw form, and tells a connection that was never calculated from one that
  passed. For fatigue, one calculation now gives the result of every load effect.
- `connection-api`: welds. The service refuses a weld with an edge index or a size it cannot
  build and names the field, and warns about a weld that duplicates another or builds nothing.
  The skill tells the agent what each answer means. A weld read from the IOM export now carries
  its line and its intermittent pattern, and an IOM import keeps both.
- `connection-api`: load effects. Adding or changing a load effect answers with the load effect
  as stored, loads given as a percentage are fractions of the plastic resistance, and adding,
  moving or removing a member keeps the member loadings in step.
- `connection-api`: anchor types and anchor materials per design code, and a code conversion
  refused when the target code does not offer an anchor type the model uses.
- `connection-api`: before writing back a cut made in the desktop application, the agent takes
  its member extension from the IOM export, so the round trip keeps the cut's geometry.
- `connection-api`: every error answers in the same problem-details form.
- `connection-api`: corrections. The agent reads a weld's type, size and line from the
  connection-data export as XML, which carries every weld; the full IOM export leaves out the
  welds of an operation that cuts a member. It names a new connection with the `name` query
  parameter, treats a template's member list as a selection rather than an order, and calculates
  again after a refused write that emptied the stored results.
- `connection-api`: the live view finds the desktop application of a service whose build number
  ends below 1000 (for example `26.1.0.0404`); it compared the two versions in different forms.
- `connection-api`: a second round of corrections, each measured against the service and checked
  against what the desktop application offers. Among them: a summary `checkValue` is a percent on
  every row (for plates the plastic strain); deleting the load effects keeps those a capacity-design
  or horizontal-tying analysis stores; a template applied after another, or whose keys collide,
  renames every parameter it brings; a member PUT without `isContinuous` makes the member an ended
  one; a weld of size 0 takes its size from the plates, unrounded; polar grids are authored by
  angle; a stiffness the analysis could not determine is reported as not determined; and the
  field tables say which values to send where the service accepts more than the desktop offers.

## 1.1.1 - 2026-11-27

- `connection-api`: on which face of a column base plate the concrete block goes. A column that
  starts at the node takes `lowerSide`, one that ends at the node takes `upperSide`. The skill
  now has the agent check the block's direction right after adding the grid, before the first
  calculation, instead of finding a wrong side from the results.

## 1.1.0 - 2026-11-27

- `connection-api`: live view in the IDEA StatiCa Connection desktop application. When the
  agent builds or changes a model on the user's Windows computer, it asks once whether the user
  wants to watch the changes in a Connection window, side by side with the window they work in
  or on its own, and whether to remember the answer. The window reopens a preview copy of each
  saved version of the model, so saving in the window never changes the project file. When the
  user closes the window, the agent does not open it again until asked, also with the answer
  remembered, and it does not replace edits made in the window without asking. When the user
  changes the model in the window, the agent continues from those changes with the next request
  and says so; results calculated in the window are not carried over. New helper `scripts/live_view.py` and reference page
  `reference/live-view.md`.
- `connection-api`: after opening a project, the agent checks which operations the API can only
  read, typically composite operations created in the desktop application such as an end plate,
  and tells the user before changing anything. New script `scripts/check_operations.py`.

## 1.0.1 - 2026-11-24

- `connection-api`: the agent never restarts or stops a Connection REST API service the user
  started. When it started the service itself, with the user's consent, it stops it again
  when the work is done, because a running service holds a license seat.

## 1.0.0 - 2026-11-24

- First public release, with the `connection-api` skill written for the Connection REST API
  service 26.1.1 (`/api/5`).
