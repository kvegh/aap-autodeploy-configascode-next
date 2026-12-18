# Seed the first Automation Hub

The first target has no origin Hub. Stage 70 uses the same local registry
credential, execution image and global default as a managed AAP. The first
transfer reads a private Drive archive. It does not import Hub tokens or
replace collection sync. Each target still downloads the declared certified,
validated and community collections from its configured remotes.

The Ansible runner needs rclone, Skopeo, GNU tar, temporary space for the
archive and its extracted files, HTTPS access to Drive and a trusted Gateway.
The protected configuration supplies the existing Drive account. The selected
administrator must be able to push to the target Hub. Do not pass passwords
on a command line.

## Transfer and repeat runs

The private inventory file `inventory/group_vars/all/images.yml` supplies
`aap_drive_ee` with `remote`, `dest`, `tag` and `sha256`. It also supplies
that same entry to `images_download`. Stage 22 skips present files and
checks the checksum on each run. A mismatch stops the job. The temporary
first AAP still downloads directly because it needs no hypervisor.
Managed Hub import from the staged file remains pending. The Base environment definition supplies the expected manifest
digest. Use a tar archive of a Skopeo directory with the original compressed
layers. Exporting a local container store can change the manifest.

The [Hub modules](https://console.redhat.com/ansible/automation-hub/repo/published/ansible/hub/)
manage repositories, tags and upstream sync. They cannot import an offline
image archive. [Red Hat describes pushing to the target Hub](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.7/administer-proc_obtain_images).
The local task uses the project's existing rclone transfer method for Drive.
[Skopeo copy](https://github.com/containers/skopeo/blob/main/docs/skopeo-copy.1.md)
preserves the digest. The task checks the archive before extraction, the
manifest before upload and the served manifest after upload. The extraction
keeps the working directory accessible even if the archive lacks a directory
execute bit. Temporary registry and Drive files are removed on normal success
and failure. Check for remaining private files after an interrupted process.

If the target tag matches the pinned digest, the task skips download and
upload. An unexpected digest or an error other than a missing manifest or
repository stops the run. Resolve that condition before retrying. Do not
replace an existing tag with different content.

## Offline check

To check the shared pin and download list without an archive, run
`ansible-playbook -i localhost, tests/check-bootstrap-image.yml --tags pin -e cac_repository_path=/private/checkout`.
For the full check, use a local copy of the exact archive and its matching private checkout.

```sh
ansible-playbook -i localhost, tests/check-bootstrap-image.yml \
  -e cac_repository_path=/private/checkout \
  -e image_archive=/private/image.tar
```

The check requires a valid archive, performs a local copy with Skopeo and
fails on any digest mismatch. It does not contact a registry. Live acceptance
also requires the first Hub upload, a successful project sync, an actual
AutoDeploy job and a second run with no replacement of the image or tokens.
