# Polaris Internet Access Test Report

## Date
2026-03-26

## Test
`ctest -D ExperimentalSubmit` to `https://my.cdash.org` (port 443) from a compute node
via PBS job `6975804.polaris-pbs-01.hsn.cm.polaris.alcf.anl.gov` (queue: debug, account: gpu_hack).

## Result
**Compute node: NO internet access**

```
Submit failed, waiting 5 seconds...
Retry submission: Attempt 1 of 3
Submit failed, waiting 5 seconds...
Retry submission: Attempt 2 of 3
Submit failed, waiting 5 seconds...
Retry submission: Attempt 3 of 3
Error when uploading file: /home/hyoklee/core.iowarp/build/Testing/20260325-2246/Configure.xml
Error message was: Failed to connect to my.cdash.org port 443 after 0 ms: Could not connect to server
Problems when submitting via HTTP
```

**Login node: internet access OK**

The same `ctest -D ExperimentalSubmit` run from the login node succeeded immediately:

```
Uploaded: Configure.xml
Uploaded: Build.xml
Uploaded: Test.xml
Uploaded: Done.xml
Submission successful
```

## Conclusion
Polaris compute nodes do not have outbound internet access. Use the login node or
dedicated Data Transfer Nodes (`polaris-dtn.alcf.anl.gov`) for any internet-facing
operations such as data downloads or CDash submissions.
