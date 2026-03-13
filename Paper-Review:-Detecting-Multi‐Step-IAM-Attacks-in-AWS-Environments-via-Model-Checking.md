## 1. Core Concept Overview
* The paper introduces a formal model-checking approach to detect multi-step privilege escalation attacks in AWS IAM. 
* It treats the cloud environment as a finite-state system where an attacker utilizes AWS actions to change the state of the organization and escalate privileges until a specific target is reached.

## 2. The 6-Step AWS IAM Policy Evaluation Logic
To accurately map attack paths, the tool's logic core must tightly replicate AWS's internal evaluation algorithm. The paper outlines this evaluation in 6 sequential steps:



1. **Deny Evaluation:** An explicit deny statement in any IAM policy that applies to the request results in a final decision of Deny.
2. **Organizations SCPs:** Absence of an allow statement in global AWS Organizations service control policies (implicit deny) results in a final decision of Deny.
3. **Resource-Based Policies:** Within the same account, the presence of an allow statement in a resource-based policy results in a final decision of Allow. For cross-account requests, absence of an allow statement in a resource-based policy results in a Deny.
4. **Identity-Based Policies:** The identity-based policies are evaluated and the absence of an allow statement results in a Deny.
5. **IAM Permissions Boundaries:** The permissions boundary is evaluated only if such exists. Absence of an allow statement results in a Deny.
6. **Session Policies:** Session policies are evaluated if the principal is a session principal and such a policy exists. Absence of an allow statement results in a Deny, otherwise, the final decision is Allow.

<img width="1784" height="720" alt="image" src="https://github.com/user-attachments/assets/ff3460fa-5921-42ac-8c21-dea67dedaf4b" />


## 3. Offline Evaluation Architecture
A critical design choice for scaling the tool and preventing API rate-limiting is executing the evaluation offline.
* **Dry-Running:** The execution of the model checker is done offline, meaning manual modifications can be applied to the organization setup file to dry-run a theoretical setup without having to apply the changes in AWS.
* **Automation Potential:** Getting the up-to-date organization setup can be automated by running the `GetAccountAuthorizationDetails` AWS action or other IAM read actions.

## 4. Actionable Engineering Takeaways for CloudSpider

### A. Distinguishing "Means" vs. "Ends"
To keep the graph database computationally efficient, do not model every AWS action.
* **Means Actions:** Means actions are used by the attacker to change the organization or the attacker states in the next step via a defined transition relation, advancing them toward the target.
* **Ends Actions:** The rest of the AWS actions are regarded as ends, i.e., potential targets for the attacker. In particular, all AWS read actions are not means, as we assume the attacker already knows what resources exist in the organization.

### B. Action Semantics (Graph Transitions)
When an attacker takes an action, it modifies the graph state:
* `AssumeRole` adds the IAM role to the credential list of the attacker.
* `PutRolePolicy` transfers the inline policy of a given IAM role to an updated state.


### C. Modeling Ephemeral Compute Pivoting
The paper provides explicit vectors for modeling ephemeral compute resources:
* **Lambda Functions:** A lambda function is modeled as a resource with an execution role. The semantics of `InvokeFunction` dictate that the function's execution role is added to the attacker's credentials list.
* **EC2 SSRF/SSH:** An EC2 instance is modeled as a resource with an IAM instance profile, and an IAM instance profile as a resource with an IAM role. A 'pseudo-action' for SSH access adds the associated instance profile role to the attacker's role credentials list.