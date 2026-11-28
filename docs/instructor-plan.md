# Instructor version: plan and risk assessment

Status: plan only, nothing implemented yet. Written 2026-10-19 against Trinity's Moodle 4.5.14 with
the `kkousen` mobile-app token (443 callable functions).

## Goal

A second MCP server, `moodle-instructor-mcp`, built on the same `Moodle` client, that answers the
questions an instructor asks: who hasn't submitted, what needs grading, how is this student doing,
post this announcement, grant this extension, enter this grade with this feedback.

## Scope for v1

In: roster, submission status, grading queue, per-student gradebook, quiz attempts, completion,
Feedback-module analysis, announcements, messages, assignment grading, extensions.

Out, and why:

- **Creating or editing course content** (assignments, pages, sections, file uploads). The mobile-app
  web service does not expose any of those functions. They need a custom external service that a
  Moodle admin enables, with a token issued for it. Ask Trinity's admin if we want this later.
- **Quiz grading.** No web-service function for manual quiz grading. Attempts are readable only.
- **Bulk grade entry** (`mod_assign_save_grades`). Available, but one student per call is the safer v1.

## Architecture

Same package, same `client.py`, new server module.

| Piece | Change |
| --- | --- |
| `client.py` | Add instructor methods beside the existing ones. Add a `teaching_courses()` that filters by role. Add `include_hidden` to `course_contents`. Fix `assignment()` so a bare `assign_id` doesn't fetch every course. |
| `instructor_server.py` | New `FastMCP("moodle-instructor")`. Re-registers the student read tools that are still useful (courses, course_contents, read, file_text, download, announcements, discussion, search, functions) via `mcp.add_tool`, then adds the tools below. `call` is deliberately not registered (see risk 5). Separate entry point `moodle-instructor-mcp` in `pyproject.toml`. |
| `server.py` | Untouched, so the student server keeps working and upstream merges stay clean. |
| `cli.py` | Add `roster`, `submissions`, `queue` subcommands for testing without Claude. |
| `tests/test_instructor.py` | Tool count, write set, and `MockTransport` tests on recorded, anonymized responses. |

Why a separate server rather than a role flag: the tool list is what Claude reads. Student and
instructor tools with names like "grades" mean different things, and a student should never see a
`save_grade` tool even if Moodle would refuse it.

### Role detection

`core_user_get_course_user_profiles` with `userlist=[{userid: me, courseid: X}]` returns the caller's
roles in that course (verified: returns `editingteacher` for course 12713). `teaching_courses()` calls
`courses("inprogress")`, then one profile call per course, keeps `editingteacher`/`teacher`, and caches
the result for the life of the process. With a current-term default this is 5 calls, not 25.

## Tools

### Phase 1: read-only

| Tool | Returns | Functions |
| --- | --- | --- |
| `moodle_teaching_courses` | Courses where I hold a teacher role, current term by default | `core_course_get_enrolled_courses_by_timeline_classification`, `core_user_get_course_user_profiles` |
| `moodle_roster` | Enrolled users with role, groups, last access | `core_enrol_get_enrolled_users`, `core_group_get_course_groups` |
| `moodle_submissions` | For one assignment: every participant with status (none / draft / submitted / late / graded), submitted text and file urls | `mod_assign_list_participants`, `mod_assign_get_submissions`, `mod_assign_get_grades` |
| `moodle_grading_queue` | Across teaching courses: assignments with submitted-but-ungraded work, counts, due dates | `mod_assign_get_assignments`, `mod_assign_get_submissions` |
| `moodle_student_grades` | One student's gradebook in one course, or the whole grade table | `gradereport_user_get_grade_items` with `userid`, `gradereport_user_get_grades_table` |
| `moodle_quiz_attempts` | Attempts for a quiz across students, or one student's attempt review | `mod_quiz_get_user_attempts` with `userid`, `mod_quiz_get_attempt_review` |
| `moodle_completion` | Activity completion per student for a course | `core_completion_get_activities_completion_status` |
| `moodle_feedback_results` | Feedback-module analysis and non-respondents | `mod_feedback_get_analysis`, `mod_feedback_get_non_respondents` |
| `moodle_course_contents` | Existing tool plus `include_hidden=True` and a `visible` flag per item | `core_course_get_contents` |

`moodle_file_text` already works on submission files: their `fileurl`s go through
`webservice/pluginfile.php` with the token, same as course files.

### Phase 2: writes (each `readOnlyHint=False, destructiveHint=True`, confirm first)

| Tool | Does | Function |
| --- | --- | --- |
| `moodle_save_grade` | Grade plus feedback comment for one student on one assignment | `mod_assign_save_grade` |
| `moodle_grant_extension` | New due date for one or more students | `mod_assign_save_user_extensions` |
| `moodle_post_announcement` | New discussion in the course's news forum | `mod_forum_add_discussion` |
| `moodle_message_students` | Instant message to one or more users | `core_message_send_instant_messages` |
| `moodle_revert_to_draft` | Let a student resubmit | `mod_assign_revert_submissions_to_draft` |

Each write tool's docstring tells Claude to show the student's name, the exact grade, the exact
feedback or message text, and get a yes before calling. `moodle_save_grade` also validates the
grade against the assignment's `grade` max before sending and refuses out-of-range values.

## Risks

Ordered by how much damage a mistake does.

