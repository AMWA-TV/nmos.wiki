We make use of some common practice for branch and tag naming in order to maintain consistency between specifications and to ease development of tools which depend upon them (such as test suites and documentation rendering).

## Branches

The following patterns are used for Git branches:
*   v#.#.x
    *   Example: v1.0.x
    *   Example: v2.5.x
*   v#.#-dev
    *   Example: v1.1-dev

Branches ending in ‘.x’ are used for published versions of specifications which contain one or more Git tags or ‘releases’.

Branches ending in ‘-dev’ are under active development and are used for work in progress on the next major or minor version of the specification.

We do not typically make use of the ‘master’ branch. This can be deleted from specification repositories, and the default branch set to the most recent ‘.x’ branch.

## Tagging Releases

When a new version is ready, a ‘tag’ should be created in the relevant ‘.x’ branch. If a ‘.x’ branch does not yet exist, then it may be necessary to rename an existing ‘-dev’ branch (see [Maintaining a Specification](#maintaining-a-specification) below).

Multiple tags may exist on a single ‘.x’ branch, but these should correspond only to ‘patch’ releases which fix bugs or update documentation.

For example, the following releases may exist on a ‘v1.5.x’ branch:
*   v1.5
*   v1.5.1
*   v1.5.2
*   etc.

Where a ‘pre-release’ is required, a new tag may be created on the ‘-dev’ branch provided it indicates in the tag name that it is a pre-release (ie. beta or ‘rc’), and that the release is identified as a pre-release via the GitHub release user interface.

## Maintaining a Specification

All specification development (including feature addition, bug fixes and documentation changes) should be carried out on the most recent ‘-dev’ branch. This ensures that the next major or minor release will include all fixes which have been made to earlier versions once it is released.

Specification maintainers are permitted to ‘backport’ these fixes onto earlier versions of the specification if they do not constitute a feature addition or breaking change as-per the semantic versioning policy (typically bug fixes and documentation updates). In order to do this, each relevant Git commit can then be ‘cherry-picked’ using Git at the command line onto any earlier ‘.x’ branches which they are relevant to.

Changes should only be applied directly to a ‘.x’ branch (rather than first applying to a ‘-dev’ branch) if they are not applicable to any future versions of the specification. Please check that any pull requests made against the repository will merge into the correct branch before approving them. GitHub branch protection rules should be used to help to enforce these rules.

A typical workflow over the lifetime of a specification is outlined below:
*   Repository created and ‘master’ branch renamed to ‘v1.0-dev’.
*   Development work carried out.
*   ‘v1.0-dev’ renamed to ‘v1.0.x’, a tag created called ‘v1.0’
    *   A GitHub release may also be made, especially to support AMWA’s publishing a Specification.
*   ‘v1.1-dev’ branch created at the top of ‘v1.0.x’ for future development.
*   Documentation fixes for v1.0 are applied via a pull request to ‘v1.1-dev’.
*   The maintainer backports these documentation fixes onto ‘v1.0.x’ by using ‘git cherry-pick’ and resolving any conflicts.
*   A new version is released on the ‘v1.0.x’ branch using the tag ‘v1.0.1’.
    *   This may also require AMWA to update their links (see [BCP-001.1](https://amwa.tv/projects/BCP-001.shtml))
*   Further new features are added to the ‘v1.1-dev’ branch.
*   ‘v1.1-dev’ renamed to v1.1.x’ and a tag created called ‘v1.1’.
*   ‘v2.0-dev’ branch created at the top of ‘v1.1.x’ for new development work on a breaking change.

The following diagram shows this workflow, as well as the AMWA specification process (see [BCP-001.1](https://amwa.tv/projects/BCP-001.shtml)):

![NMOS specs versions git branches](maintainers/images/nmos-specs-versions-git-branches.png )
