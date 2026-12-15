# VDS fork record: skip-bridge

Fork of skiptools/skip-bridge carried by Vindhya Data Science for GeneFox.
Patches live on `vds/<upstream-version>` branches; release tags are
prereleases `<upstream>-vds.N` (never `+vds.N`).

## vds/0.18.0 (upstream 0.18.0)

Tagged so far: `0.18.0-vds.1` (62b8977).

### Carried patches

| Commit | Change | Why |
| --- | --- | --- |
| 0dc3ba1 (merged as 62b8977, fork PR #1) | Handle failure-delivery JNI errors inside the `SwiftBackedSuspendFunction_invoke` Task | Swift 6.4 warns on an unused unstructured throwing Task in Closures.swift; zero-warnings policy. |
| 215ca26 (cherry-pick -x of upstream 1d93d97, PR #125) | Bridge unrepresentable optional URLs as nil instead of trapping | Swift accepts URLs that `java.net.URI` rejects (`https:`, `http://`); bridging one crashed the app. Merged upstream on main 2026-11-18, not yet in a release. Drop when a released upstream tag contains 1d93d97. |

### Round 2 (2026-12-15, bead RNABrowser-58ug)

- Cherry-picked upstream PR #125 (1d93d97) with `-x`; applied cleanly, no conflicts.
- Verified with fork siblings pinned by revision (temporary, uncommitted
  Package.swift edit; mirrors in `.swiftpm/configuration/mirrors.json`):
  skip 5f55d99d (vds/1.9.26), skip-lib 216ece56 (1.4.5-vds.3),
  skip-foundation d7c65105 (1.5.0-vds.1), skip-unit 492150df (1.7.2-vds.5),
  swift-jni aed7f315 (0.5.1-vds.2).
- `swift build` and `swift test` pass: XCTest 76 + 72 + 9 tests, JUnit 82/82, 71/71
  and 8/8, including the three new `*UnrepresentableOptionalURL` tests on the JVM.
- Build warnings come only from upstream sample/test targets (pre-existing), none
  from fork patches.
- Deleted 36 stale fork branches whose heads are ancestors of the same-named
  upstream branch (mirrors of upstream topic branches, no commits of ours).
  Kept `main`, `vds/0.18.0`, `fix/swift64-unstructured-throwing-task` (ours,
  fork PR #1), and the 8 mirrors of branches with open upstream PRs
  (#37 bridgejava, #74 no-dynamic, #98 bridging-tests, #105 async-closures,
  #110 swift-java-jni-core, #112 swift-java-jni-cutover,
  #122 perf/array-tojavaobject, #124 fix/nested-closure-reverse).
