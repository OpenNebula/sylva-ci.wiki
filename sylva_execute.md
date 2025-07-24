# Test Execution Guide

This section explains how tests are executed and how to access the logs for each test scenario.

## Schedule and Trigger

Test scenarios run automatically every weekday (Monday to Friday) at 01:00 CET.

## Accessing Test Logs

When a scenario begins, Asynq-based app captures logs for each step. These logs are essential for understanding what happened during the test, especially in the case of failures or unexpected behavior.

To access these logs go to the location `:3000/logs` in your browser, then explore the directory tree.