1. **Wrong grade saved.** Wrong student id, wrong assignment id, decimal where a scale index was
   expected, or Claude misreading a rubric. Mitigations: one student per call, server-side range check,
   echo back name + grade + feedback in the result, and strongly consider turning on *marking workflow*
   in Moodle for graded assignments so saves sit at "in marking" until released in the browser.
   Grade scales (non-numeric, `grade < 0` in the API) need explicit handling or an explicit refusal.

2. **Student-written text steering the server.** Submissions, forum posts and uploaded files are
   written by the people being graded, and Claude reads them with a token that can grade. Text in a
   submission can ask for a grade to be saved, an extension granted, or another student's grades
   sent out through `moodle_message_students` or `moodle_post_announcement` (risk 3 by another
   route). The host check in `Moodle._file_url` closes the token-theft route only. A docstring that
   says "confirm first" is not a mitigation here, because the injected text is aimed at exactly that
   instruction. Mitigations, all outside the model: no `moodle_call` on this server (risk 5); every
   write tool validates its arguments in code and echoes back what it did; leave write tools on the
   client's permission prompt, never pre-approved; marking workflow in Moodle so a saved grade is
   not released until it is checked in the browser; message and announcement tools take only text
   the instructor has seen, and only recipients in the named course.

3. **Student data in the conversation.** Every roster or grade result becomes part of a Claude
   transcript, which is FERPA-relevant. Mitigations: check the data-retention and training settings on
   the Claude account used; keep instructor tools off any shared or demo account; consider a
   `pseudonymize=True` default that returns "Student 7" with a local userid map, and only reveals names
   on request. Document this in the README before anyone else installs it.

4. **Token power.** The mobile token can do everything you can do in Moodle, including grading all
   students. It is the same file, same 0600 permissions, as the student version. Mitigations: `moodle
   logout` when not in active use, periodic key reset on the Security keys page, never put the token
   in an env var that a shell history could capture.

5. **The escape hatch is a grading tool.** `moodle_call` can invoke `mod_assign_save_grades` for a
   whole class with no guard. Decided: the instructor server does not register `moodle_call` in v1.
   `moodle call` stays in the CLI, where a person types it. A keyword denylist (`save`, `update`,
   `delete`, `send`, `add`) was considered and rejected because it leaks: this token can call
   `core_grades_grader_gradingpanel_point_store`, `mod_assign_submit_grading_form`,
   `mod_assign_remove_submission`, `mod_assign_reveal_identities` and `mod_assign_lock_submissions`,
   none of which match. If a generic call tool is wanted later, make it an allowlist of read-style
   names (`_get_`, `_list_`, `_search_`). This risk is live today on the student server whenever it
   runs with an instructor token: it reads forum posts and exposes `moodle_call`, so keep that tool
   on the permission prompt.

6. **API semantics that bite.** `mod_assign_get_submissions` omits students with no submission, so
   "who hasn't submitted" needs `list_participants` minus `get_submissions`. Team submissions and blind
   marking (`blindmarking=1` requires `mod_assign_get_user_mappings`) change shapes. `gradefordisplay`
   is HTML. Due dates are server-local time with no zone marker. Each of these is a test case before
   it is a tool.

7. **Scale.** 25 enrolled courses, several with 20 to 40 students. The student code's per-item calls
   (`search`, `assignments` with status) would be slow here. `teaching_courses` defaulting to the current
   term, plus caching courses and site info per process, keeps most tools to a handful of calls.
   `mod_assign_get_submissions` takes a list of assignment ids, so the grading queue is one or two calls
   per course.

8. **No safe place to test writes.** Every course is real. Options: a past-term course (F23 or F24
   sections still appear in `courses all`) where a saved grade affects nobody, or ask the admin for a
   sandbox course with a test student. Do not test `save_grade` on a current course.

9. **Upstream drift.** The student's repo will keep moving. Keep `client.py` additions additive and
   send the generally useful ones (`include_hidden`, the `assignment()` lookup fix, course caching)
   upstream as PRs so the fork stays mergeable.

10. **Moodle version.** Trinity is on 4.5. Function signatures above are 4.x; confirm with
   `moodle call` on each before writing the client method, as the existing extending guide says.

## Testing

- Offline first: record one real response per function with `moodle call`, strip names and ids to
  fakes, save under `tests/fixtures/`, and drive the client through `httpx.MockTransport` as the
  existing tests do.
- `test_instructor.py` mirrors `test_server.py`: tool count, exact write set, every tool has a docstring.
- Manual: Phase 1 tools against current courses are read-only and safe. Phase 2 against a past-term
  course only, then one real extension or announcement where a mistake is visible and reversible.

## Order of work

1. Client: `teaching_courses`, `include_hidden`, `assignment()` lookup fix, course cache. Tests.
2. `instructor_server.py` with Phase 1 tools and the entry point, without `moodle_call` from the
   first commit, plus a test that the tool is absent. Try it in Claude Code for a week.
3. The pseudonymize decision.
4. Phase 2 writes, one at a time, starting with `post_announcement` (lowest stakes, fully visible).
5. README section for instructors, including the privacy paragraph.

## Open decisions

- Pseudonymize by default, or names by default?
- Ask Trinity's Moodle admin about a custom external service for content authoring, or stay within
  the mobile service for now?
