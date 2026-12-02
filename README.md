# CauseLens for Kiro Crew

Three native Crew agents investigate why a business metric moved: the Detective checks when and where, the Scientist tests candidate explanations, and the Experiment designer recommends a randomized test. Fifteen read-only MCP tools supply deterministic statistics, uncertainty and assumptions. The app includes observed reference data and a page with agent chats and a clearly labelled static reference console.

This is the standalone installation copy of [`crew/causelens/`](https://github.com/manjaria007/causelens/tree/main/crew/causelens) in the main CauseLens project. `app.json` is at this repository's root; no subdirectory setting is needed.

![CauseLens page in the real Crew dashboard, with three agent tabs, a Temporary Detective chat and the labelled static reference console](https://raw.githubusercontent.com/manjaria007/causelens/f1e1d2dd92cd21bbb38dc0df67645aabc2bcead3/docs/crew-evidence/07-temporary-detective.png)

Recorded Crew dashboard, app 0.1.7: native chat above, static reference console below. This historical screenshot is not a new 0.1.9 agent answer. [Original evidence and context](https://github.com/manjaria007/causelens/blob/f1e1d2dd92cd21bbb38dc0df67645aabc2bcead3/docs/crew-evidence/README.md).

**Demo video:** [Watch on YouTube](https://youtu.be/4WQSbRIiqew?si=_sT1uxEmkTCXvlrM)

## Install

With Kiro Crew installed and `kirocrew setup` and `kirocrew doctor` passing:

```bash
kirocrew app install https://github.com/manjaria007/causelens-crew-app --ref main
kirocrew app enable causelens
```

Review Crew's app-specific trust request. If CauseLens is already installed from the main project, export any historical persistent transcript you want first, then run `kirocrew app uninstall causelens` before installing this copy. Omit `--purge-data`; uninstall preserves app data and transcript files, but revokes the old app's grants and resume pointers. Approve the new source separately. Keep global third-party execution settings unchanged.

Alternatively, add this repository as an app source in **Apps → Discover → Sources** using the root [`app-registry.json`](app-registry.json), then install and enable CauseLens. Replace the old CauseLens source so duplicate entries do not select the old repository; preserve other app sources.

Open the CauseLens page, choose **Detective**, and ask: **"Why did checkout conversion fall?"** New chats use Temporary mode so they neither read nor write Crew's stored memory. The three roles run as separate chats with manual handoffs. The embedded console is a static reference result, not the answer from the current chat. Crew provisions the dependencies in `requirements.txt`; its Python runtime must be 3.12 or later.

## Source and evidence

- [Main project, development history and method notes](https://github.com/manjaria007/causelens)
- [Kiro investigation specification](https://github.com/manjaria007/causelens/tree/main/.kiro/specs/metric-investigation)
- [Kiro Crew app specification](https://github.com/manjaria007/causelens/tree/main/.kiro/specs/crew-app)
- [Scientist steering rules](https://github.com/manjaria007/causelens/blob/main/.kiro/steering/scientist-rules.md)
- [Native Crew evidence and its limits](https://github.com/manjaria007/causelens/tree/main/docs/crew-evidence)
- [Static reference demo](https://manjaria007.github.io/causelens/demo/)

[`SOURCE.json`](SOURCE.json) pins the source commit and app subtree. Runtime, data, agent definitions, generated prompts and built UI are copied unchanged. The source references in `runtime/PACKAGE.json` and `prompts/SOURCE.json` refer to the main project. No simulator, answer key or credentials are packaged.

The [0.1.9 native-run review](https://github.com/manjaria007/causelens/blob/f1e1d2dd92cd21bbb38dc0df67645aabc2bcead3/docs/crew-evidence/standalone-update-0.1.9/REVIEW.md) preserves two narrative errors: the Detective upgraded a possible tracking issue to "likely" and called an observed weekday-mix difference unestablished instead of its contribution being unestablished. The review supplies separately labelled corrections; the raw answer is unchanged. Exact numbers do not guarantee faithful prose, so review agent wording against the tool output.

For development, edit the main project and use its `scripts/package_crew_app.py` and tests, then refresh this installation copy. The committed `ui/dist/index.mjs` runs without a local Node build. This publication does not change the analytics or make stronger causal claims: the reference attribution remains moderate and conditional on the assumed effect timing.

Licensed under [MIT](LICENSE).
