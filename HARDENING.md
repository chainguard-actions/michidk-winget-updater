<!-- markdownlint-disable -->

# Hardening Report: michidk--winget-updater/v1.1.7

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **michidk--winget-updater/v1.1.7** was hardened automatically. 6 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

These `uses:` references point to version tags, not full commit SHAs: line 39 `uses: actions/github-script@v8`, line 55 `uses: actions/github-script@v8` and line 95 `uses: michidk/run-komac@v2`. Whoever controls those tags can change the code this action runs.

Locations:

- `action.yml:39`
- `action.yml:55`
- `action.yml:95`

### script-injection (severity: high)

Step 'Compose URL'. Rule (a): expressions are pasted straight into the run script: `VERSION=${{ inputs.version || steps.latest_release.outputs.result }}` and `URL=${{ inputs.url }}`. Rule (b): untrusted variables are expanded without quotes, as in `FINAL_URL=$(echo $URL | sed "s/{VERSION}/$VERSION/g")`. An attacker-supplied input or release tag can therefore run shell commands. Fix: pass the values in through env: variables and quote every expansion.

Locations:

- `action.yml:87`
- `action.yml:88`
- `action.yml:89`

### github-env-injection (severity: high)

Step 'Compose URL' writes `FINAL_URL=$FINAL_URL` and `VERSION=$VERSION` to $GITHUB_ENV. Both values come from inputs.url, inputs.version and steps.latest_release.outputs.result, and their newlines are not removed first (no `printf '%s' ... | tr -d '\n\r'`). A value containing a newline can set any environment variable for later steps.

Locations:

- `action.yml:90`
- `action.yml:91`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.version || steps.latest_release.outputs.result }}" appears directly in run: block of step "Compose URL"; move to env: map

Locations:

- `action.yml:85`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.url }}" appears directly in run: block of step "Compose URL"; move to env: map

Locations:

- `action.yml:86`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 5fea427..89d5d5b 100644
--- a/action.yml
+++ b/action.yml
@@ -1,100 +1,106 @@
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
-    default: '2.15.0'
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
-  version:
-    description: 'Override the auto-detected version.'
-    required: false
-  custom-fork-owner:
-    description: 'Custom winget-pkgs fork owner'
-    required: false
-  ghes-token:
-    description: 'GHES authorization token'
-    required: false
-
-runs:
-  using: "composite"
-  steps:
-    - name: Check if Package Exists in winget-pkgs Repository
       uses: actions/github-script@v8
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
       uses: actions/github-script@v8
-      with:
-        script: |
-          const [owner, repo] = '${{ inputs.repo }}'.split('/');
-          const apiUrl = '${{ github.api_url }}';
-          const ghesToken = '${{ inputs.ghes-token }}'
-          try {
-            const data = apiUrl !== 'https://api.github.com'
-              ? await (async () => {
-                  const url = `${apiUrl}/repos/${owner}/${repo}/releases/latest`;
-                  const response = await fetch(url, ghesToken !== ''
-                    ? { headers: { 'Authorization': `token ${ghesToken}` } }
-                    : {}
-                  );
-                  return await response.json();
-                })()
-              : await (async () => {
-                  const { data } = await github.rest.repos.getLatestRelease({ owner, repo });
-                  return data;
-                })();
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
-        VERSION=${{ inputs.version || steps.latest_release.outputs.result }}
-        URL=${{ inputs.url }}
-        FINAL_URL=$(echo $URL | sed "s/{VERSION}/$VERSION/g")
-        echo "FINAL_URL=$FINAL_URL" >> $GITHUB_ENV
-        echo "VERSION=$VERSION" >> $GITHUB_ENV
-        echo "Final URL: $FINAL_URL"
-        echo "Version: $VERSION"
-
-    - name: Run Komac
       uses: michidk/run-komac@v2
-      with:
-        komac-version: ${{ inputs.komac-version }}
-        custom-fork-owner: ${{ inputs.custom-fork-owner }}
-        custom-tool: WinGet Updater
-        custom-tool-url: "https://github.com/michidk/winget-updater"
-        args: update ${{ inputs.identifier }} --version $VERSION --urls $FINAL_URL --submit --token ${{ inputs.komac-token }}
+name: 'WinGet Updater'
+description: 'Publish updates of your application to Windows Package Manager automatically.'
+
+branding:
+ 
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, github-env-injection, static-inline-injection, prior-fix

**Notes:**

Pinned the three uses: references to full commit SHAs: actions/github-script@v8 → ed597411d8f924073f98dfc5c65a23a2325f34cd and michidk/run-komac@v2 → b5627eaf2c8b839aa3be7580be1e2e5b72c13f91. In the 'Compose URL' step, inputs.version, the detected release tag and inputs.url now come in through env: instead of being pasted into the script. The URL list gets the same whitespace split upstream's unquoted 'echo $URL' did, but with globbing turned off. The {VERSION} placeholder is swapped in with bash string replacement instead of sed, so the version text is never read as a sed pattern. Newlines and carriage returns are removed from both values before they are written to $GITHUB_ENV, and every expansion is quoted. I re-applied the previous harden's changes, including the switch to LF line endings. Beyond the findings, the github-script steps now read inputs.identifier, inputs.repo, inputs.ghes-token and github.api_url from process.env, so these values are no longer pasted into the JavaScript. The run-komac args line is unchanged from upstream.

### Iteration 1

**Fixes applied:** publish-gate

**Notes:**

I added `result-encoding: string` to the `latest_release` github-script step in action.yml. Its result is now a plain tag string, like "7.7.1" with no added quotes. The "Compose URL" step's `INPUT_VERSION` env is the only thing that reads that output, and it expects a plain string, so this is the encoding it needs. Not tested here; the publish checks are re-run on the result. Nothing else was changed.

