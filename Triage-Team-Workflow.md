# Lawnchair Triage Team: Official Workflow

Welcome to the team. This document is the single source of truth for our triage workflow. Your work here is critical for bringing order to our issue tracker and enabling developers to work more effectively.

## Our Mission

Our primary objective is to reduce noise and create clarity in the issue tracker. We achieve this through two main goals:
1.  **Eliminating all duplicate issues.**
2.  **Validating that all unique issues are well-documented, reproducible bug reports or clear feature requests.**

## The Triage Process
The process is broken down into two phases: finding and claiming a task, and then performing the investigation.

### Phase 1: Finding & Claiming a Task

1.  **Find an Issue:** Our primary source of work is the full issue list, sorted by oldest first. Use this link to find the next available issue:
    *   [https://github.com/LawnchairLauncher/lawnchair/issues?q=is%3Aopen+is%3Aissue+sort%3Acreated-asc](https://github.com/LawnchairLauncher/lawnchair/issues?q=is%3Aopen+is%3Aissue+sort%3Acreated-asc)

2.  **Apply a Filter:** Before choosing an issue, do a quick check. **Please skip any issue that already has recent (last few weeks) comments from a developer** or **issues that are on the Lawnchair kanban board**, as it may be part of an active investigation. Our focus is on untouched issues.

3.  **Claim the Issue:** To prevent duplicate effort, you must claim the issue before you begin your investigation. Post a simple comment **directly on the GitHub issue itself** stating:
    *   `I'll take a look at this.` or `I will investigate this.`

### Phase 2: The Investigation

Once an issue is claimed, your investigation begins. The first and most important goal is to determine if the issue is a `DUPLICATE` or `UNIQUE`.

#### Handling Duplicate Issues

This is our highest priority task.
1.  **Find the Main Issue:** If you believe an issue is a duplicate, search for the "best" existing issue for that topic. The "main" issue is typically *the oldest one*, but if a newer issue has significantly more detail (better logs, more user comments, clearer steps), prioritize that one instead.
2.  **Consolidate Information:** If the issue you are closing contains any useful, unique information (e.g., a specific logcat, a new way to reproduce), copy that information into a comment on the *main issue* that you are keeping open.
3.  **Recommend Closure:** On the issue you are closing, post your final investigation comment, including the following recommendation:
    ```
    **Recommendation:** This is a duplicate of #issue-number. I have moved any unique information over. This can be closed.
    ```

#### Investigating Unique Issues

If you determine the issue is not a duplicate, proceed with the standard investigation based on its type.

**If it's a Bug Report:**
*   **Template Check:** Is the `bug_report.yaml` template filled out correctly and completely?
*   **Reproducibility Check:** Based on their steps, can you reproduce the bug on your device? Use [our Nightly builds](https://github.com/LawnchairLauncher/lawnchair?tab=readme-ov-file#development-builds) for testing.
*   **Final Recommendation:** Post your full analysis as a comment. For example:
    ```
    **Recommendation:** This appears to be a unique, reproducible bug. Ready for dev review.
    **Recommendation:** The user needs to provide more information as the template is incomplete. Suggest `status: needs-more-info`.
    ```

**If it's a Feature Request:**
*   **Template Check:** Is the `feature_request.yaml` template clear and does it explain the user's goal?
*   **Vision Check:** Does this feature align with Lawnchair's core vision (Pixel-like, customizable, clean)?
*   **Exists Check:** Does the feature already exist in [our Nightly builds](https://github.com/LawnchairLauncher/lawnchair?tab=readme-ov-file#development-builds)?
*   **Final Recommendation:** Post your full analysis as a comment. For example:
    ```
    **Recommendation:** This is a clear, desirable feature request that fits the project vision.
    **Recommendation:** This feature request appears to be out of scope for the project.
    ```

### The Path Forward
Based on your investigation comments, a core team member will apply the final labels and close issues. After you have made several high-quality contributions, we will grant you the "Triage" role on GitHub so you can apply labels directly.

Thank you for your diligence and hard work.