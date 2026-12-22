# dewom

Terraform plan summary CLI: dewom turns a long plan into a short list ordered by how much damage each change could do.

## The reviewing problem

A plan of 900 lines scrolls past. Somewhere in it a database shows `-/+`, meaning destroy and create again, because one immutable argument changed. Reviewers skim, approve and learn about it from monitoring.

## Usage

```sh
terraform plan -out=tf.plan
terraform show -json tf.plan | dewom
```

```
REPLACE  aws_db_instance.main          forced by: availability_zone
DESTROY  aws_s3_bucket.reports
UPDATE   aws_security_group.web        ingress now open to 0.0.0.0/0
UPDATE   12 resources                  tags only
CREATE   aws_sqs_queue.retry
```

Replacements and deletions come first and name the argument that forced them. Tag only updates are folded into one row.

## Gates

```sh
dewom --deny destroy:aws_db_* --deny replace:aws_db_*
```

A matching change makes the command exit 3. Teams usually allow an override through a label on the pull request, which keeps the intentional removal possible and the accidental one loud.

## Sensitive values

Plan JSON includes secrets in clear text. dewom prints argument names and, for marked values, only the word `changed`. Still treat the plan file itself as confidential and delete it when the job ends.

## Install

```sh
cargo install --path dewom
```

## Options

- `--markdown` for posting as a review comment.
- `--group-by module` when a repository manages many stacks.
- `--expand tags` to see the folded rows.
- `--risk rules.toml` to rank your own resource types higher, for instance a custom DNS module.
- `--moved` to list addresses that changed without any infrastructure change.

## Return codes

0 nothing destructive, 1 destructive changes present, 3 a deny rule matched, 2 input was not plan JSON.

## Limits

The summary is only as accurate as the plan. Drift that occurs between planning and applying is not visible, and some providers compute values late, showing `known after apply` where the real consequence is decided. Applying the saved plan file, not a fresh one, keeps what was reviewed and what runs identical. dewom also has no knowledge of what a resource contains, so an empty bucket and a ten year archive look alike.

## A review habit that helps

Post the summary as a comment and ask the author to write one sentence for every line marked `REPLACE` or `DESTROY`, saying why it is expected. Writing that sentence is where most surprises get noticed, long before a reviewer sees it. When the reason is a rename in the code, a `moved` block usually turns the frightening pair into no change at all, and the next summary confirms it.

For repositories with several environments, run it once per plan and label each comment, so a harmless change in staging is not mistaken for the same thing in production.

Old plan files expire in usefulness quickly. If a day has passed or someone else has applied in between, generate a new one and summarise it again before approving.
