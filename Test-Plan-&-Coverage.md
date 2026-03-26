## 1. Overview

This document describes the testing strategy and user acceptance criteria for the **Cross-Generational Recipe & Food Heritage Platform**. The plan covers both the **MVP (due 7 April 2026)** and the **Final Milestone (due 14 May 2026)**, with the primary focus on ensuring that the MVP delivers a correct, usable, and reliable product.

---

## 2. Testing Strategy

1. Testing Conventions
To maintain clear tracking of our testing efforts, we use the following issue-tracking conventions in our project board:

Labels: We utilize two primary labels for our testing issues:

test_unit

test_integration

Issue Structure: Every issue with implementation tag under MVP milestone represents a collection of core functionalities/features related to each other. These main issues' descriptions clearly define features (where each one has a sub-issue related to it) that needs to be completed to close the issue. For each feature an issue with label test_unit should be created after the implementation of correponding unit tests.
Before closing the main issue that contains sub issues with sub features at least single integration test should be written with a corresponding sub issue with label test_integration

For each main issue:
1. Unit Test for each sub feature
2. Integration Test for the main issue 