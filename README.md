# GitOps

> [!NOTE]
> This repository is a template made to run in Gitlab (and requires a Gitlab runner) \
> All instructions below cannot work from Github

<br>

## How to use

* In this repository, go to `Pipelines`
* If no Pipeline exist, create a new one
* On the Pipeline, click on the `run` button > select `plan` or `apply`
* A job has been launched, click on the Pipeline to see its logs

<br>

## How it works

* Terraform images
    * images `cosmotech-terraform-*` are built from Cosmo Tech Terraform modules and made available on Cosmo Tech registry `registry.cosmotech.com`
    * example: `registry.cosmotech.com/product/cosmotech-terraform-tenant`

<br>

* `gitlab-ci.yml`
    * contains agnostics jobs to run the Cosmo Tech Terraform images
        * 1 job for `plan`
        * 1 job for `apply`
    * each job can be independently **manually triggered** from Gitlab webui
    * **100% agnostic**
        * work with all Cosmo Tech Terraform modules
        * non-blocking flow
        * automatically detects content of `terraform.tfvars` to connect where it needs (work with any `cloud_provider`)

<br>

* `terraform.tfvars`
    * Filled `terraform.tfvars` taken from the Cosmo Tech Terraform modules (configure your variables in it)

<br>

* `.gitattributes`
    * Enforce LF format to avoid Gitlab jobs crash

<br>

## Authentication
* Credentials are stored in Gitlab admin env var *(Admin > Settings > CI/CD > Variables)*
* `registry.cosmotech.com`
    * Docker = Gitlab admin env var `$DOCKER_AUTH_CONFIG`
    * Helm = also using `$DOCKER_AUTH_CONFIG` like Docker, but dynamically auth within the workflow
* `Azure` = App Registration `gitlab-terraform` (Gitlab admin env variables `$AZURE_CLIENT_ID` & `$AZURE_CLIENT_SECRET`)

<br>
<br>
<br>

Made with :heart: by Cosmo Tech DevOps team
