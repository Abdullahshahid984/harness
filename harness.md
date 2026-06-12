The pipeline fails with: "Error evaluating expression [<+input>.allowedValues(true,false)]: Current values 'null' are not in allowed values list"
This means there's a variable somewhere in the pipeline/template (account.python_lambda_ci, branch feat/EDP-318-tags) defined as a runtime input restricted to true/false with no default value. When the pipeline runs (especially via auto-trigger), no value is supplied, so it resolves to null and fails the check.
We already confirmed tag_value was missing its type/value and has now been fixed — but the error persists, meaning a different variable is the actual cause.
What we need to locate it:
Search the ci.yaml / python_lambda_ci template YAML (branch feat/EDP-318-tags) for the exact string:
allowedValues(true,false)
(Use Ctrl+F in the Harness YAML editor, or grep -n "allowedValues" harness/ci.yaml if working from a repo clone.)
Once found, the fix is to add a .default(...) to that expression. For example, if the variable is currently:
yamlvalue: <+input>.allowedValues(true,false)
Change it to:
yamlvalue: <+input>.default(false).allowedValues(true,false)
(use true if false doesn't make sense for that flag  pick whichever the pipeline should do automatically when not explicitly set, e.g. for a "skip SonarQube enforcement" type flag, false is usually the safer default).
After the edit:

Save the YAML.
Commit/push (PR feat/EDP-318-tags).
Re-run the eap_fcc_api_to_s3 pipeline.
