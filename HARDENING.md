<!-- markdownlint-disable -->

# Hardening Report: michidk--winget-updater/v1.1.5

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **michidk--winget-updater/v1.1.5** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml has composite steps that reference actions by mutable tag instead of a full 40-character commit SHA: 'uses: actions/github-script@v7' (line 33), 'uses: actions/github-script@v7' (line 49), 'uses: michidk/run-komac@v2' (line 73).

Locations:

- `action.yml:33`
- `action.yml:49`
- `action.yml:73`

### script-injection (severity: high)

Step 'Compose URL' breaks sub-rule (a): expressions are placed directly in the run: script. Offending lines: 'VERSION=${{ steps.latest_release.outputs.result }}', 'URL=${{ inputs.url }}' and 'echo "Detected latest Version: ${{ steps.latest_release.outputs.result }}"'. It also breaks sub-rule (b): the workflow-controlled variables are expanded without quotes in 'FINAL_URL=$(echo $URL | sed "s/{VERSION}/$VERSION/g")'. Fix: pass the values in through env: and double-quote every expansion.

Locations:

- `action.yml:64`
- `action.yml:65`
- `action.yml:66`
- `action.yml:68`

### github-env-injection (severity: high)

Step 'Compose URL' writes FINAL_URL to $GITHUB_ENV with 'echo "FINAL_URL=$FINAL_URL" >> $GITHUB_ENV'. FINAL_URL comes from inputs.url and steps.latest_release.outputs.result, and it is not sanitized first with printf '%s' ... | tr -d '\n\r'. A newline in the value would let an attacker inject extra environment variables.

Locations:

- `action.yml:67`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.url }}" appears directly in run: block of step "Compose URL"; move to env: map

Locations:

- `action.yml:66`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 3ef7b21..087fc27 100644
--- a/action.yml
+++ b/action.yml
@@ -1,80 +1,78 @@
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
+branding:
+  color: blue
+  icon: upload-cloud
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
+runs:
+  using: "composite"
+  steps:
+    - name: Check if Package Exists in winget-pkgs Repository
+      with:
+        script: |
+          const pkgid = "
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, github-env-injection, static-inline-injection, prior-fix

**Notes:**

Pinned actions/github-script@v7 (f28e40c7…) and michidk/run-komac@v2 (b5627eaf…) to commit SHAs. The 'Compose URL' step now gets the latest-release output and inputs.url through env: instead of inline in the script, and quotes them where they are used. The URL list is split and rejoined with single spaces the same way upstream's unquoted echo did it. FINAL_URL has newlines stripped before it is written to $GITHUB_ENV. This re-applies the previous harden's changes, which were the same as these. Also moved inputs.identifier and inputs.repo out of the two github-script scripts; they are now read from process.env. Left the run-komac 'with.args' line as upstream wrote it: it is an action input, not a run script.

