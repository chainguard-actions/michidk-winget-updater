<!-- markdownlint-disable -->

# Hardening Report: michidk--winget-updater/v1.1.5

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **michidk--winget-updater/v1.1.5** was hardened automatically. 5 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Compose URL' step puts expressions straight into the run: script: `VERSION=${{ steps.latest_release.outputs.result }}`, `URL=${{ inputs.url }}` and `echo "Detected latest Version: ${{ steps.latest_release.outputs.result }}"`. Rule (b): workflow-controlled values are expanded without quotes: `FINAL_URL=$(echo $URL | sed "s/{VERSION}/$VERSION/g")`. Fix: pass the inputs and step outputs through env: variables and double-quote every expansion.

Locations:

- `action.yml:65`
- `action.yml:66`
- `action.yml:67`
- `action.yml:69`

### github-env-injection (severity: high)

The 'Compose URL' step writes `echo "FINAL_URL=$FINAL_URL" >> $GITHUB_ENV`. FINAL_URL is built from inputs.url and steps.latest_release.outputs.result (a release tag name), and nothing strips newlines before the write. A newline in the value would let it set extra environment variables. Fix: run `printf '%s' "$FINAL_URL" | tr -d '\n\r'` on the value right before writing it.

Locations:

- `action.yml:68`

### unpinned-uses (severity: high)

These uses: references in action.yml point to version tags instead of full commit SHAs: `uses: actions/github-script@v7` (line 33), `uses: actions/github-script@v7` (line 49), `uses: michidk/run-komac@v2` (line 73).

Locations:

- `action.yml:33`
- `action.yml:49`
- `action.yml:73`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.url }}" appears directly in run: block of step "Compose URL"; move to env: map

Locations:

- `action.yml:66`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 3ef7b21..91c62fc 100644
--- a/action.yml
+++ b/action.yml
@@ -1,80 +1,91 @@
-name: 'WinGet Updater'
-description: 'Publish updates of your application to Windows Package Manager automatically.'
-
-branding:
-  color: blue
-  icon: upload-cloud
-
-inputs:
-  komac-version:
-    description: 'Which Komac version to use.'
-    required: false
-    default: '2.3.0'
-  komac-token:
-    description: 'The GitHub token to use for authentication.'
-    required: true
-  identifier:
-    description: 'The PackageIdentifier of the package (case-sensitive).'
-    required: true
-  repo:
-    description: 'The GitHub repository to check for the latest release.'
-    required: true
-  url:
-    description: 'The URL(s) to the latest release.'
-    required: true
-  custom-fork-owner:
-    description: 'Custom winget-pkgs fork owner'
-    required: false
-
-runs:
-  using: "composite"
-  steps:
-    - name: Check if Package Exists in winget-pkgs Repository
       uses: actions/github-script@v7
-      with:
-        script: |
-          const pkgid = "${{ inputs.identifier }}";
-          const url = `https://github.com/microsoft/winget-pkgs/tree/master/manifests/${pkgid.charAt(0).toLowerCase()}/${pkgid.replaceAll('.', '/')}`;
-          const headers = { method: 'HEAD' };
-
-          const res = await fetch(url, headers);
-
-          if (!res.ok) {
-            core.setFailed(`Package ${pkgid} does not exist in the winget-pkgs repository. Please add at least one version of the package before using this action.`);
-            process.exit(1);
-          }
-
-    - name: Detect Latest Release
-      id: latest_release
       uses: actions/github-script@v7
-      with:
-        script: |
-          const [owner, repo] = '${{ inputs.repo }}'.split('/');
-          try {
-            const { data } = await github.rest.repos.getLatestRelease({ owner, repo });
-            const tagName = data.tag_name.startsWith('v') ? data.tag_name.substring(1) : data.tag_name;
-            return tagName;
-          } catch (error) {
-            core.setFailed(`Failed to get latest release for repo: ${owner}/${repo}`);
-            process.exit(1);
-          }
-
-    - name: Compose URL
-      shell: bash
-      run: |
-        VERSION=${{ steps.latest_release.outputs.result }}
-        URL=${{ inputs.url }}
-        FINAL_URL=$(echo $URL | sed "s/{VERSION}/$VERSION/g")
-        echo "FINAL_URL=$FINAL_URL" >> $GITHUB_ENV
-        echo "Detected latest Version: ${{ steps.latest_release.outputs.result }}"
-        echo "Final URL: $FINAL_URL"
-
-    - name: Run Komac
       uses: michidk/run-komac@v2
-      continue-on-error: true
-      with:
-        komac-version: ${{ inputs.komac-version }}
-        custom-fork-owner: ${{ inputs.custom-fork-owner }}
-        custom-tool: WinGet Updater
-        custom-tool-url: "https://github.com/michidk/winget-updater"
-        args: update ${{ inputs.identifier }} --version ${{ steps.latest_release.outputs.result }} --urls $FINAL_URL --submit --token ${{ inputs.komac-token }}
+name: 'WinGet Updater'
+description: 'Publish updates of your application to Windows Package Manager automatically.'
+
+branding:
+  color: blue
+  icon: upload-cloud
+
+inputs:
+  komac-version:
+    description: 'Which Komac version to use.'
+    required: false
+    default: '2.3.0'
+  komac-token:
+    description: 'The GitHub token to use for authentication.'
+    required: true
+  identifier:
+    description: 'The PackageIdentifier of the package (case-sensitive).'
+    required: true
+  repo:
+    description: 'The GitHub repository to check for the latest release.'
+    required: true
+  url:
+    description: 'The URL(s) to the latest release.'
+    required: true
+  custom-fork-owner:
+    description: 'Custom winget-pkgs fork owner'
+    required: false
+
+runs:
+  using: "composite"
+  steps:
+    - name: Check if Package Exists in winget-pkgs Repository
+      env:
+        INPUT_PKG_IDENTIFIER: ${{ input
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, unpinned-uses, static-inline-injection, prior-fix

**Notes:**

All changes are in action.yml, which now uses LF line endings instead of CRLF.

- **Compose URL step (script-injection, static-inline-injection):** the version output and inputs.url are now passed in through env: and every expansion is quoted. The URL is still split on whitespace and joined with single spaces, which matches what upstream's unquoted echo did.
- **GITHUB_ENV write (github-env-injection):** newlines are stripped from FINAL_URL right before it is written.
- **Pinned actions (unpinned-uses):** actions/github-script@v7 is pinned to f28e40c7f34bde8b3046d885e986cb6290c5673b and michidk/run-komac@v2 to b5627eaf2c8b839aa3be7580be1e2e5b72c13f91. Both SHAs were looked up, not guessed.
- **Previous harden (prior-fix):** its changes are back in place. The github-script steps get inputs.identifier and inputs.repo from env: and read them with process.env, so the inputs are no longer pasted into the JavaScript source.

The run-komac `with.args` input is unchanged. It is not a run: script, and run-komac expects one argument string.

### Iteration 1

**Fixes applied:** publish-gate

**Notes:**

Fixed the publish-gate finding. In the "Compose URL" step, LATEST_VERSION now decodes the github-script output in the env: value, written as (steps.latest_release.outputs.result && fromJSON(steps.latest_release.outputs.result)). Without this the version kept its JSON double quotes and the download URL was built as .../download/v"7.7.1"/... The guard stops the step failing if the output is empty, since fromJSON('') errors. I didn't add result-encoding: string to the latest_release step: the Run Komac step also reads that output, inside its args, and I left that exactly as upstream wrote it. Nothing has been run to test the change.

