- `VBoxManage controlvm keyboardputscancode` allows you to send keystrokes to the virtual machine. This is particularly useful for virtual machines that are running headless.
  - Refers to https://www.virtualbox.org/ticket/7633
- [ClipBoard Sharing](https://www.cnblogs.com/ayseeing/p/4287571.html)
- 


# OCI Integration
Prerequisite
- VBox 7.x with Extension Pack installed
- OCI tenancy
- IAM policy for your OCI user to manage OCI Compute
## Setup
1. Create key pair locally and upload it to OCI, as your user API signing key
2. Tweak your VBox Cloud Profile carefully
3. Test the connection

## Connect
The connect is not a directly ssh connect. But a trouble-shooting `Console Connection` proxy attached to that instance

You still need to "Copy Command (serial) for Unix" and run it outside

## TroubleShoot

Q: Export to OCI failed with VERR_CR_KEY_FORMAT_NOT_SUPPORTED
- currently, VB can not use the API keys created using the OCI web ui. Convert or [create a new API key pair locally](https://docs.oracle.com/en-us/iaas/Content/API/Concepts/apisigningkey.htm), and upload it to OCI. Remember to edit VB configuration since the key fingerprint may change.
