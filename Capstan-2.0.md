The objective is to simplify and clarify how the tool is supposed to be used and what exact purpose it serves. Also possibly remove deprecated features and add new desired functionality.

# Criticism
- Confusion around 'capstan build' vs 'capstan package build'
	- 1st method uses 'layered' image approach similar logically to traditonal Dockerfile-like style
- Obsolete S3 packages location
        - Maybe just fix it
        - Do not use the mikelangelo repo as it is really old
- Obsolete openstack functionality
        - Possibly replace it with more generic terraform-based approach

# New Ideas
- Retire 'capstan build' and leave/improve 'capstan package build' method as a single one
- Support building/packaging using
	- rpm/deb files
	- Docker images
	- OSv *.manifest files
- Support/improve running LOCALLY on:
	- QEMU with virtiofs
	- firecracker
	- cloud hypervisor
- Support generating shell scripts for each option
- Support  provisioning to remote clouds
	- consider using terraform modules as way to deploy to all kinds of clouds
	- AWS
		- we need better support for KVM (nitro) instances
		- lookup how to speedup AMI creation - https://github.com/nanovms/ops/issues/974
	- GCE
	- Azure
		- hyperv support
- Same repo and new branch or completely new github project?