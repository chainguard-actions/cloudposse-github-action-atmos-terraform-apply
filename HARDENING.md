<!-- markdownlint-disable -->

# Hardening Report: cloudposse--github-action-atmos-terraform-apply/v7.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cloudposse--github-action-atmos-terraform-apply/v7.0.0** was hardened automatically. 58 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml has composite steps whose uses: refs are mutable tags, not 40-character commit SHAs: actions/setup-node@v4, actions/checkout@v4, cloudposse/github-action-setup-atmos@v2, cloudposse/github-action-atmos-get-setting@v2, hashicorp/setup-terraform@v3, cloudposse-github-actions/install-gh-releases@v1, aws-actions/configure-aws-credentials@v4 (3 times), cloudposse/github-action-terraform-plan-storage@v1 (2 times), actions/cache@v4, infracost/actions/setup@v3.

Locations:

- `action.yml:71`
- `action.yml:77`
- `action.yml:86`
- `action.yml:94`
- `action.yml:192`
- `action.yml:198`
- `action.yml:209`
- `action.yml:280`
- `action.yml:299`
- `action.yml:325`
- `action.yml:350`
- `action.yml:363`
- `action.yml:477`

### script-injection (severity: high)

Rule (a), step 'Set atmos cli config path vars': `echo "ATMOS_CLI_CONFIG_PATH=$(realpath ${{ inputs.atmos-config-path }})" >> $GITHUB_ENV` puts the input expression straight into the script, unquoted, inside a command substitution.

Locations:

- `action.yml:82`

### script-injection (severity: high)

Rule (a), step 'Define Job Control State Variables': `echo "DEBUG_ENABLED=${{ inputs.debug }}" >> $GITHUB_ENV` puts an input expression straight into the script.

Locations:

- `action.yml:223`

### script-injection (severity: high)

Rule (a), step 'Check If GitHub Actions is Enabled For Component': `if [[ "${{ fromJson(steps.atmos-settings.outputs.settings).github-actions-enabled }}" == "true" || ...` puts step outputs straight into the script.

Locations:

- `action.yml:230`

### script-injection (severity: high)

Rules (a) and (b), step 'Set atmos cli base path vars': `ATMOS_BASE_PATH="${{ fromJson(steps.atmos-settings.outputs.settings).base-path }}"` puts a step output straight into the script, and the next line expands it unquoted: `realpath ${ATMOS_BASE_PATH:-./}`.

Locations:

- `action.yml:241`
- `action.yml:242`

### script-injection (severity: high)

Rule (a), step 'Define Job Variables': the script embeds `${{ inputs.stack }}`, `${{ inputs.component }}`, `${{ inputs.sha }}` and `${{ fromJson(steps.atmos-settings.outputs.settings).component-path }}` directly. One example is `COMPONENT_PATH=$( realpath ${{ fromJson(steps.atmos-settings.outputs.settings).component-path }})`, which is also unquoted.

Locations:

- `action.yml:249`

### script-injection (severity: high)

Rule (a), step 'Plan prepare': the script embeds many expressions directly, including `${{ inputs.identity }}`, `${{ inputs.stack }}`, `${{ inputs.component }}`, `${{ inputs.branding-logo-image }}`, `${{ inputs.debug }}`, `${{ github.job }}` and `${{ steps.vars.outputs.* }}`. Examples are `base_cmd+=" --identity=${{ inputs.identity }}"`, `atmos terraform plan ${{ inputs.component }} --stack ${{ inputs.stack }}` (unquoted) and `sed -i "s/{{STACK_NAME}}/${{ inputs.stack }}/g"`.

Locations:

- `action.yml:384`

### script-injection (severity: high)

Rule (a), step 'Determine Plan File': `${{ inputs.skip-plandiff }}` and `${{ steps.vars.outputs.retrieved_plan_file }}` etc. are put straight into the script. Example: `echo "plan_file=${{ steps.vars.outputs.retrieved_plan_file }}" >> $GITHUB_OUTPUT`.

