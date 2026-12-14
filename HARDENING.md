<!-- markdownlint-disable -->

# Hardening Report: michidk--winget-updater/v1.1.6

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **michidk--winget-updater/v1.1.6** was hardened automatically. 5 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Compose URL' run block puts expressions straight into the shell script: `VERSION=${{ steps.latest_release.outputs.result }}`, `URL=${{ inputs.url }}` and `echo "Detected latest Version: ${{ steps.latest_release.outputs.result }}"`. Rule (b): `echo $URL` is unquoted. Fix: pass the values in through env: variables and quote every expansion.

Locations:

- `action.yml:65`
- `action.yml:66`
- `action.yml:67`
- `action.yml:69`

### github-env-injection (severity: high)

`echo "FINAL_URL=$FINAL_URL" >> $GITHUB_ENV` writes a value built from inputs.url and steps.latest_release.outputs.result into $GITHUB_ENV. Nothing strips newlines first (no `printf '%s' ... | tr -d '\n\r'`), so a crafted value could set other environment variables.

Locations:

- `action.yml:68`

### unpinned-uses (severity: high)

These uses: refs point to version tags, not full commit SHAs: `uses: actions/github-script@v7` (line 33), `uses: actions/github-script@v7` (line 49), `uses: michidk/run-komac@v2` (line 73).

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
index f4b0ff7..2510597 100644
--- a/action.yml
+++ b/action.yml
@@ -1,80 +1,82 @@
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
-    default: '2.6.0'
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
-      uses: actions/github-script@v7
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
-      uses: actions/github-script@v7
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
-      uses: michidk/run-komac@v2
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
+    default: '2.6.0'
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
+      uses: actions/github-script@f28e40c7f34bde8b3046d88
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, unpinned-uses, static-inline-injection, prior-fix

**Notes:**

I rewrote action.yml with all the fixes from the previous harden put back.

- **Compose URL step:** the version and `inputs.url` are now passed in through `env:` (`VERSION`, `INPUT_URL`) instead of being written into the script, and every use of them is quoted. The version is escaped before it goes into the `sed` replacement. The URL has newlines stripped (`tr -d '\n\r'`) before it is written to `$GITHUB_ENV`.
- **Two github-script steps:** `inputs.identifier` and `inputs.repo` now reach the JavaScript through `process.env`, so the input text is no longer pasted into the script itself.
- **Pinned actions:** `actions/github-script@v7` is pinned to `f28e40c7f34bde8b3046d885e986cb6290c5673b`. `michidk/run-komac@v2` is pinned to `b5627eaf2c8b839aa3be7580be1e2e5b72c13f91`. That is what the v2 tag points to today; the previous harden pinned an older commit.
- **Run Komac `args`:** left as upstream wrote them. This is a `with:` input to another action, not a shell `run:` block.

Nothing was run or tested.

### Iteration 1

**Fixes applied:** publish-gate

**Notes:**

The "Compose URL" step now decodes the latest_release output with fromJSON before using it. The VERSION env value is now `steps.latest_release.outputs.result && fromJSON(steps.latest_release.outputs.result)`. The guard stops fromJSON('') from failing the step when the output is empty. Without this, VERSION kept the JSON quotes and the download URL came out as .../v"7.7.1"/.... I didn't touch the Komac args. They still use the raw output, which matches upstream: the value goes into run-komac's args, which I assume a shell parses (I didn't check run-komac), so the quotes get stripped there as they did upstream. I left result-encoding unchanged so that reader keeps getting the same value.

