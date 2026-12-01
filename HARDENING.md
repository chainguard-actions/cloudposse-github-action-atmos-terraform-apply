<!-- markdownlint-disable -->

# Hardening Report: cloudposse--github-action-atmos-terraform-apply/v7.1.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cloudposse--github-action-atmos-terraform-apply/v7.1.0** was hardened automatically. 58 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml has composite steps that point at mutable tags instead of 40-char commit SHAs: actions/setup-node@v4, actions/checkout@v7, cloudposse/github-action-setup-atmos@v2, cloudposse/github-action-atmos-get-setting@v2, hashicorp/setup-terraform@v3, cloudposse-github-actions/install-gh-releases@v1, aws-actions/configure-aws-credentials@v4 (x3), cloudposse/github-action-terraform-plan-storage@v1 (x2), actions/cache@v4, infracost/actions/setup@v3.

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
- `action.yml:324`
- `action.yml:348`
- `action.yml:361`
- `action.yml:474`

### github-env-injection (severity: high)

Step 'Set atmos cli config path vars' writes a value from inputs.atmos-config-path to $GITHUB_ENV without stripping newlines: echo "ATMOS_CLI_CONFIG_PATH=$(realpath ${{ inputs.atmos-config-path }})" >> $GITHUB_ENV

Locations:

- `action.yml:82`

### github-env-injection (severity: high)

Step 'Define Job Control State Variables' writes inputs.debug straight to $GITHUB_ENV: echo "DEBUG_ENABLED=${{ inputs.debug }}" >> $GITHUB_ENV

Locations:

- `action.yml:223`

### github-env-injection (severity: high)

Step 'Set atmos cli base path vars' writes ATMOS_BASE_PATH to $GITHUB_ENV without stripping newlines. The value comes from steps.atmos-settings.outputs (base-path).

Locations:

- `action.yml:242`

### github-env-injection (severity: high)

Step 'Define Job Variables' builds STACK_NAME, COMPONENT_NAME, COMPONENT_PATH, the plan filenames and similar values from inputs.stack, inputs.component, inputs.sha and step outputs. It writes them to $GITHUB_OUTPUT without the printf | tr -d '\n\r' step (e.g. echo "stack_name=$STACK_NAME" >> $GITHUB_OUTPUT).

Locations:

- `action.yml:262`

### github-env-injection (severity: high)

Step 'Determine Plan File' writes steps.vars.outputs.* expressions straight to $GITHUB_OUTPUT (e.g. echo "plan_file=${{ steps.vars.outputs.retrieved_plan_file }}" >> $GITHUB_OUTPUT).

Locations:

- `action.yml:454`

### script-injection (severity: high)

Rule (a): ${{ inputs.atmos-config-path }} is placed directly in a run: block, unquoted, inside realpath: echo "ATMOS_CLI_CONFIG_PATH=$(realpath ${{ inputs.atmos-config-path }})" >> $GITHUB_ENV

Locations:

- `action.yml:82`

### script-injection (severity: high)

Rule (a): echo "DEBUG_ENABLED=${{ inputs.debug }}" >> $GITHUB_ENV

Locations:

- `action.yml:223`

### script-injection (severity: high)

Rule (a): step 'Check If GitHub Actions is Enabled For Component' places ${{ fromJson(steps.atmos-settings.outputs.settings).github-actions-enabled }} and atmos-pro-enabled directly in the run script.

Locations:

- `action.yml:230`

### script-injection (severity: high)

Rule (a): ATMOS_BASE_PATH="${{ fromJson(steps.atmos-settings.outputs.settings).base-path }}". Rule (b): realpath ${ATMOS_BASE_PATH:-./} is unquoted.

Locations:

- `action.yml:241`

### script-injection (severity: high)

Rule (a): step 'Define Job Variables' places ${{ inputs.stack }}, ${{ inputs.component }}, ${{ inputs.sha }} and ${{ fromJson(...).component-path }} directly in the script, e.g. STACK_NAME=$(echo "${{ inputs.stack }}" | sed 's#/#_#g') and COMPONENT_PATH=$( realpath ${{ fromJson(steps.atmos-settings.outputs.settings).component-path }}).

Locations:

- `action.yml:249`

### script-injection (severity: high)

Rule (a): step 'Plan prepare' places many expressions directly in the script, often unquoted: base_cmd+=" --identity=${{ inputs.identity }}", atmos terraform plan ${{ inputs.component }} --stack ${{ inputs.stack }}, -var "job:${{ github.job }}", -out=${{ steps.vars.outputs.renewed_plan_file }}, and sed -i "s/{{STACK_NAME}}/${{ inputs.stack }}/g". Rule (b): ${base_cmd} and ${TERRAFORM_PLAN_OUTPUT_FILE} are expanded unquoted.

Locations:

- `action.yml:383`

### script-injection (severity: high)

Rule (a): step 'Determine Plan File' places ${{ inputs.skip-plandiff }} and ${{ steps.vars.outputs.* }} directly in the script.

Locations:

- `action.yml:452`

### script-injection (severity: high)

Rule (a): step 'Check Whether Infracost is Enabled' places ${{ fromJson(steps.atmos-settings.outputs.settings).enable-infracost }} directly in the script.

