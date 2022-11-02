# VirtualBox

Q: Export to OCI failed with VERR_CR_KEY_FORMAT_NOT_SUPPORTED
- currently, VB can not use the API keys created using the OCI web ui. Convert or [create a new API key pair locally](https://docs.oracle.com/en-us/iaas/Content/API/Concepts/apisigningkey.htm), and upload it to OCI. Remember to edit VB configuration since the key fingerprint may change.