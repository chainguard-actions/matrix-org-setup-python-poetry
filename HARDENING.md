<!-- markdownlint-disable -->

# Hardening Report: matrix-org--setup-python-poetry/v2.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **matrix-org--setup-python-poetry/v2.0.0** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml references actions by mutable tags rather than full commit SHAs: 'uses: actions/setup-python@v4' (line 51), 'uses: actions/cache@v3' (line 74), 'uses: actions/cache@v3' (line 95).

Locations:

- `action.yml:51`
- `action.yml:74`
- `action.yml:95`

### script-injection (severity: high)

Rule (a) violated in step 'Install poetry from scratch': an expression is interpolated directly into the run script: 'run: python -m pip install --user poetry==${{ inputs.poetry-version }}'. A caller-controlled poetry-version value can inject shell commands. Pass it through an env var (e.g. POETRY_VERSION) and reference it quoted: "poetry==$POETRY_VERSION".

Locations:

- `action.yml:81`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.poetry-version }}" appears directly in run: block of step "Install poetry from scratch"; move to env: map

Locations:

- `action.yml:82`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index d8edfb5..3f337a4 100644
--- a/action.yml
+++ b/action.yml
@@ -71,15 +71,17 @@ runs:
 
     - name: Restore/cache poetry installation
       id: poetry-install-cache
       uses: actions/cache@v3
       with:
         path: ${{ steps.site-user-base.outputs.dir }}
         key: poetry-install-cache-${{ steps.get-os-version.outputs.cache_os_key }}-${{ steps.setup-python.outputs.python-version }}-${{ inputs.poetry-version }}
 
     - name: Install poetry from scratch
       if: "${{ steps.poetry-install-cache.outputs.cache-hit != 'true' }}"
-      run: python -m pip install --user poetry==${{ inputs.poetry-version }}
+      run: python -m pip install --user "poetry==$POETRY_VERSION"
       shell: bash
+      env:
+        POETRY_VERSION: ${{ inputs.poetry-version }}
 
     # Poetry manages a virtualenv for us. We're going to cache that too.
     # Again, we're following snok/install-poetry's README.

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, static-inline-injection, prior-fix

**Notes:**

I pinned the actions to full commit SHAs, with the tag kept in a comment: actions/setup-python@v4 is now 7f4fc3e22c37d6ff65e88745f38bd3157c663f7c, and both actions/cache@v3 uses are now 6f8efc29b200d32929f49075959781ed54ec270c. I also moved inputs.poetry-version out of the run script of the 'Install poetry from scratch' step and into an env var called POETRY_VERSION, which the script now reads quoted as "poetry==$POETRY_VERSION". That is the same change the previous harden made. Nothing was run to test these edits.

