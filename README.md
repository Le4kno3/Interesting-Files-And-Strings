# Interesting-Files-And-Strings-For-Exposed-Secrets
These are list of interesting files and string that we look for obtaining where we could exposed secrets.

## 1. Folders
* Git - `.git`

## 2. Files
* Terraform - `.tfstate` or `.tfvars`

## 3. Content String
- Commonly "Known" Access Keys
    - AWS
      - `AKIA*` - Access Key Value
      - AWS key value prefixes
            Ref: https://github.com/swisskyrepo/InternalAllTheThings/blob/main/docs/cloud/aws/aws-access-token.md
- Commonly "Seen" Access Keys
  - `access_key`, `EC2_ACCESS_KEY_ID`, `EC2_SECRET_KEY_ID`, `SecretAccessKey`
- Commonly "Seen" passwords and credentials
    - `pass`
    - `password`
    - `creds`

# Other Interesting
- Interesting Headers
    - X-ERROR-CODE
    - X-REQUEST-ID
