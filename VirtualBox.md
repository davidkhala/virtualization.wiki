Prerequisite
- VBox 7.x with Extension Pack installed
- OCI tenancy
- IAM policy for your OCI user to manage OCI Compute
# Setup
1. Create key pair locally and upload it to OCI, as your user API signing key
2. Tweak your VBox Cloud Profile carefully
3. Test the connection
4. DONE



# Value
Use your favorite VBox tool to provision and manage cloud native VM.

qthelp://org.virtualbox/doc/ch01s16.html#cloud-vbox-oci-tasks

# TroubleShoot

Q: Export to OCI failed with VERR_CR_KEY_FORMAT_NOT_SUPPORTED
- currently, VB can not use the API keys created using the OCI web ui. Convert or [create a new API key pair locally](https://docs.oracle.com/en-us/iaas/Content/API/Concepts/apisigningkey.htm), and upload it to OCI. Remember to edit VB configuration since the key fingerprint may change.
