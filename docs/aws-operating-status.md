# Source versions and deployment map

Updated: **28 November 2026**.

## Where the software is observed

AWS is the intended operating environment for CRAYS. The current cross-host check does **not** establish that every installed component has already moved there.

The AWS application host has running commerce, hospitality, CRM, project, collaboration, publishing and shared application services. PostgreSQL RDS is available in Zurich; application databases also exist as separate PostgreSQL containers. The shared and Club previews are Amplify applications in Frankfurt. ECR contains 25 image repositories in Zurich; the Club preview also uses a CodeCommit source repository.

XXL still has a running **OpenWearables 0.7.0** stack and a **Buzz/Frappe Events** development stack, along with retained development/database services. These were directly observed on 28 November. Their presence must not be erased from the description merely because the target environment is AWS.

The available XL observer explicitly permits only a fixed Member status command. A complete XL source/installation inventory was not obtained, and that access restriction was preserved.

The [component inventory](https://github.com/CraysWorld/crays-platform/blob/main/docs/component-inventory.md) gives the product roles and precise limits of the observations. Historical Vercel/Neon references do not establish a current dependency; conversely, this check does not certify that every old dependency or data source has been migrated.

## Find the source

- [Repository guide](repositories.md): applications, website concepts, native projects and integration repositories.
- [crays-web](https://github.com/CraysWorld/crays-web) (private): shared release assembly and independently retained source branches.
- [crays-platform](https://github.com/CraysWorld/crays-platform): shared applications, provider integration and component explanations.
- [crays-openclaw source index](https://github.com/CraysWorld/crays-openclaw/blob/main/CURRENT_SOURCE_BRANCHES.json) (private): independently owned branches and exact additional source checkpoints.
- [Public product/component map](https://github.com/CraysWorld/crays-platform/blob/main/docs/component-inventory.md): Chuck/OpenClaw/skills, Gym and nutrition, Buzz, Core, business services and native work.

The 28 November source pass preserved **3,465 additional exact source files (53,855,147 bytes)** across four private checkpoint branches: 2,896 existing project/skill/native inputs, five public Club release code files, and 564 code bodies read from actual AWS mounts. The manifests and archives retain exact hashes; a checkpoint remains distinct from a full buildroot or content corpus.

## Source is distinct from a release

A Git commit, a framework build ID, an image digest and an AWS deployment job identify different things. A later source commit does not prove a later successful deployment. Source checkpoints do not merge independent owner branches or enable their capabilities.

Automatic branch builds and automatic branch creation for the shared Amplify app were read as disabled during this source pass. No build, deployment, database change or product runtime modification was made.

## Remaining coverage

Twenty-two selected SaaS files and five actual AWS source bodies remain withheld for credential/private-key/fixture review; matched patterns are not asserted to be live credentials. Seven selected-manifest pin mismatches remain unqualified. The broader AWS mount/source hash audit has explicit exclusions and does not establish complete image-layer, provider-distribution, dependency or preferred-source coverage. Current Gym/Club working changes, protected bindings and corpus/media rights keep their own evidence.

GitHub therefore has additional verified current source, but **complete latest-source coverage across AWS, XXL and XL is not yet certified**. Credentials, customer records, private health data, database dumps and private runtime bindings are not source material for public GitHub.