Locations:

- `action.yml:466`

### script-injection (severity: high)

Rule (a): step 'Convert PLANFILE to JSON' runs ${{ fromJson(steps.atmos-settings.outputs.settings).command }} show -json "${{ steps.plan-file.outputs.plan_file }}" as the command itself.

Locations:

- `action.yml:483`

### script-injection (severity: high)

Rule (a): step 'Generate Infracost Diff' places ${{ steps.vars.outputs.plan_file }}, ${{ inputs.stack }} and ${{ inputs.component }} directly in the script.

Locations:

- `action.yml:490`

### script-injection (severity: high)

Rule (a): step 'Debug Infracost' runs cat ${{ steps.vars.outputs.plan_file }}.json with the expression unquoted.

Locations:

- `action.yml:506`

### script-injection (severity: high)

Rule (a): step 'Set Infracost Variables' places ${{ fromJson(steps.atmos-settings.outputs.settings).enable-infracost }} directly in the script.

Locations:

- `action.yml:516`

### script-injection (severity: high)

Rule (a): step 'Terraform Apply' places many expressions directly in the script: ${{ inputs.skip-plandiff }}, atmos terraform deploy ${{ inputs.component }} --stack ${{ inputs.stack }}, --planfile ${{ steps.plan-file.outputs.plan_filename }}, -var "infracost_details_diff_breakdown:${{ steps.infracost-diff.outputs.infracost_details_diff_breakdown }}", cd ${{ steps.vars.outputs.component_path }}, ${{ github.repository }} and ${{ github.run_id }}. Rule (b): ${base_cmd} is expanded unquoted.

Locations:

- `action.yml:527`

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
index 7def4bc..abb9714 100644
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
       uses: actions/checkout@v7
-
     - name: Set atmos cli config path vars
       shell: bash
+      env:
+        ATMOS_CONFIG_PATH: ${{ inputs.atmos-config-path }}
       run: |-
-        echo "ATMOS_CLI_CONFIG_PATH=$(realpath ${{ inputs.atmos-config-path }})" >> $GITHUB_ENV
-
+        safe_path=$(printf '%s' "$(realpath "$(printf '%s' "$ATMOS_CONFIG_PATH" | tr -d '\n\r')")" | tr -d '\n\r')
+        echo "ATMOS_CLI_CONFIG_PATH=$safe_path" >> $GITHUB_ENV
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
@@ -182,78 +194,76 @@ runs:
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
+        config: "opentofu/opentofu: \n  tag: ${{ startsWith(fromJson(steps.atmos-settings.outputs.settings).opentofu-version, 'v') && fromJson(steps.atmos-settings.outputs.settings).opentofu-version || format
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, github-env-injection, script-injection, static-inline-injection, prior-fix

**Notes:**

I fixed all findings in hardened/action/action.yml. Nothing has been run, so none of it is tested.

- **Pinned actions:** all 13 composite `uses:` references now point at full commit SHAs from lookup_action_sha, with the original tag kept as a `# tag` comment. The actions are setup-node, checkout, setup-atmos, atmos-get-setting, setup-terraform, install-gh-releases, configure-aws-credentials (3 places), terraform-plan-storage (2 places), cache and infracost/setup.
- **Expressions out of shell code:** every `${{ }}` expression is gone from the run: scripts. Inputs, step outputs, `fromJson(...)` settings and github context values are now passed in through each step's `env:` and used as quoted shell variables. Component, stack and plan file arguments were unquoted upstream and are now quoted.
- **Plan prepare:** `base_cmd` is now an array, so the `--identity=...` flag still drops out when identity is empty.
- **Terraform Apply:** upstream used `base_cmd` here but never set it, so it was always empty. I made it an empty array to keep that. `SKIP_INIT_FLAG` is also an array now.
- **Newline stripping:** every value written to `$GITHUB_ENV` / `$GITHUB_OUTPUT` (ATMOS_CLI_CONFIG_PATH, DEBUG_ENABLED, ATMOS_BASE_PATH, the Define Job Variables outputs and the Determine Plan File outputs) goes through `printf '%s' | tr -d '\n\r'` first.
- **realpath errors:** in the config-path and base-path steps, the `realpath` result is saved to a variable before cleaning, with `|| true`. Upstream ran `realpath` inside `echo`, so a failure didn't stop the step, and this keeps that.
- **Earlier fix:** the config-path change from the previous harden is re-applied in this cleaner form. That patch also reflowed some YAML; I left that out because it had no security effect.

**One small change in behaviour:** the Convert PLANFILE step now runs the setting's `command` as one quoted word (`"$SETTING_COMMAND" show -json ...`). If someone set it to a command with spaces in it (a program plus extra arguments), that will break. A plain `terraform` or `tofu` works the same as before.

### Iteration 2

**Fixes applied:** github-env-injection

**Notes:**

In the 'Set Infracost Variables' step, the infracost_diff_total_monthly_cost value now has newlines stripped (printf '%s' | tr -d '\n\r') before it is written to $GITHUB_OUTPUT. The value comes from a plain assignment, so if the command fails, errexit still stops the step as before. The breakdown output is base64 with --wrap 0, so it can't contain newlines and was left unchanged.

