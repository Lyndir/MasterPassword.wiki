# JSON

## Format

1. Dates are in UTC, RFC-3339 format, `yyyy'-'MM'-'dd'T'HH':'mm':'ss'Z'`.
2. Standardized properties are described below.
3. Each object may contain application-specific extensions.  Objects that use dynamic keys (eg. `sites`) cannot contain extensions themselves.
4. Extension objects are keyed with the `_ext_` prefix.  The `_ext_mpw` key is reserved for official Master Password app extensions.
5. Applications must preserve unrecognized properties (including extensions) as they process the file, to avoid data loss.

## Standard Properties

The following properties MUST conform to their standardized definition:

| `export` block |
| ---------- |
| `.export` |
| Metadata on the export file and format. |
| `.export.format` |
| The version of the file format in use.  This page describes format version `1`. |
| `.export.date` |
| The date & time when the export file was written. |
| `.export.redacted` |
| If `true`, the file MUST NOT contain any clear-text secrets.  Any state must be encoded in accordance with its type.  If `false`, the file MUST contain clear-text values for every type, regardless of whether it is a stateful type or not. |

| `user` block |
| ---------- |
| `.user` |
| Data on the user for whom an export is made. |
| `.user.avatar` |
| The index of the avatar in the standard avatars list to represent the user. |
| `.user.full_name` |
| The user's identifier.  Should be his full legal name. |
| `.user.last_used` |
| The date & time of the last time the user has performed an operation. |
| `.user.key_id` |
| The hex-encoded SHA256 of the user's master key. |
| `.user.algorithm` |
| The version of the Master Password algorithm implementation used to derive the user's master key.  This is also the default version for any new sites the user creates.  Currently, the latest version is `3`. |
| `.user.default_type` |
| The default type to use when the user creates a new site.  Currently we recommend an initial value of `17` (ie. "Generated Long Password"). |

| `sites` block |
| ---------- |
| `.sites` |
| Data for each of the user's sites. |
| `.sites.<name>` |
| The identifier of the site described by the object.  Should be the site's standard domain name. |
| `.sites.<name>.counter` |
| The generation of this site's authentication token.  Incremented by the user if he needs to invalidate the current token.  Initially `1`. |
| `.sites.<name>.algorithm` |
| The version of the Master Password algorithm implementation used to derive the site's tokens.  Initially `.user.algorithm`. |
| `.sites.<name>.type` |
| The type to use for deriving the authentication token (eg. password) for this site.  Initially `.user.default_type`. |
| `.sites.<name>.password` |
| If `.export.redacted` is `true`, holds the type parameter (ie. unset for generated types, encrypted state for stateful types).  If `.export.redacted` is `false`, MUST contain the clear-text authentication token for the site. |
| `.sites.<name>.login_type` |
| The type to use for deriving the identification token (eg. login name) for this site.  Initially `30` (ie. "Generated Name"). |
| `.sites.<name>.login_name` |
| If `.export.redacted` is `true`, holds the type parameter (ie. unset for generated types, encrypted state for stateful types).  If `.export.redacted` is `false`, MUST contain the clear-text identification token for the site. |
| `.sites.<name>.uses` |
| The number of times the user has retrieved a token for this site. |
| `.sites.<name>.last_used` |
| The date & time the user has last retrieved a token for this site. |


| `questions` block |
| ---------- |
| `.sites.<name>.questions` |
| The recovery methods for this site. |
| `.sites.<name>.questions.<keyword>` |
| The identifier for the recovery method.  Could be a keyword to identify a security question. |
| `.sites.<name>.questions.<keyword>.type` |
| The type to use for deriving the recovery token (eg. security answer) for this site.  Initially `31` (ie. "Generated Phrase"). |
| `.sites.<name>.questions.<keyword>.answer` |
| If `.export.redacted` is `true`, holds the type parameter (ie. unset for generated types, encrypted state for stateful types).  If `.export.redacted` is `false`, MUST contain the clear-text recovery token for the site. |

## Sample

The example below shows a few other potential extensions which are just random ideas and not specific to the format.

```
{
    "export": {
        "format": 1,
        "date": "2017-06-24T18:45:17Z",
        "redacted": false,

        "_ext_signature_gpg": "iQEcBAEBCAAGBQJZTtteAAoJEDwVr2CJHly5bLEIALWCnxVn299i9ogp9uDEmmzO+6u8YAXcSpqUIWd/EnOL8hofiaSvYQh1Vxx7Xxrjhg6sWDzeHrUeQqRi23FX14P7bmBXfRjhqfEDSHH56mMQ9zqCFytxmtRN8VidCFIdHhnYGYssncR24m5VQiCyezMDVG1QrgSOfoZP5StAF3EdqqQnFBZlhPskAEE20WaqyLGuBT+yjADEWpPoZmnRLPvHAKx+BpDNSmXP/+NtCpCfUVD9hi4+F7qxNKq62lrmuN/IzRK8+JFd80q/QXXhNKot5J7h9trI50Yoh6p0xVef4pe/p2yf/nyyeL79qTCh3YvbMGSZqJt2YJPT0RNu9hk==fHAD",
        "_ext_sync_git": {
            "origin": "...",
            "commit": "...",
            "path": "..."
        }
    },

    "user": {
        "avatar": 4,
        "full_name": "Robert Lee Mitchell",
	"last_used": "2017-06-24T18:45:17Z",
        "key_id": "a636f54415916d6a0a3f5dd9c2b9cfe94388616df31509f0d40209846a6d112a",

        "algorithm": 3,
        "default_type": 17,

        "_ext_mpw": {
            "save_key": true,
            "touch_id": true
        }
    },

    "sites": {
        "twitter.com": {
	    "type": 17,
            "counter": 1,
            "algorithm": 3,
            "password": "VemfYuquPosi7,",

            "login_name": "rmitchell",
            "login_generated": false,

            "uses": 7,
            "last_used": "2017-06-24T18:45:17Z",

            "questions": {
                "": {
                    "answer": "veyy jap suxnuya ruh"
                },
                "mother": {
                    "answer": "lin wetwibuja mano"
                }
            },

            "_ext_mpw": {
                "url": "https://twitter.com"
            }
        }
    }
}
```