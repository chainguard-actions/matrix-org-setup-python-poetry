<!-- markdownlint-disable -->

# Hardening Report: matrix-org--setup-python-poetry/v1.2.4

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **matrix-org--setup-python-poetry/v1.2.4** was hardened automatically. 9 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml has composite steps whose uses: refs are tags, not commit SHAs: 'uses: actions/setup-python@v4', 'uses: actions/cache@v3' (Restore/cache poetry installation), 'uses: actions/cache@v3' (Restore/cache poetry venv).

Locations:

- `action.yml:42`
- `action.yml:65`
- `action.yml:85`

### script-injection (severity: high)

Rule (a): an expression is put straight into the run: script in step 'Install poetry from scratch': 'run: python -m pip install --user poetry==${{ inputs.poetry-version }}'. The caller sets inputs.poetry-version, so shell metacharacters in it run as commands. Pass it through env: and quote it as "$POETRY_VERSION".

Locations:

- `action.yml:72`

### script-injection (severity: high)

Rule (a): an expression is put straight into the run: script in step 'Install project (no extras or groups)': 'run: poetry install -vv --no-interaction ${{ inputs.install-project != 'true' && '--no-root' || '' }}'. The expression can only produce a fixed string, but the check fails any ${{ }} inside a run: block.

Locations:

- `action.yml:111`

### script-injection (severity: high)

Rule (a): expressions are put straight into the run: script in step 'Install project with --extras...': 'run: poetry install -vv --no-interaction ${{ inputs.extras != '' && format('--extras="{0}"', inputs.extras) || '' }} --with="${{ inputs.groups }}" ${{ inputs.install-project != 'true' && '--no-root' || '' }}'. The caller controls inputs.extras and inputs.groups, so a value containing a double quote breaks out of the quoting and can inject commands.

Locations:

- `action.yml:118`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.poetry-version }}" appears directly in run: block of step "Install poetry from scratch"; move to env: map

Locations:

- `action.yml:73`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.install-project != 'true' && '--no-root' || '' }}" appears directly in run: block of step "Install project (no extras or groups)"; move to env: map

Locations:

- `action.yml:112`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.groups }}" appears directly in run: block of step "Install project with --extras=${{ inputs.extras }} --with=${{ inputs.groups }}"; move to env: map

Locations:

- `action.yml:119`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.install-project != 'true' && '--no-root' || '' }}" appears directly in run: block of step "Install project with --extras=${{ inputs.extras }} --with=${{ inputs.groups }}"; move to env: map

Locations:

- `action.yml:119`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index b15c1ba..86447c0 100644
--- a/action.yml
+++ b/action.yml
@@ -62,14 +62,16 @@ runs:
 
     - name: Restore/cache poetry installation
       id: poetry-install-cache
       uses: actions/cache@v3
       with:
         path: ${{ steps.site-user-base.outputs.dir }}
         key: poetry-install-cache-${{ steps.setup-python.outputs.python-version }}-${{ inputs.poetry-version }}
 
     - name: Install poetry from scratch
       if: "${{ steps.poetry-install-cache.outputs.cache-hit != 'true' }}"
-      run: python -m pip install --user poetry==${{ inputs.poetry-version }}
+      env:
+        POETRY_VERSION: ${{ inputs.poetry-version }}
+      run: python -m pip install --user "poetry==$POETRY_VERSION"
       shell: bash
 
     # Poetry manages a virtualenv for us. We're going to cache that too.
@@ -108,14 +110,28 @@ runs:
 
     - name: Install project (no extras or groups)
       if: inputs.extras == '' && inputs.groups == ''
-      run: poetry install -vv --no-interaction ${{ inputs.install-project != 'true' && '--no-root' || '' }}
+      env:
+        INSTALL_PROJECT: ${{ inputs.install-project }}
+      run: |
+        args=()
+        if [ "$INSTALL_PROJECT" != "true" ]; then args+=(--no-root); fi
+        poetry install -vv --no-interaction "${args[@]}"
       shell: bash
       working-directory: ${{ inputs.working-directory }}
 
     - name: Install project with --extras=${{ inputs.extras }} --with=${{ inputs.groups }}
       if: inputs.extras != '' || inputs.groups != ''
       # (Empty groups lists are fine.)
-      run: poetry install -vv --no-interaction ${{ inputs.extras != '' && format('--extras="{0}"', inputs.extras) || '' }} --with="${{ inputs.groups }}" ${{ inputs.install-project != 'true' && '--no-root' || '' }}
+      env:
+        INSTALL_PROJECT: ${{ inputs.install-project }}
+        EXTRAS: ${{ inputs.extras }}
+        POETRY_GROUPS: ${{ inputs.groups }}
+      run: |
+        args=()
+        if [ -n "$EXTRAS" ]; then args+=("--extras=$EXTRAS"); fi
+        args+=("--with=$POETRY_GROUPS")
+        if [ "$INSTALL_PROJECT" != "true" ]; then args+=(--no-root); fi
+        poetry install -vv --no-interaction "${args[@]}"
       shell: bash
       working-directory: ${{ inputs.working-directory }}
 

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, static-inline-injection, prior-fix

**Notes:**

All changes are in action.yml. I haven't run the action.

- **Pinned actions:** actions/setup-python is now pinned to commit 7f4fc3e22c37d6ff65e88745f38bd3157c663f7c (the v4 tag). Both actions/cache steps are pinned to 6f8efc29b200d32929f49075959781ed54ec270c (the v3 tag).
- **Install poetry step:** poetry-version now comes in through env as POETRY_VERSION and is used as "poetry==$POETRY_VERSION".
- **Both install-project steps:** the inline expressions are gone. Each step reads INSTALL_PROJECT, EXTRAS and POETRY_GROUPS from env and builds the poetry install command from a bash array. That array is the same as the previous patch, so this re-applies it.
- **Arguments match upstream:** extras and groups are still passed as one quoted argument each, the same as upstream's --extras="..." and --with="...". --extras is only added when extras is set, and --no-root only when install-project isn't 'true'.

