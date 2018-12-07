# Repo-Passwords #
For convenience (and to be sure the keys can be read correctly from the keyring in use) the rc-keyutil should be used to set/get/delete the repo keys.

The Parameters are directly mapping to the arguments of [zalando/go-keyring](https://github.com/zalando/go-keyring)

Usage:

    rc-keyutil set Service Username key
    rc-keyutil del Service Username
    rc-keyutil get Service Username

Example: Set a password '1234' with reference to the example jobs: 
    
    rc-keyutil set restic-repo1 Apache 1234