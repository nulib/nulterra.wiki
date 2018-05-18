## Update Code

1. `git pull origin master`

## Bring Up Stack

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

## Bring Up [DONUT](https://github.com/nulib/donut)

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
