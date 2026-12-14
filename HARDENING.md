<!-- markdownlint-disable -->

# Hardening Report: matrix-org--setup-python-poetry/v1.2.5

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **matrix-org--setup-python-poetry/v1.2.5** was hardened automatically. 10 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml has composite steps that reference actions by mutable tags instead of 40-character commit SHAs: 'uses: actions/setup-python@v4' (line 51), 'uses: actions/cache@v3' (line 74) and 'uses: actions/cache@v3' (line 95).

Locations:

- `action.yml:51`
- `action.yml:74`
- `action.yml:95`

### script-injection (severity: high)

Rule (a): the 'Install poetry from scratch' step puts an expression straight into the run script: 'run: python -m pip install --user poetry==${{ inputs.poetry-version }}'. A crafted poetry-version value such as '1.2; malicious-cmd' would run as shell code. Pass it through env (e.g. POETRY_VERSION) and use "poetry==${POETRY_VERSION}" instead.

Locations:

- `action.yml:81`

### script-injection (severity: high)

Rule (a): the 'Install project (no extras or groups)' step puts an expression straight into the run script: 'run: poetry install -vv --no-interaction ${{ inputs.install-project != 'true' && '--no-root' || '' }}'. Any ${{ }} expression inside a run: block breaks this rule. Work out the flag in the shell from an env variable instead.

Locations:

- `action.yml:121`

### script-injection (severity: high)

Rule (a): the 'Install project with --extras/--with' step puts the extras and groups inputs straight into the run script: 'run: poetry install -vv --no-interaction ${{ inputs.extras != '' && format('--extras="{0}"', inputs.extras) || '' }} --with="${{ inputs.groups }}" ${{ inputs.install-project != 'true' && '--no-root' || '' }}'. A value containing '"' followed by shell metacharacters escapes the quoting and runs arbitrary commands. Move these values to env: variables and expand them double-quoted.

Locations:

- `action.yml:128`

### github-env-injection (severity: high)

The 'Locate poetry venv' step writes 'echo "dir=$(python -m poetry env info -p || echo $(pwd)/.venv)" >> "$GITHUB_OUTPUT"'. The value comes from the directory set by inputs.working-directory and from poetry config in the repo, so the caller controls it. It is written to GITHUB_OUTPUT without first being cleaned with printf '%s' ... | tr -d '\n\r', so a newline in the value could inject extra outputs.

Locations:

- `action.yml:89`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.poetry-version }}" appears directly in run: block of step "Install poetry from scratch"; move to env: map

Locations:

- `action.yml:82`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.install-project != 'true' && '--no-root' || '' }}" appears directly in run: block of step "Install project (no extras or groups)"; move to env: map

Locations:

- `action.yml:122`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.groups }}" appears directly in run: block of step "Install project with --extras=${{ inputs.extras }} --with=${{ inputs.groups }}"; move to env: map

Locations:

- `action.yml:129`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.install-project != 'true' && '--no-root' || '' }}" appears directly in run: block of step "Install project with --extras=${{ inputs.extras }} --with=${{ inputs.groups }}"; move to env: map

Locations:

- `action.yml:129`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 612b03f..7d6a4b8 100644
--- a/action.yml
+++ b/action.yml
@@ -71,14 +71,16 @@ runs:
 
     - name: Restore/cache poetry installation
       id: poetry-install-cache
       uses: actions/cache@v3
       with:
         path: ${{ steps.site-user-base.outputs.dir }}
         key: poetry-install-cache-${{ steps.get-os-version.outputs.cache_os_key }}-${{ steps.setup-python.outputs.python-version }}-${{ inputs.poetry-version }}
 
     - name: Install poetry from scratch
       if: "${{ steps.poetry-install-cache.outputs.cache-hit != 'true' }}"
-      run: python -m pip install --user poetry==${{ inputs.poetry-version }}
+      env:
+        POETRY_VERSION: ${{ inputs.poetry-version }}
+      run: python -m pip install --user "poetry==$POETRY_VERSION"
       shell: bash
 
     # Poetry manages a virtualenv for us. We're going to cache that too.
@@ -118,14 +120,34 @@ runs:
 
     - name: Install project (no extras or groups)
       if: inputs.extras == '' && inputs.groups == ''
-      run: poetry install -vv --no-interaction ${{ inputs.install-project != 'true' && '--no-root' || '' }}
+      env:
+        INPUT_INSTALL_PROJECT: ${{ inputs.install-project }}
+      run: |
+        args=()
+        if [ "$INPUT_INSTALL_PROJECT" != "true" ]; then
+          args+=(--no-root)
+        fi
+        poetry install -vv --no-interaction "${args[@]}"
       shell: bash
       working-directory: ${{ inputs.working-directory }}
 
     - name: Install project with --extras=${{ inputs.extras }} --with=${{ inputs.groups }}
       if: inputs.extras != '' || inputs.groups != ''
       # (Empty groups lists are fine.)
-      run: poetry install -vv --no-interaction ${{ inputs.extras != '' && format('--extras="{0}"', inputs.extras) || '' }} --with="${{ inputs.groups }}" ${{ inputs.install-project != 'true' && '--no-root' || '' }}
+      env:
+        INPUT_EXTRAS: ${{ inputs.extras }}
+        INPUT_GROUPS: ${{ inputs.groups }}
+        INPUT_INSTALL_PROJECT: ${{ inputs.install-project }}
+      run: |
+        args=()
+        if [ -n "$INPUT_EXTRAS" ]; then
+          args+=("--extras=$INPUT_EXTRAS")
+        fi
+        args+=("--with=$INPUT_GROUPS")
+        if [ "$INPUT_INSTALL_PROJECT" != "true" ]; then
+          args+=(--no-root)
+        fi
+        poetry install -vv --no-interaction "${args[@]}"
       shell: bash
       working-directory: ${{ inputs.working-directory }}
 

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, github-env-injection, static-inline-injection, prior-fix

**Notes:**

Pinned actions/setup-python@v4 (7f4fc3e2...) and actions/cache@v3 (6f8efc29..., x2) by SHA. Moved inputs.poetry-version, install-project, extras and groups into step env: and built poetry install args with bash arrays (extras/groups each stay a single argument, matching upstream's quoted --extras="..."/--with="..."). Locate poetry venv now captures output (|| true to preserve upstream echo semantics) and strips CR/LF before writing to GITHUB_OUTPUT. Re-applied the prior harden's changes.

