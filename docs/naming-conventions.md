# Naming Conventions

## Project Identity

| Item | Value |
| --- | --- |
| Project name | Cloud Launchpad |
| Project slug | `cloud-launchpad` |
| Primary service | `release-api` |
| Local database | `platformdb` |
| Local PostgreSQL container | `platform_postgres` |
| AWS region | `ap-south-1` |

## AWS Resource Naming

AWS resources use the following format:

```text
<project>-<environment>-<component>
```

## Environment Names

Only the following environment names should be used:

| Environments: |
| --- |
| local |
| dev |
| prod |

A staging environment may be added later if there is a demonstrated need.