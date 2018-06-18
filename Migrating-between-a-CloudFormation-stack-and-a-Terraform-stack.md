This is not a straight-up walkthrough. It's a guide on what commands to run and where to get the parameters to plug into them, but you still need to have a mental model of what's happening.

## Initial Setup

Create peering connection between old VPC and new VPC
Add route between old VPC and new VPC
Create IAM superuser and generate access keys

## Database Migration

### Query Rails environment for DB connection info:

    aws elasticbeanstalk describe-configuration-settings --application-name ${app} --environment-name ${app}-webapp | \
      jq -r '.ConfigurationSettings[].OptionSettings | map(select(.OptionName=="DATABASE_URL") | .Value)[]'

### Query Fedora environment for DB connection info:

Beanstalk:

    aws elasticbeanstalk describe-configuration-settings --application-name ${app} --environment-name repo-${app} | \
      jq -r '.ConfigurationSettings[].OptionSettings | map(select(.OptionName=="JVM Options") | .Value)[] | scan("-D(.+?)=(\\S+)") | .[0] + "=" + .[1]'

ECS:

    aws ecs describe-task-definition --task-definition $(aws ecs list-task-definitions | jq -r '.taskDefinitionArns[] | select(test("-fedora:"))') | \
      jq -r '.taskDefinition.containerDefinitions[0].environment | map(select(.name=="JAVA_OPTIONS") | .value)[] | scan("-D(.+?)=(\\S+)") | .[0] + "=" + .[1]'

    src_host=rdzalust7f561x.cj7l9tp2bmzi.us-east-1.rds.amazonaws.com
    dest_host=stack-s-db.cj7l9tp2bmzi.us-east-1.rds.amazonaws.com

    PGPASSWORD=${src_pwd} pg_dump -U ${src_db} -h ${src_host} -c ${src_db} | PGPASSWORD=${dest_pwd} psql -U ${dest_db} -h ${dest_host} ${dest_db}

## Fedora Migration

    # set AWS_* variables for superuser
    aws s3 sync s3://${old_fcrepo_binaries} s3://${new_fcrepo_binaries}

## Solr Migration

ssh to source solr instance

    # set AWS_* variables for superuser
    for core in avr donut arch; do
      curl http://localhost:8983/solr/admin/collections\?action\=BACKUP\&name\=${core}_transfer\&collection\=${core}\&location\=/data/backup
      aws s3 sync /var/app/solr-backup/#{core}_transfer s3://${transfer_bucket}
    done

ssh to target solr instance

    # set AWS_* variables for superuser
    for core in avr donut arch; do
      config=${core}
      if [[ $config = "avr" ]]; then config=avalon; fi
      aws s3 sync s3://${transfer_bucket} /var/app/solr-backup/#{core}_transfer
      curl http://localhost:8983/solr/admin/collections\?action=DELETE\&name\=${core}
      curl http://localhost:8983/solr/admin/collections\?action\=RESTORE\&replicationFactor\=3\&maxShardsPerNode\=1\&location\=/data/backup\&collection\=${core}\&collection.configName\=${config}\&name\=${core}
    done

## AVR Migration

    aws s3 sync s3://${source_masterfiles} s3://${target_masterfiles}
    aws s3 sync s3://${source_derivatives} s3://${target_derivatives}

## Donut Migration

ssh to source donut-webapp

    # set AWS_* variables for superuser
    aws s3 sync /var/app/donut-derivatives/ s3://${transfer_bucket}/donut-derivatives/

ssh to target donut-webapp

    # set AWS_* variables for superuser
    aws s3 sync s3://${transfer_bucket}/donut-derivatives/ /var/app/donut-derivatives/
    chown -R 1000:1000 /var/app/donut-derivatives

## Arch Migration

ssh to source arch-webapp

    # set AWS_* variables for superuser
    aws s3 sync /var/app/arch-derivatives/ s3://${transfer_bucket}/arch-derivatives/

ssh to target arch-webapp

    # set AWS_* variables for superuser
    aws s3 sync s3://${transfer_bucket}/arch-derivatives/ /var/app/arch-derivatives/
    chown -R 1000:1000 /var/app/arch-derivatives