Locations:

- `action.yml:454`

### script-injection (severity: high)

Rule (a), step 'Check Whether Infracost is Enabled': `if [[ "${{ fromJson(steps.atmos-settings.outputs.settings).enable-infracost }}" == "true" ]]` puts a step output straight into the script.

Locations:

- `action.yml:468`

### script-injection (severity: high)

Rule (a), step 'Convert PLANFILE to JSON': `${{ fromJson(steps.atmos-settings.outputs.settings).command }} show -json "${{ steps.plan-file.outputs.plan_file }}" ...` runs a value taken from a step output as the command itself.

Locations:

- `action.yml:486`

### script-injection (severity: high)

Rule (a), step 'Generate Infracost Diff': `--project-name "${{ inputs.stack }}-${{ inputs.component }}"` and `--path="${{ steps.vars.outputs.plan_file }}.json"` put expressions straight into the script.

Locations:

- `action.yml:493`

### script-injection (severity: high)

Rule (a), step 'Debug Infracost': `cat ${{ steps.vars.outputs.plan_file }}.json` puts an unquoted step output straight into the script.

Locations:

- `action.yml:510`

### script-injection (severity: high)

Rule (a), step 'Set Infracost Variables': `if [[ "${{ fromJson(steps.atmos-settings.outputs.settings).enable-infracost }}" == "true" ]]` puts a step output straight into the script.

Locations:

- `action.yml:520`

### script-injection (severity: high)

Rule (a), step 'Terraform Apply': the script embeds many expressions directly, including `${{ inputs.skip-plandiff }}`, `${{ inputs.stack }}`, `${{ inputs.component }}`, `${{ inputs.branding-logo-image }}`, `${{ steps.infracost-diff.outputs.* }}`, `${{ steps.plan-file.outputs.plan_filename }}`, `${{ steps.vars.outputs.component_path }}`, `${{ github.repository }}` and `${{ github.run_id }}`. Examples are `atmos terraform deploy ${{ inputs.component }} --stack ${{ inputs.stack }}` and `cd ${{ steps.vars.outputs.component_path }}`.

Locations:

- `action.yml:545`

### github-env-injection (severity: high)

Step 'Set atmos cli config path vars' writes a value built from `${{ inputs.atmos-config-path }}` to $GITHUB_ENV with no `printf '%s' | tr -d '\n\r'` sanitization.

Locations:

- `action.yml:82`

### github-env-injection (severity: high)

Step 'Define Job Control State Variables' writes `DEBUG_ENABLED=${{ inputs.debug }}` to $GITHUB_ENV with no newline sanitization.

Locations:

- `action.yml:223`

### github-env-injection (severity: high)

Step 'Set atmos cli base path vars' writes ATMOS_BASE_PATH, which comes from the steps.atmos-settings base-path output, to $GITHUB_ENV with no newline sanitization.

Locations:

- `action.yml:242`

### github-env-injection (severity: high)

Step 'Define Job Variables' writes values built from inputs.stack, inputs.component, inputs.sha and the steps.atmos-settings component-path output (stack_name, component_name, component_slug, component_path, plan_file, retrieved_plan_filename, etc.) to $GITHUB_OUTPUT. They are not sanitized with `tr -d '\n\r'`, and the `sed 's#/#_#g'` step does not remove newlines.

Locations:

- `action.yml:262`

### github-env-injection (severity: high)

Step 'Determine Plan File' writes `plan_file=${{ steps.vars.outputs.retrieved_plan_file }}` / `plan_filename=...` (values derived from inputs) to $GITHUB_OUTPUT with no newline sanitization.

Locations:

- `action.yml:456`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.atmos-config-path }}" appears directly in run: block of step "Set atmos cli config path vars"; move to env: map

Locations:

- `action.yml:82`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.debug }}" appears directly in run: block of step "Define Job Control State Variables"; move to env: map

Locations:

