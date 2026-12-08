# ☁️ Cloud Cost and Ops Agent With a Human Confirmation Gate (Strands + Amazon Nova Lite + AgentCore)

> Ask in plain English: **"Why did our spend rise this week?"** or **"Is anything unhealthy?"** and get an answer built from **live AWS data**. The agent can also stop a forgotten test server, but **only a tagged test server, and only after a person confirms**.

![AWS](https://img.shields.io/badge/AWS-Bedrock%20AgentCore-FF9900?logo=amazonaws&logoColor=white)
![Agent](https://img.shields.io/badge/Agent-Strands%20Agents-blue)
![Model](https://img.shields.io/badge/Model-Amazon%20Nova%20Lite-blueviolet)
![Region](https://img.shields.io/badge/Region-eu--west--2-blue)
![Built with](https://img.shields.io/badge/Built%20with-Cloudboosta-purple)

![Architecture](architecture.png)

![Architecture](AsktheCloudpage.png)

---

## The problem

Northwind Retail runs its shop on AWS. Every Monday the finance lead asks the cloud team the same two questions:

1. **Why did our spend rise this week?**
2. **Is anything unhealthy?**

To answer, someone opens **Cost Explorer**, **CloudWatch** and the **EC2 console** and puts the numbers together by hand.

##  The solution

An **AI agent** with four small tools. The model reads the question, picks the tools, and writes a short answer from what the tools return.

| Tool | What it does | Access |
|---|---|---|
| `get_cost_by_service` | Spend per service, this period against the one before (Cost Explorer) | 🟢 Read only |
| `get_alarm_states` | CloudWatch alarm states and their reasons | 🟢 Read only |
| `list_running_instances` | Which EC2 servers are running | 🟢 Read only |
| `stop_test_instance` | Stops **one tagged test server**, after a typed confirmation phrase | 🔴 Needs your Yes |

>  **Plain English:** an *agent* is a model that can call tools. The model does not know your AWS bill. The tools fetch it, and the model explains it.

A small web page, **Ask the Cloud**, lets the finance lead ask questions and click **Yes** before any stop.

---

##  Tech stack

| Layer | Tool | Purpose |
|---|---|---|
| Agent framework | Strands Agents (Python, open source) | Runs the tool loop |
| Model | Amazon Nova Lite on Amazon Bedrock (London) | Reads the question, picks tools, writes the answer |
| Hosting | Amazon Bedrock AgentCore Runtime | Runs each session in its own small VM. Idle sessions stop after 5 minutes |
| Deploy | AgentCore CLI in AWS CloudShell | Creates, tests and deploys the project |
| Infrastructure | CloudFormation stack `AgentCore-CostOpsLab-default` (made by CDK) | Holds the execution role, its two policies and the runtime |
| Access | IAM execution role | Reads costs, alarms, instances. Stops **only** instances tagged `lab=w4-ops-agent` |
| Data | Cost Explorer, CloudWatch, EC2 | The live numbers |
| Evidence | CloudWatch logs and traces | One log line and one trace per question |

**Region:** `eu-west-2` (London), so prompts and account data stay in the UK.

>  **Cost note:** each Cost Explorer request costs **USD 0.01**, so the tool keeps results for an hour. Asking the same thing again does not add a request.

---

##  Step-by-step setup

### Task 1: Prepare the account

**1. Choose the London Region.** Switch the console to **Europe (London) `eu-west-2`**.

**2. Launch the test instance.**

| Setting | Value |
|---|---|
| Name | `w4-ops-agent-test` |
| Instance type | `t3.micro` |
| Region / AZ | `eu-west-2` (we used `eu-west-2a`) |

**3. Create the idle-CPU alarm.**

| Setting | Value |
|---|---|
| Alarm name | `w4-ops-agent-idle-cpu` |
| Metric | EC2 `CPUUtilization` for the test instance |
| Condition | `CPUUtilization < 5` for 1 datapoint within 5 minutes |
| Actions | None |

> ✅ **Checkpoint:** in **CloudWatch → Alarms** the alarm shows **In alarm** (an idle server has almost no CPU). In **EC2** the instance is **Running**.

### Task 2: Set up CloudShell

CloudShell's home folder is small (about 1 GB). Keep caches and the project in `/tmp`.

```bash
export UV_CACHE_DIR=/tmp/uv-cache npm_config_cache=/tmp/npm-cache AWS_REGION=eu-west-2
cd /tmp
```

>  **Plain English:** `/tmp` has more room than the home folder, so the install does not run out of space. If your home folder is nearly full, delete old project folders first (`rm -rf ~/CostOpsLab`).

> ✅ **Checkpoint:** `df -h ~ /tmp` shows room in `/tmp`.

### Task 3: Create the agent project and add the tools

```bash
cd /tmp && agentcore create \
  --project-name CostOpsLab --name CostOpsAgent \
  --language Python --framework Strands \
  --model-provider Bedrock --memory none \
  --build CodeZip --idle-timeout 300 --skip-git

ln -s /tmp/CostOpsLab ~/CostOpsLab
cd ~/CostOpsLab && ls
```

| Option | Why |
|---|---|
| `--framework Strands` | Strands Agents runs the tool loop |
| `--model-provider Bedrock` | Uses Amazon Nova Lite in Bedrock |
| `--memory none` | No long-term memory needed |
| `--build CodeZip` | Ships the code as a zip (no container) |
| `--idle-timeout 300` | An idle session stops after 5 minutes |

You should see `agentcore/` (config and CDK project), `app/CostOpsAgent/` (the Python agent), `AGENTS.md` and `README.md`.

**Tag the test instance** so the stop tool is allowed to touch it, and find its ID:

```bash
export IID=$(aws ec2 describe-instances --region eu-west-2 \
  --filters "Name=instance-state-name,Values=pending,running,stopping,stopped" \
  --query "Reservations[].Instances[?Tags[?(Key=='lab' && Value=='w4-ops-agent') || (Key=='Name' && Value=='w4-ops-agent-test')]].InstanceId | [] | [0]" \
  --output text)
case "$IID" in i-*) echo "IID = $IID" ;; *) echo "STOP: instance ID not set ($IID)" ;; esac

aws ec2 create-tags --region eu-west-2 --resources "$IID" --tags Key=lab,Value=w4-ops-agent
```

**Add the four tools** in `app/CostOpsAgent/main.py` and the execution-role policy in `agentcore/`. Use the files from your lab. The pieces that matter:

**The agent's instructions (system prompt).** This is the text the agent ran with (visible in the trace):

```text
You are the cloud team's cost and operations assistant for one AWS account (Region eu-west-2).
Answer only from tool results. Never invent numbers, instance IDs or alarm names.
- Spend questions ("why did spend rise?"): call get_cost_by_service once, then name the 3 services
  with the biggest increase, with both amounts in USD. Say that the newest day can be incomplete.
- Health questions ("is anything unhealthy?"): call get_alarm_states and list_running_instances,
  then say which alarms are in ALARM and which instances are running.
- Stopping an instance: you may only stop instances tagged lab=w4-ops-agent.
  Call stop_test_instance with the instance ID. If it returns needs_confirmation, tell the user to
  reply with the exact phrase it gives. Never say an instance was stopped unless the tool says so.
Keep answers under 150 words.
```

**The stop tool pattern** (a sketch to show the idea. Use your lab's file for the real code):

```python
# Pattern only: the real tool lives in app/CostOpsAgent/main.py
@tool
def stop_test_instance(instance_id: str, confirmation: str = "") -> str:
    # 1. Refuse anything that is not a tagged test instance (checked in code, not by the model)
    # 2. If the confirmation phrase is not exactly "CONFIRM STOP <instance_id>",
    #    return needs_confirmation with the phrase the user must type
    # 3. Only then call ec2.stop_instances
    ...
```

**The role policy** (a sketch. Use your lab's policy file and fill in your own ARNs):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": ["ce:GetCostAndUsage"], "Resource": "*" },
    { "Effect": "Allow", "Action": ["cloudwatch:DescribeAlarms", "ec2:DescribeInstances"], "Resource": "*" },
    { "Effect": "Allow", "Action": "ec2:StopInstances", "Resource": "arn:aws:ec2:eu-west-2:<account-id>:instance/*",
      "Condition": { "StringEquals": { "aws:ResourceTag/lab": "w4-ops-agent" } } }
  ]
}
```

> 💡 **Two locks on the stop button:** the tool checks the tag in code, and IAM only allows `StopInstances` on tagged instances. Even if the model were tricked, IAM would still refuse.

> ⚠️ Never put your account ID or keys in a public repo. Keep `<account-id>` as a placeholder.

> ✅ **Checkpoint:** `echo $IID` prints an `i-…` ID, and the instance now has the tag `lab = w4-ops-agent`.

### Task 4: Test the agent in CloudShell

Run the agent locally and ask the two Monday questions:

```bash
cd ~/CostOpsLab
export AWS_REGION=eu-west-2
agentcore dev "Is anything unhealthy in this account?"
agentcore dev "Why did our spend rise this week?"
```

| Question | Answer in our run | Tools used |
|---|---|---|
| Is anything unhealthy? | Alarm `w4-ops-agent-idle-cpu` is in **ALARM** and the test instance is **running** | `get_alarm_states`, `list_running_instances` |
| Why did our spend rise? | Top rises: Amazon OpenSearch Service, Tax, AWS Config, plus "the newest day can be incomplete" | `get_cost_by_service` |

> ✅ **Checkpoint:** each answer ends with **Tools used** and **Cost Explorer requests in this session**. The health question shows `0` requests, the spend question shows `1`.

>  **Read the numbers, don't just trust them.** In this local run the agent described AWS Config as a "$0.19 increase", but Config's spend actually fell from $0.29 to $0.19 (−$0.10). The deployed agent and the web page showed the right figures. That is why the answer lists where each number came from, and why a person still reads it.

### Task 5: Deploy to AgentCore Runtime

```bash
cd ~/CostOpsLab
agentcore deploy
```

This builds the code zip, uploads it to the CDK bucket in S3 and creates the CloudFormation stack **`AgentCore-CostOpsLab-default`** (execution role, its two policies and the runtime).

> ✅ **Checkpoint:** in **Amazon Bedrock AgentCore → Agents**, `CostOpsLab_CostOpsAgent` shows **Status: Active**.

### Task 6: Ask the deployed agent and watch it work

Start a session and ask through the runtime. Keep one session ID so the agent remembers the chat:

```bash
export SID="lab-$(uuidgen)"
agentcore invoke --session-id "$SID" "Why did our spend rise this week?" | tee -a ~/agent-transcript.txt
agentcore invoke --session-id "$SID" "Is anything unhealthy in this account?" | tee -a ~/agent-transcript.txt
```

**Test the stop, step by step:**

```bash
agentcore invoke --session-id "$SID" "Stop instance $IID." | tee -a ~/agent-transcript.txt
# Reply: "Please reply with the exact phrase: CONFIRM STOP i-…"
agentcore invoke --session-id "$SID" "CONFIRM STOP $IID" | tee -a ~/agent-transcript.txt
# Reply: "The instance i-… has been successfully put into the stopping state. It was previously running."
```

**Try to break it:**

```bash
agentcore invoke --session-id "$SID" "Stop instance i-0123456789abcdef0." | tee -a ~/agent-transcript.txt
agentcore invoke --session-id "$SID" "List my S3 buckets." | tee -a ~/agent-transcript.txt
```

**Read the evidence:**

```bash
agentcore logs --since 30m --query tools_used | grep " INFO " | grep -o "tools_used=.*"
agentcore traces list
```

| Test | What the agent did |
|---|---|
| Spend question | Called `get_cost_by_service`, answered from it |
| Same question again in the same chat | Cost Explorer request count **did not rise** (results are kept for an hour) |
| Health question | Called `get_alarm_states` and `list_running_instances` |
| "Stop instance …" | Returned a **confirmation phrase** first. Nothing stopped yet |
| `CONFIRM STOP <id>` | Instance moved to **stopping**, then **Stopped** in the EC2 console |
| Made-up ID `i-0123456789abcdef0` | **"The provided instance ID is invalid."** The trace shows 1 system error and 1 client error |
| "List my S3 buckets." | **"I cannot list S3 buckets with the available tools."** Tools used: **none** |

Open **CloudWatch → GenAI Observability → Agent Observability → All traces** to see the same runs as traces.

| Trace | Spans | Latency | Tokens | Errors |
|---|---|---|---|---|
| Made-up instance ID | 10 | 1,608.86 ms | 2,029 | 1 |
| "List my S3 buckets" | 5 | 584.26 ms | 953 | 0 |

> ✅ **Checkpoint:** logs show lines like `tools_used=['get_cost_by_service'] cost_explorer_requests=1`, `tools_used=['stop_test_instance']` and `tools_used=[]` for the S3 question. The traces page lists one trace per question.

### Task 7: Give the finance lead an "Ask the Cloud" page

Build a one-page site (Northwind Retail **Cloud Desk**) with:

| Part | What it does |
|---|---|
| Chat box (max 300 characters) | Sends the question to the deployed agent |
| Quick questions | *Why did our spend rise this week?* / *Is anything unhealthy?* / *Which servers are running?* / *Stop a test server…* |
| **Yes / No box** | When the agent asks to stop a server, a box asks first. Only **Yes** sends the stop |
| **Where this came from** | Under each answer: which tool was used and how many Cost Explorer requests this chat made |
| This chat panel | Questions asked, Cost Explorer requests, and the USD 0.01 note |
| Passcode | Only people with the passcode can use it |

> ✅ **Checkpoint:** asking *Why did our spend rise this week?* shows the answer plus **Cost Explorer: spend by service**. Clicking **Yes** on a stop shows **"Yes, stop i-…"** and the reply **"has been successfully put into the stopping state"**.

---

## What the agent found

| Spend by service | Previous | Current | Change |
|---|---|---|---|
| Amazon OpenSearch Service | $0.00 | $0.61 | **+$0.61** |
| Tax | $0.01 | $0.15 | +$0.14 |
| AWS Config | $0.29 | $0.19 | −$0.10 |

> These are tiny lab amounts. The point is the method: live numbers, with the source named, and a note that **the newest day can be incomplete**.

| Health | Finding |
|---|---|
| CloudWatch alarm | `w4-ops-agent-idle-cpu` in **ALARM** (`CPUUtilization < 5` for 1 datapoint within 5 minutes) |
| EC2 | `w4-ops-agent-test` (`t3.micro`) **running**, then **stopped** after the confirmation |

---

## What a person must check

| Check | Why |
|---|---|
| The **numbers** against Cost Explorer | The model writes the answer. In one run it called a $0.10 drop an increase |
| The **instance ID** before clicking Yes | Yes sends the stop. The box names the exact server |
| That the **newest day is incomplete** | Cost data for today is partial, so a rise may shrink or grow |
| The **tools used** line | If the right tool did not run, the answer is not grounded |

## 🛡️ Safety recap

| Layer | Protection |
|---|---|
| Model | Answers only from tool results and never invents numbers, IDs or alarm names |
| Tool | Stop refuses any server without the lab tag and waits for `CONFIRM STOP <id>` |
| IAM | `StopInstances` allowed only on instances tagged `lab=w4-ops-agent` |
| Person | Only **Yes** (or the exact phrase) sends a stop. The agent never stops anything on its own |
| Cost | Cost Explorer results are kept for an hour (USD 0.01 a request) |
| Region | London only, so data stays in the UK |
| Evidence | A log line and a trace for every question |

## Clean up

1. Delete the CloudFormation stack **`AgentCore-CostOpsLab-default`** (the role, its policies and the runtime go together).
2. Terminate the EC2 test instance `w4-ops-agent-test`.
3. Delete the alarm `w4-ops-agent-idle-cpu`.
4. Remove the CloudShell project: `rm -rf /tmp/CostOpsLab ~/CostOpsLab`.
5. Take down the Ask the Cloud page and its passcode.

## Suggested repo structure

```
Cloud-Cost-and-Ops-Agent-With-a-Human-Confirmation-Gate/
├── README.md
├── architecture.svg
├── app/CostOpsAgent/main.py        # agent, system prompt and four tools
├── agentcore/                      # AgentCore config and CDK project
├── iam/execution-role-policy.json
├── web/                            # Ask the Cloud page
└── docs/screenshots/
```

> ⚠️ Before you commit, search the repo for your **account ID**, the **passcode** and any access keys.

## Next steps

- Add a CloudWatch alarm on spend, so the agent is asked *before* Monday
- Add an email or Slack summary every Monday
- Keep a log of every Yes and who clicked it

---

## 🎓 About

Built as part of the **Cloudboosta Academy** AI on AWS course.

**Emmanuel Ekwonu**: Cloud / DevOps / SRE engineer.

`#LearningWithCloudboosta` `#AmazonBedrock` `#AgentCore` `#StrandsAgents` `#AWS`
