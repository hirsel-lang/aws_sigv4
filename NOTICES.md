# Third-party notices

| Component | Use | Where | Source | License |
|---|---|---|---|---|
| AWS Signature Version 4 documentation | Signing and query-string authentication | `signing.hirsel` | [AWS](https://docs.aws.amazon.com/AmazonS3/latest/API/sigv4-query-string-auth.html) | Protocol facts |
| AWS Signature Version 4 Test Suite | Canonical requests, strings to sign, and Authorization field fixtures | `tests/signing.hirsel` | [botocore](https://github.com/boto/botocore/tree/68dc87f17df7e9645bd73eb81db04c4b956ec865/tests/unit/auth/aws4_testsuite) | [Apache-2.0](tests/LICENSE-AWS4-TESTSUITE). Copyright 2019 Amazon.com, Inc. or its affiliates. All Rights Reserved. |

Of the 34 aws4_testsuite groups, 27 exercise the authorization bytes and string to sign with an encoded URI, including both STS signing times. The obsolete folded field is refused. Six generic path normalization groups (get-relative, get-relative-relative, get-slash, get-slash-dot-slash, get-slash-pointless-dot, get-slashes) conflict with S3's literal key semantics in normalize-path.txt. The S3 consumer tests those keys without normalization.
