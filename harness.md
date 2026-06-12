The ci.yaml in the repo (eap-fcc-api-to-s3/.harness/ci.yaml) does not contain the allowedValues(true,false) expression — we checked all 129 lines. The error originates inside the account.python_lambda_ci template (referenced via templateRef on line ~18, branch feat/EDP-318-tags), which is a separate Harness entity, not stored in this repo.

To fix:

	1.	In Harness UI, go to Account Settings → Templates (or wherever templates are managed for this org).
	2.	Open python_lambda_ci, switch to branch/version feat/EDP-318-tags.
	3.	Open the YAML tab, search (Ctrl+F) for allowedValues(true,false).
	4.	That variable currently has no default, e.g.:

value: <+input>.allowedValues(true,false)


	5.	Add a default:

value: <+input>.default(false).allowedValues(true,false)


	5.	(use true if that’s the more sensible default for that flag)
	6.	Save the template.
	7.	Re-run the eap_fcc_api_to_s3 pipeline.
