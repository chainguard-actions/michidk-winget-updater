<!-- markdownlint-disable -->

# Hardening Report: michidk--winget-updater/v1.1.7

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **michidk--winget-updater/v1.1.7** was hardened automatically. 6 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Compose URL' run block puts expressions straight into the shell script: `VERSION=${{ inputs.version || steps.latest_release.outputs.result }}` and `URL=${{ inputs.url }}`. Rule (b): it also uses workflow-controlled data without quotes in `FINAL_URL=$(echo $URL | sed "s/{VERSION}/$VERSION/g")`. Move the inputs into env: variables, quote every use, and don't put raw values into the sed expression.

Locations:

- `action.yml:85`
- `action.yml:86`
- `action.yml:87`

### github-env-injection (severity: high)

The 'Compose URL' step writes FINAL_URL and VERSION to $GITHUB_ENV (`echo "FINAL_URL=$FINAL_URL" >> $GITHUB_ENV`, `echo "VERSION=$VERSION" >> $GITHUB_ENV`). Both values come from inputs.url, inputs.version and steps.latest_release.outputs.result, and newlines are never stripped with `printf '%s' ... | tr -d '\n\r'`. A value containing a newline could set any environment variable for later steps.

Locations:

- `action.yml:88`
- `action.yml:89`

### unpinned-uses (severity: high)

Three composite steps reference actions by tag instead of a full commit SHA: `uses: actions/github-script@v8` (line 39), `uses: actions/github-script@v8` (line 55) and `uses: michidk/run-komac@v2` (line 94).

Locations:

- `action.yml:39`
- `action.yml:55`
- `action.yml:94`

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
index 5fea427..64d1478 100644
--- a/action.yml
+++ b/action.yml
@@ -1,100 +1,99 @@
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
+branding:
+  co
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, github-env-injection, unpinned-uses, prior-fix

**Notes:**

I fixed action.yml and switched its line endings from CRLF to LF, which the previous harden also did. In the 'Compose URL' step, the version and url expressions now go through env: (INPUT_VERSION, INPUT_URL), and every shell variable is quoted. The sed call is gone: the {VERSION} placeholder is now replaced with bash's own string substitution, with the replacement quoted, so characters like / or & in the version can't break or inject into a sed expression. Newlines and carriage returns are stripped from FINAL_URL and VERSION before they are written to $GITHUB_ENV. All three uses: references are now pinned to commit SHAs: actions/github-script@v8 to ed597411d8f924073f98dfc5c65a23a2325f34cd and michidk/run-komac@v2 to b5627eaf2c8b839aa3be7580be1e2e5b72c13f91. Nothing was run or tested. Two things I left as upstream had them because no finding covered them: the ${{ }} expressions inside the github-script JavaScript (identifier, repo, ghes-token), and the run-komac args line that builds its value from the inputs, including the token. That args value isn't a shell run: block.

