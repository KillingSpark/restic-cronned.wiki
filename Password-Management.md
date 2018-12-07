# Repo-Passwords #
For convenience (and to be sure the keys can be read correctly from the keyring in use) the rc-keyutil should be used to set/get/delete the repo keys.

The Parameters are directly mapping to the arguments of [zalando/go-keyring](https://github.com/zalando/go-keyring)

Usage:

    rckeyutil set Service Username key
    rckeyutil del Service Username
    rckeyutil get Service Username

Example: Set a password '1234' with reference to the example jobs: 
    
    rckeyutil set restic-repo1 Apache 1234