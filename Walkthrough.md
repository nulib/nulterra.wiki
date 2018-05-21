## Initial Setup

1. `git clone https://github.com/nulib/nulterra.git`
2. Create an [AWS IAM User](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_create.html) with **Programmatic Access**
3. Create a local AWS profile for that IAM user: `aws --profile PROFILE_NAME configure` (Note: Choose an AWS region no one on the same account is using or you will run into resource limit issues.)

## Iteration

### Set Up Shell and Update Code

1. `export AWS_PROFILE=PROFILE_NAME_FROM_ABOVE`
2. `git pull origin master`

### Bring Up Stack

1. `cd stack`
2. Create terraform.tfvars

    ```
    stack_name = "mystack"
    environment = "sandbox"
    hosted_zone_name = "devops-test.library.northwestern.edu"
    ec2_keyname = "my-pubkey"
    ec2_private_keyfile = "/path/to/private/key/file"
    tags = {
      Creator = "Me"
    }
    ```
3. Run `eval $(ssh-agent)`

4. Run `terraform init`:

    ```
    bucket: nulterra-state-sandbox
    key: mystack.stack.tfstate
    region: us-east-1
    ```

5. `terraform plan` and/or `terraform apply`

### Bring Up [DONUT](https://github.com/nulib/donut)

1. `cd applications/donut`

2. Create `terraform.tfvars` *pointing to the stack state*:

    ```
    stack_bucket = "nulterra-state-sandbox"
    stack_key    = "mystack.stack.tfstate"
    stack_region = "us-east-1"
    tags = {
      Creator = "Me"
    }
    ```

3. Run `terraform init` *pointing to the application state*:

    ```
    bucket: nulterra-state-sandbox
    key: mystack.donut.tfstate
    region: us-east-1
    ```

4. `terraform plan` and/or `terraform apply`