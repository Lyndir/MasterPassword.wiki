# JSON

Dates are in UTC, RFC-3339 format, `yyyy'-'MM'-'dd'T'HH':'mm':'ss'Z'`.
There are three sections:
- `export`: metadata on the export file and format.
- `user`: data on the user for whom an export is made.
- `sites`: data for each of the user's sites.

Each object has a few standardized properties, they are all described in the format below.  Then it permits application-specific extensions.  Extensions should always be keyed with the `_ext_` prefix.  The `_ext_mpw` key is reserved for the official Master Password apps.  Applications should always preserve extension data in files they process, regardless of whether they support those extensions or not, so as to avoid data loss.

The example below shows a few other potential extensions which are just random ideas and not specific to the format.

If `.export.redacted` is `true`, then the file MUST NOT contain any clear-text secrets.  For generated types, the `.sites.password` and the `.sites.questions.answer` keys MUST be `null` or missing.  For sites with stored passwords, the password MUST be the site's algorithm state for that password and type (currently, that means: BASE64(AES128-CBC(master-key, site-password))).

Example:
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