# Deploy

Publish the approved work and follow the PR/MR until QA ships it.

**Input:** the Engineer's approval from the Test stage

1. Open or update the PR/MR and post the approved replies. The project's `config.md` defines the path:
   - **GitLab:** MR
   - **GitHub:** PR
2. Monitor comments, QA findings, pipeline and conflicts
3. Sort the comments and findings:
   - **Clear fix:** goes back to Build, without redoing Plan and Design
   - **Question, disagreement or scope change:** the Engineer decides
4. Every fix goes through the whole Test stage. Push and replies happen only after the Engineer's approval at the end of Test
5. Once the PR/MR is approved, QA validates, merges and deploys

The agent never merges or deploys. A hook blocks those commands, so it does not depend on the agent remembering the rule.

**Output:** PR/MR merged and deployed by QA
