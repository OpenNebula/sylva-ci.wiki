# Test Execution Guide

This section explains how tests are executed and how to access the logs for each test scenario.

## Schedule and Trigger

Test scenarios run automatically every weekday (Monday to Friday) at 23:00 UTC.
The execution is triggered by a scheduled `flake update` that modifies a flake input. This update signals Hydra to detect the change and start running the defined test scenarios.

## Accessing Test Logs

When a scenario begins, Hydra captures logs for each step. These logs are essential for understanding what happened during the test, especially in the case of failures or unexpected behavior.

To access these logs:

1. Open the Hydra UI on the sylva-ci VM at port 3000.
2. Select the `sylva-ci` project to view its jobs and evaluations.
3. The main dashboard displays an overview of all jobs, with the latest runs shown under the `Evaluations` section. This section provides a combined summary of the results for both RKE2 and Kubeadm scenarios.
4. For detailed logs on a specific test, go to the `Jobs` section and select one of the following:
    * `x86_64-linux.sylva-ci-deploy-kubeadm`
    * `x86_64-linux.sylva-ci-deploy-rke2`
5. Within each job, you can explore the full logs for individual runs, including all build steps and dependencies involved in that scenario.

