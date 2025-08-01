### Lawnchair triage team: official workflow

Welcome to the team. This document is the single source of truth for our triage workflow. Your work here is critical for bringing order to our issue tracker and enabling developers to work more effectively.

### Our mission

Our primary objective is to reduce noise and create clarity in the issue tracker. We achieve this through two main goals:
1.  **Consolidating all duplicate issues** into curated `tracking issue`s.
2.  **Validating that all unique issues** are well-documented, reproducible bug reports or clear feature requests.

### The triage process

The process begins with finding an issue, and then follows a clear investigative funnel.

#### Step 1: Find and claim an issue

1.  **Find an issue.** Our primary source of work is the full issue list, sorted by oldest first. Use this link to find the next available issue:
    *   [https://github.com/LawnchairLauncher/lawnchair/issues?q=is%3Aopen+is%3Aissue+sort%3Acreated-asc](https://github.com/LawnchairLauncher/lawnchair/issues?q=is%3Aopen+is%3Aissue+sort%3Acreated-asc)

2.  **Apply a filter.** Before choosing an issue, do a quick check. Please skip any issue that already has recent (last few weeks) comments from a developer or is on the Lawnchair kanban board, as it may be part of an active investigation. Our focus is on untouched issues.

3.  **Claim the issue.** To prevent duplicate effort, you must claim the issue before you begin your investigation. Post a simple comment directly on the GitHub issue itself stating:
    *   `I'll take a look at this.`

#### Step 2: The investigation funnel

Once an issue is claimed, your investigation begins. Follow these steps in order.

**1. Check for `tracking issue` duplicates (highest priority)**

Your first and most important task is to determine if the issue is a duplicate of a major, curated `tracking issue`.

*   **Action:** Familiarize yourself with the official backlog here: [Link to issues with `tracking issue` label](https://github.com/LawnchairLauncher/lawnchair/issues?q=is%3Aissue+is%3Aopen+label%3A"tracking+issue"). Search this list to see if the issue you claimed is a duplicate.
*   **If it is a duplicate:** Your job is simple. Go to the main `tracking issue` and comment `Related to #[issue number]`. You are now finished with this issue.
*   **If it is not a duplicate:** Proceed to the next step.

**2. Check for other duplicates**

If the issue is not a duplicate of a `tracking issue`, it may still be a duplicate of another, older, non-curated issue.

*   **Action:** Do a quick search of the issue tracker for keywords related to the issue.
*   **If you find a duplicate:** Consolidate any new, useful information into a comment on the main (usually older) issue. Then, on the issue you are closing, post your recommendation.
    *   *Recommendation:* This is a duplicate of #issue-number. I have moved any unique information over.

**3. Validate unique issues**

If you determine the issue is unique, proceed with the standard validation.

*   **If it's a bug report:**
    *   Check if the template is complete and the steps are clear.
    *   Try to reproduce the bug using a [Nightly build](https://github.com/LawnchairLauncher/lawnchair?tab=readme-ov-file#development-builds).
    *   Post your final analysis.
        *   *Recommendation:* This appears to be a unique, reproducible bug. Ready for dev review.
        *   *Recommendation:* The user needs to provide more information. Suggest `needs info`.

*   **If it's a feature request:**
    *   Check if the template is clear and explains the user's goal.
    *   Consider if the feature aligns with Lawnchair's [core vision](https://github.com/LawnchairLauncher/lawnchair/blob/15-dev/ROADMAP.md#vision).
    *   Post your final analysis.
        *   *Recommendation:* This is a clear, desirable feature request that fits the project vision.
        *   *Recommendation:* This feature request appears to be out of scope for the project.

### Core team responsibilities

The Core Triage Team has additional permissions and responsibilities.

* **Closing duplicates.** When a contributor links a duplicate, you can verify it and close the old issue using GitHub's "mark as duplicate" feature.
* **Applying labels.** Based on contributor recommendations, you can apply the final labels (`needs info`, `wontfix`, etc.).
* **Maintaining tracking issues.** You can edit the body of a `tracking issue` to add links to newly found duplicates, keeping the context in one place.
* **Creating new tracking issues.** This is a key responsibility. When you identify a high-impact, recurring bug or a popular feature request that does not yet have a `tracking-issue`, you are empowered to create one.
    *   **The process:** Find the best existing issue that represents the topic. Promote it by adding the `tracking-issue` label, and adding a summary to the top of the issue body.
    *   **Communication:** After creating a new tracking issue, please post a quick note in the volunteer triagers chat for visibility (e.g., "Heads up, I've created a new tracking issue for the wallpaper scaling bug: #XXXX").

### The path forward

Based on your investigation comments, a core team member will take the final action. After you have made several high-quality contributions, we will consider granting you the Core Triage Team role on GitHub.

Thank you for your diligence and hard work.