- `action.yml:219`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.stack }}" appears directly in run: block of step "Define Job Variables"; move to env: map

Locations:

- `action.yml:245`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.component }}" appears directly in run: block of step "Define Job Variables"; move to env: map

Locations:

- `action.yml:247`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.sha }}" appears directly in run: block of step "Define Job Variables"; move to env: map

Locations:

- `action.yml:252`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.identity }}" appears directly in run: block of step "Plan prepare"; move to env: map

Locations:

- `action.yml:379`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.identity }}" appears directly in run: block of step "Plan prepare"; move to env: map

Locations:

- `action.yml:380`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.stack }}" appears directly in run: block of step "Plan prepare"; move to env: map

Locations:

- `action.yml:386`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.component }}" appears directly in run: block of step "Plan prepare"; move to env: map

Locations:

- `action.yml:386`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.component }}" appears directly in run: block of step "Plan prepare"; move to env: map

Locations:

- `action.yml:387`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.stack }}" appears directly in run: block of step "Plan prepare"; move to env: map

Locations:

- `action.yml:388`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.branding-logo-image }}" appears directly in run: block of step "Plan prepare"; move to env: map

Locations:

- `action.yml:390`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.branding-logo-url }}" appears directly in run: block of step "Plan prepare"; move to env: map

Locations:

- `action.yml:391`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.debug }}" appears directly in run: block of step "Plan prepare"; move to env: map

Locations:

- `action.yml:393`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.component }}" appears directly in run: block of step "Plan prepare"; move to env: map

Locations:

- `action.yml:395`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.stack }}" appears directly in run: block of step "Plan prepare"; move to env: map

Locations:

- `action.yml:396`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.plan-storage }}" appears directly in run: block of step "Plan prepare"; move to env: map

Locations:

- `action.yml:415`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.component }}" appears directly in run: block of step "Plan prepare"; move to env: map

Locations:

- `action.yml:417`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.stack }}" appears directly in run: block of step "Plan prepare"; move to env: map

Locations:

- `action.yml:418`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.component }}" appears directly in run: block of step "Plan prepare"; move to env: map

Locations:

- `action.yml:435`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.stack }}" appears directly in run: block of step "Plan prepare"; move to env: map

Locations:

- `action.yml:437`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.skip-plandiff }}" appears directly in run: block of step "Determine Plan File"; move to env: map

Locations:

- `action.yml:449`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.stack }}" appears directly in run: block of step "Generate Infracost Diff"; move to env: map

Locations:

- `action.yml:490`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.component }}" appears directly in run: block of step "Generate Infracost Diff"; move to env: map

Locations:

- `action.yml:490`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.stack }}" appears directly in run: block of step "Generate Infracost Diff"; move to env: map

Locations:

- `action.yml:495`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.component }}" appears directly in run: block of step "Generate Infracost Diff"; move to env: map

Locations:

- `action.yml:495`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.skip-plandiff }}" appears directly in run: block of step "Terraform Apply"; move to env: map

Locations:

- `action.yml:538`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.stack }}" appears directly in run: block of step "Terraform Apply"; move to env: map

Locations:

- `action.yml:544`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.component }}" appears directly in run: block of step "Terraform Apply"; move to env: map

Locations:

- `action.yml:544`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.component }}" appears directly in run: block of step "Terraform Apply"; move to env: map

Locations:

- `action.yml:545`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.stack }}" appears directly in run: block of step "Terraform Apply"; move to env: map

Locations:

- `action.yml:546`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.branding-logo-image }}" appears directly in run: block of step "Terraform Apply"; move to env: map

Locations:

- `action.yml:550`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.branding-logo-url }}" appears directly in run: block of step "Terraform Apply"; move to env: map

Locations:

- `action.yml:551`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.debug }}" appears directly in run: block of step "Terraform Apply"; move to env: map

Locations:

- `action.yml:553`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.component }}" appears directly in run: block of step "Terraform Apply"; move to env: map

