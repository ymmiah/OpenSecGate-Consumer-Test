# OpenSecGate synthetic consumer acceptance

All data are inert test fixtures. No application is deployed or executed and no packages are installed. The intentionally old public dependency declaration and print/marker patterns exercise the security gate, its redacted code-scanning output and PR comment. OSV receives only the public dependency identifiers for this test.

Same-repository pull request: verify one redacted bot comment, then correct the inert fixtures and rerun.

Corrected control: update the test dependency declaration and remove both synthetic markers. Verify the same Action commit on the existing PR; record the actual result.

Release-candidate acceptance: pin the exact MIT v1.0 candidate; keep the corrected control clean and verify the new bot comment.