Locations:

- `action.yml:555`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.stack }}" appears directly in run: block of step "Terraform Apply"; move to env: map

Locations:

- `action.yml:556`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.component }}" appears directly in run: block of step "Terraform Apply"; move to env: map

Locations:

- `action.yml:569`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.stack }}" appears directly in run: block of step "Terraform Apply"; move to env: map

Locations:

- `action.yml:570`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 51c29c7..fb0b4c4 100644
--- a/action.yml
+++ b/action.yml
@@ -42,10 +42,7 @@ inputs:
     default: 'false'
     required: false
   token:
-    description:
-      Used to pull node distributions for Atmos from Cloud Posse's GitHub repository. Since there's a default, this is typically
-      not supplied by the user. When running this action on github.com, the default value is sufficient. When running on
-      GHES, you can pass a personal access token for github.com if you are experiencing rate limiting.
+    description: Used to pull node distributions for Atmos from Cloud Posse's GitHub repository. Since there's a default, this is typically not supplied by the user. When running this action on github.com, the default value is sufficient. When running on GHES, you can pass a personal access token for github.com if you are experiencing rate limiting.
     default: ${{ github.server_url == 'https://github.com' && github.token || '' }}
   plan-storage:
     description: "Enable plan storage. Default: 'true'. Set to 'false' to disable plan storage."
@@ -63,35 +60,50 @@ outputs:
   status:
     description: Apply Status. Either 'succeeded' or 'failed'
     value: ${{ steps.apply.outputs.status }}
-
 runs:
   using: "composite"
   steps:
     - name: Install Node
       uses: actions/setup-node@v4
       with:
         node-version: 20
-
     - name: Checkout
       if: ${{ inputs.skip-checkout != 'true' }}
       uses: actions/checkout@v4
-
     - name: Set atmos cli config path vars
       shell: bash
+      env:
+        ATMOS_CONFIG_PATH: ${{ inputs.atmos-config-path }}
       run: |-
-        echo "ATMOS_CLI_CONFIG_PATH=$(realpath ${{ inputs.atmos-config-path }})" >> $GITHUB_ENV
-
+        safe_path=$(printf '%s' "$ATMOS_CONFIG_PATH" | tr -d '\n\r')
+        echo "ATMOS_CLI_CONFIG_PATH=$(realpath "$safe_path")" >> $GITHUB_ENV
     - name: Install Atmos
       if: ${{ inputs.atmos-version != '' }}
       uses: cloudposse/github-action-setup-atmos@v2
       with:
         atmos-version: ${{ inputs.atmos-version }}
         token: ${{ inputs.token }}
         install-wrapper: false
-
     - name: Get atmos settings
       id: atmos-settings
       uses: cloudposse/github-action-atmos-get-setting@v2
       with:
         # Here we do not process-templates because that requires terraform. Which we install after fetching the version
         # processing templates here can cause an issue where cached terraform versions conflict with the version we want to install
@@ -182,74 +194,70 @@ runs:
             stack: ${{ inputs.stack }}
             settingsPath: settings.integrations.github.gitops.artifact-storage.cosmos-endpoint
             outputPath: cosmos-endpoint
-
     - name: Install Terraform
       if: ${{ fromJson(steps.atmos-settings.outputs.settings).terraform-version != '' && fromJson(steps.atmos-settings.outputs.settings).terraform-version != 'null' }}
       uses: hashicorp/setup-terraform@v3
       with:
         terraform_version: ${{ fromJson(steps.atmos-settings.outputs.settings).terraform-version }}
         terraform_wrapper: false
-
     - name: Install Dependencies
       uses: cloudposse-github-actions/install-gh-releases@v1
       with:
         cache: true
-        config: |-
-          opentofu/opentofu: 
-            tag: ${{ startsWith(fromJson(steps.atmos-settings.outputs.settings).opentofu-version, 'v') && fromJson(steps.atmos-settings.outputs.settings).opentofu-version || format('v{0}', fromJson(steps.atmos-settings.outputs.settings).opentofu-version) }}
-            skip: ${{ fromJson(steps.atmos-settings.outputs.settings).opentofu-version == '' || fromJson(steps.atmos-settings.outputs.settings).opentofu-version == 'null' }}
-          suzuki-shunsuke/tfcmt: v4.14.0
-          terraform-docs/terraform-docs: v0.20.0
-
+        config: "opentofu/opentofu: \n  tag: ${{ startsWith(fromJson(steps.atmos-settings.outputs.settings).opentofu-version, 'v') && fromJson(steps.atmos-settings.outputs.settings).opentofu-version || format('v{0}', fromJson(steps.atmos-se
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, github-env-injection, static-inline-injection, prior-fix

**Notes:**

I fixed every finding in action.yml. Nothing has been run yet.

- **Pinned actions:** each of the 15 `uses:` references now points to a full commit SHA, looked up with lookup_action_sha, with the original tag kept as a comment (`# v4` etc.).
- **Expressions moved out of shell scripts:** in every `run:` step, all `${{ }}` expressions from inputs, steps.* outputs and atmos settings are now in the step's `env:` block. The script reads them as quoted variables.
- **github context values:** `github.job`, `github.repository` and `github.run_id` were replaced with the runner's built-in variables `$GITHUB_JOB`, `$GITHUB_REPOSITORY` and `$GITHUB_RUN_ID`.
- **Newline stripping:** before anything is written to `$GITHUB_ENV` or `$GITHUB_OUTPUT`, newlines are removed with `printf '%s' | tr -d '\n\r'`. This covers DEBUG_ENABLED, ATMOS_CLI_CONFIG_PATH, ATMOS_BASE_PATH, all the outputs of the 'Define Job Variables' step, and the 'Determine Plan File' outputs.
- **realpath failures:** upstream ran `realpath` inside `echo`'s arguments, so a failure there did not stop the step. I capture it with `|| true` to keep that behaviour.
- **Identity flag:** in 'Plan prepare', `base_cmd` was a string and is now a bash array (`--identity=$INPUT_IDENTITY`), expanded as `"${base_cmd[@]}"`.
- **Terraform Apply:** I left upstream's `${base_cmd}` in this step as is. It is never set in that step, so it expands to nothing, same as upstream. Note that this means apply and output never get the `--identity` flag, even though the plan step does. That's an upstream bug I didn't change.
- **Plan file conversion:** the atmos `command` setting (normally `terraform` or `tofu`) now comes from an env var and runs as `"$ATMOS_COMMAND"`.
- **prior-fix:** this pass reapplies the previous harden's security changes in action.yml. I left out its cosmetic changes (joining the token description and the install-gh-releases config onto one line), since they don't affect security.

### Iteration 2

**Fixes applied:** script-injection, github-env-injection

**Notes:**

Both findings are fixed in action.yml. I haven't run the action after the changes.

- script-injection: the 'Terraform Apply' step used `${base_cmd}` unquoted, but nothing in that step ever set it. It only ever held whatever the calling workflow left in the environment. The step now builds `base_cmd` as its own array, the same way 'Plan prepare' does (adding `--identity=...` when `inputs.identity` is set), and passes it as `"${base_cmd[@]}"` to both `atmos terraform deploy` and `atmos terraform output`.
- Behaviour change to check: when `inputs.identity` is set, both commands now get `--identity`. In upstream that value never reached this step, so they ran without it. Plan prepare already passed it, so this is probably what upstream intended. When identity is empty, nothing is added.
- github-env-injection: in the 'Set Infracost Variables' step, both values (`infracost_details_diff_breakdown` and `infracost_diff_total_monthly_cost`) are now passed through `printf '%s' ... | tr -d '\n\r'` before being written to `$GITHUB_OUTPUT`. Neither value normally spans more than one line (one is base64 with no line wrapping, the other a single field from jq), so the output should be unchanged.

