---
title: "DevConf 2026"
date: 2026-12-03
tags: ["conferences", "linux", "kubernetes", "redhat"]
hideAuthor: true
showToc: true
TocOpen: false
draft: false
summary: "Notes from DevConf 2026 on OpenClaw, llm-d, Kubernetes remediation, agent harnesses, and infrastructure SLOs for long-running training and batch workloads."
---

DevConf is a free, and Redhat sponsored tech conference, for community projects and professional contributors for free and open source technologies.

For the un-intiated redhat is the company behind RHEL(Red Hat enterprise linux). RHEL almost run 43% of enterprise linux servers, but that ain't the only way, we developers or end users get influenced by this company. They have a way wider impact through the involvement in various open source projects.

All RPM based Linux distributions have a direct impact on the decisions and development done by Redhat. Below is a picture of how this flows.

![Linux distribution contribution flow](/devconf-2026/linux-distribution-contribution-flow.png)


Linux distributions are not only the scope here, but they are also  maintainers of OpenClaw, contributors to Openshell(a execution sandbox for AI agents), `llm-d` and `vLLM`(the main inference routers, and engines that currently run GCP, and most inference platforms today), K8s and the space around distributed management with openshift. cloud-init and it's ecosystem, and many more. 

The main themes of the conference are the following
- Cloud, hybrid cloud and hyperscale infra
- AI and Data science
- Application and Services Development
- DevOps and Automation
- Security and Compliance
- Open Tracks

This report is free-form, capturing thoughts, and details and moments, and stream of consciousness of everything I listened, how it might help your team, or just in general some cool engineering and tech to learn about and may apply in the problems we solve in the coming years.

Recording and slides are yet to be uploaded and published I will link them when they do
- https://www.devconf.info/us/schedule/
- https://www.youtube.com/@DevConfs
## Talk 1:OpenClaw: From Homelab to Enterprise

IBM and Redhat have some in-resident openclaw maintainers, and consult enterprises trying to build worklows with openclaw. Similar to our KiroCrew that amazon sells it publicly.

OpenClaw as any agent harness is just harness, and can run wild without a guardrails. The talk touched upon the mechanisms for environments that require stronger isolation, safety and governance. They show cased OpenShell
- https://build.nvidia.com/openshell

This is agent sandoxing mechanism from nvidia but it also provides mechanisms to define security policies and access policies to systems in a open format, it's like containers with SELinux boundary around it, where you define the security spec and resource spec around it.

We had a discussion during lunch as how for large enterprises or just a generic user why OpenShell is still a very in-depth not so abstracted to work with, because to get the security, and the process isolation right you really need understand the internals and usage of your system, this entails you understand what is going on and can write the correct policy to secure it. 

This might not be best mechanism to isolate agents, and how microVMs provide a better default secure boundary, and what only has to be solved is context sharing. There are companies like [brig.sh](https://www.brig.sh/), [https://boat.dev/](https://boat.dev/) trying to solve this and provide a better packaged solution.

MicroVM, was actually really made mainstream by AWS Lambda through Firecracker, the underlying sandbox that executes a ultra-ligh weight sandbox. MicroVMs are Kernel Virtual Machines(KVMs) that strip away the PCI bus(Peripheral Component Interconnect), apart from networking. I.e no USB, or pcie, or any of the buses for external comms, apart from some networking.

Another topic was on shared context and maintaining a structured base on the context, building better knowledge graphs to source context quicker. This is actually a topic my team is diving into internally where we are working on structuring a knowledge graph of root causes and symptoms, with system interactions. 

These are some specs we can follow.
		- https://www.mindstudio.ai/blog/what-is-open-knowledge-format-okf-google-ai-knowledge-bases
		- https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing
		- https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md
		- These are just specs for organizing knowledge graphs.

The talk also touched upon the new developments and how we use Categorizing models or System 1 thinking models like Jev.

As life goes, getting the answer faster is everyone's goals. There's setups like OpenRouter, and other mechanism to navigate requests to targeted agents or systems to get a specific answer quicker. But then this flipped as single models began intelligent enough to handle multi-faceted work and actually the work became complex enough that splitting between two agents made the answer take longer or loose context. 

Models like jev work only on structured input, and also can't hallucinate they are quick categorization models. The have very fast response times, and they are not meant for chat bots. They are meant to categorize input context fast and provide response. This helps in routing a problem or breaking down problem or structure quicker and then send categorized input to a larger model. 

It helps in mean time to resolution as we have distilled inputs, with quicker routing. 

There is an Marc brooker blog post on this and building small decision model as well: https://brooker.co.za/blog/2026/09/28/engineering-system-one.html
## Talk 2 LLM-D inference architecture

This talk is semi workshop and intro to llm-d.

vLLM is famous and very widely used inference engine. 

I won't go deep into LLM inference and how it works. This is good article to understand the stages, of weights loading, prefill tokenize and decode and how the KV cache works. 
- https://internals-for-interns.com/posts/go-ai-inference-what-is-inference/


but vLLM is individual inference engine that operates on single node setups. Now system can system a single node setup, but now if we string together pods of vLLMs, there's issue in KV cache misses or under-utilizations. LLMs are stateless are by default and the iterate the whole context on each thought turn.

`llm-d` is K8s native distributed LLM inference engine where it can take single node setups into a multi-pod single node or and larger setups with intelligent prefix caching and other techniques like
- tensor parrallelism
- networking is the key bottlekneck in distributed spliting weights across multiple instances
	- nvlink and infiniband is what nvidia provides.
- Pipeline parrallelism where each sliver of request is in a instance of gpu.
	- this ain't good for chatbots
	- but good for batch processing.
- Dis-aggregated serving, llm-d works better on batch processing.
- vLLM
	- Tensor + Pipeline Parallelism -> llama 3 40
	- Data + Expert Parallelism -> Deepseek v3

llm-d essentially provides a better way to, and helps in meantime to first token metric, which is experienced as response latency for end application on helping with parrallelism and caching techniques

![LLM-d inference architecture diagram](/devconf-2026/llm-d-inference-architecture.png)


## Talk 3: When Your Kubernetes Cluster Fixes Itself at 3am — And You Can Prove It Did the Right Thing

This was a talk about 

https://github.com/jordigilh/kubernaut.

An AIOps platform that closes the loop from Kubernetes alert to automated remediation: An AI Agent investigates via MCP tools, selects a fix from a pre-seeded workflow catalog and delegates execution (K8s Job, Tekton, Ansible) — or escalates with a full RCA. Approval gates, OPA policies, and audit trails keep humans in control.


This a controlled and cataloged system that takes authorized and well patterned signals from the cluster, and analyzes them, and applies fixes or escalates on issues. 

It's a AI based self healing tool for K8s but with really focused and well troddened path of input signals and remmediations.

The ingestion engine, ingests signals from Prometheus, and K8 events, validates resource scope, then de-duplicates by fingerprints. 

The classiciations engine, normalizes, and classifies severity using OPA(OpenPolicyAgent) using it's Rego DSL. 

Then goes through a 3 phased AI analysis iteration for investigation as below in the picture.

Then runs through a approval and execution loop, the execution loop is well defined worklows not adhoc generated remediations, like if a DDB memory is staturated, we spin a replica not assign more memory to the same pod, definitions like that. 


![Kubernaut Remediation Pipeline](https://raw.githubusercontent.com/jordigilh/kubernaut-docs/main/docs/assets/images/pipeline-phases.svg)

This is a sort of mechanism we can build for Slurm or propose AWS PCS work with us and build it, and integrate with AWS PCS.

## Talk 4: The Model Is a Commodity. The Harness Is the Product

This was a talk on the engineering required to really engineer a good Agent or Harness, from Dating App comany Lettuce Social. 

From their work on agents and pure model evals they do.
- Model have seen to be almost failing 50% even on 4 generations of model improvements since 2024.
- In an overall agent structure 
	- The model is actually just one function call
- The harness is the software layer around it.
	- System Prompts
	- Tools
	- Loops - call a tool, read the result, and decide what to do next on result
	- Translation layer - the abstraction that let's you change providers.
In an agentic application the layers can be seen as the following
	- harness
	- inference
	- compute
While optimizations can be done in inference and compute, but if you use managed service a agent operation's on differentiating factor is the harness. 

What production harness has to do
	- Route
		- allowlist, validate and tier capability
	- Bound 
		- round time, token , and tool budget, plus cancellation
	- Remeber
		- compact without splitting a tool call from the it's reuslts, keep the the tasks state
	- Govern
		- deny ask  allow per tenant budget
	- Observe
		- one structured audit event per decisions
	- Contain
		- E2B modal
	- Verify
		- evals tests
	- Interop
		- mcp and clis

There is some deliberate decisions that has to be made in agentic service to be production ready, and by "correct".

There are tools like Langfuse for evals
- https://langfuse.com/
But overall turn based tracing with annotations and analysis of these traces of each agent decision and adding that back into the Eval loop and development is paramount to steer towards a "correct" output.

This mostly surface that one decides to use an Agent SDK and build a agent from scratch, there's a lot more engineering that has to be be done, and it might be wise based on investments and unique ability to just used a manged agent runtime like codex managed runtime or the new strands agent runtime, and use the affordances of changing system prompt, and changing tools allowlist and context, and more config changes, develop plugins, than working on the actually development of the core harness itself.

## Talk 5: Your Outdated Docs are Costly: Why You should be writing tests for your docs

The talks is about how our docs are costly.

We should be writing tests for docs, in the form of evals or integration tests of execution.

Trust nothing Verify everything.
What is hullucination?
	- What does it mean in the engineering parlance
		- A plausible but false or misleading response generate by artifical intelligence algo. 
	- It looks like it makes the most sense
	- This has been actual problem in triaging issues when the problem is complex enough.
- What is the actual truth?
- Two sides one unresolved trust problem.
	- Compression
		- Reduce overal volume
		- Remove unnecessary volume
		- Generalization what happended
		- Retrieval only what is necessary to get straight to the truth.
	- Or do the following multiple sources
		- Consumes as much data as possible
		- Potentially filter with agents

Neither side proves the memory is correct.

Agents are only as good as the context they have.

How often do we keep our internal information correct?
There is no error for hullicinations, and evals on correctness is subjective as the hullcination is plausible but plausible on pre-reqs that actually don't exists.
- what context is stale? 
	- build and iterate
	- discover and match
	- repair the work
	- pay the learning gap
- Benefits 
	-  shift left vs shift right
Context validation
- Trust nothing
	- verify everything
- Reduce MTTR for critical issues

In short as first iteration use the context files and remediation loops in the CI environment and validate on ephemeral enviroments, so we can check validity and staleness.

There's another thread on Formal verifications and how we can ensure correctness through math proofs, this a thread that is growing, but the barrier to entry now is steep. But this a section not only chip designers must invest in but, now us systems builders. Dogwood, TLA+ and Lean are some tools to write these proofs of intended correctness.

## Talk 6: Demystifying Quantization

This is short talk on the details of quantizations and tools to quantize models for performance and size

- [llm-compressor](https://github.com/vllm-project/llm-compressor) this is under the vLLM project 

- Models now are 3 triliion parameter , while the biggest off  the shelf GPU is 300 GB memory for gpus, so model size is way bigger than single GPUs can fit
- There's also a cost and risk of larger models
- Gpu and infrastructure as to be used efficiently
- Tradeoffs in user experience

Model compression allows for
- Precisions, sparsity and adaptation

Quantization
- Taking the data i.e the weights and representing them in smaller bit representation
There are other two techniques
- Sparsity
- Rank adaptation

Why optimize LLMs?
bfloat16 is usual the representation with ch 109B X 2bytes= 202 GB = 3x 80gb gpus
Other reasons to 
- performance
	- data movements
		- l1 cache l2 cache like in cpus, there's the same in gpu, so compression is just moving lesser data through caches in hardware
- impact on model accuracy
	- minimal impact on behavior
	- there's almost 99% recovery of capability

LLM Compressor is  an open source framework. for applying SOTA research algo.

LLM compressor 
- gpu distributed computing
- flexible quantization config
- sequential onloading
- MoE analysis and pruning

## Talk 7: # A Hybrid LLM and Rule-Based Risk Assessment Framework for Enterprise Software Change Management

This is talk from the intuit folks on the Risk Assessment Framework for software delivery and deployments, as they truly have mission critical financial products.

Prior was assessment manual
- With inconsistent judgement
- There was high volume and this was a bottleneck
- No service context and with hidden inter-dependencies with a if you know you know context.

There's usually a CAB Process( Change Board Advisory process, similar to Amazon MCMs but more strict.)

Intuit built a Event driven system
- An api layer that takes change request, with LLM backing
	- Risk assignment on the system it affects
	- The change risk of the sub system it affects
	- Risk of the proposed plan/design itself.
	- Plan quality and blast radius
	- The timing of the and the environment or peak multiplier of the change, for example a change on April tax day etc.
- Categories of the service risk
	- Operational readiness
	- Code coverage
	- Incident history - does the team in the Org have a track record of good or bad operations
	- Availability burn rate of the service.
	- Pre-existing open defects - outstanding problems in the system
	- Tier of the system and criticality - business impact

There system contains only 3 short prompts and small context window, as the gathering of source information is very controlled and focused. They do not use any fine tuned models or have needed and reasoning tiered models. 
## Talk 8: Project Lightwell

This is a keynote talk on security ecosystem, Project lightwell is 5 billion dollar initiative by IBM and Redhat in securing the open source software supply chain, combining their work in the workforce of mainainers and the frontier labs and models to ensure we have secure software development and delivary to systems.

Infra security can be better that what it is. Lorrie Voss, npm founders, stated nobody pays for open source but we can make them. 60% of open source maintainer remain unpaid. Top 80 packages in world is only maintained by 130 people in npm.

- https://www.redhat.com/en/lightwell
	- You want the latest and greatest
		- but not at the cost of security and also breaking the existing systems.
		- dependency remediatation deadlock, i.e when you have vuln in a dependency.
			- there are three options today to fix them
				- disruptive upgrade
					- to be secure we have to pull up latest version, and distruptively update systems at the cost of feature or availability breakage
				- private patching
					- forking and patching because we found it and we cannot upstream it fast enough.
				- default, delay making the fix, this what enterprises do most of the time.
					- just delay assuming no-one is going to attacke
						- this is untenable because tedious attacks can be done in minutes now with AI
Project Lightwell 
- upstream always wins
- Build a a clearing house for upstream
- Akrites project founded by Linux foundation heping with this.
	- https://www.linuxfoundation.org/press/linux-foundation-and-industry-leaders-launch-akrites-to-defend-critical-open-source-software-against-ai-enabled-cyber-threats
- The project will have human reviewers but, Why do they have human review?
	- The blame isn't that the agents in-coordinate and attacked
	-  the blame lies with the humans doing the test conditions that missed a vulnerability.
	-  the blame lies with the humans not following best practices
-  Collaborative shared and open coordination are required to successful ecosystem
- There are parallel to the Post nuclear era
	-  one step at a time, every day day do something to make it better

## Talk 9: The Hardware Hunger Games: Why Your AI Training Depends on Infrastructure SLOs

This is probably the most relevant talk to what I have been doing for the past year building and running batch compute systems.

I have been working in the Electronic Design Automation(EDA) Infrastructure space for about a year now. EDA to design chips require time bound, resource constraint, and scheduled execution of a workload, very similar to MLA training jobs. Designing, and running both these systems have the same challenges.

This is good article on the same topic and covers most of what the talk does.
- https://cloud.google.com/blog/products/ai-machine-learning/goodput-metric-as-measure-of-ml-productivity

As we know google for the training workflows use a combination of TPUs and the nvidia blackwell systems. With optical switching between the clusters, and a MCI(Mutli-Chip Interconnects) mesh. They also have infiniband. Each rack as 4 TPUs, and ICI links between them.

Running this cluster and system in productive manner while managing hardware and other failures require holistic SLOs.

Most of what we know from Web services and systems are like Sprints.

ML training parallels to EDA simulations are like Marathons.

There is considerations required into hardware pool availability, network fabric integrity, etc.

![Hardware and infrastructure SLO diagram](/devconf-2026/hardware-infrastructure-slo.png)


There are SLOs we can consider in Scheduling
- Gang scheduling latency - it's scheduling algo that is all or nothing from requested resources. This is like our resource request and compute availability in the cluster in slurm
- Bin packing Efficiency this is the backfill scheduler efficiency in slurm parlance
- Queue Fairness and Priority - Similar to fairshare, about the same.

Capacity Management at scale
- Hardware failure is a reality not a probability at scale.
- It's inevitable
	- But we desire seamless failover
- Software maintainence and patches are also requried operations and disruptions
- This is the challenge for ML workload sensitivity.
	- The solutions are deferrable disruptions with checkpoint syncing.

The batch and gang scheduling semantics makes this a challenge.
When you schedule a job that requires 32 jobs but there's only 31 nodes, how much has the job progressed?
The answer is zero.

Workload categorization is important and the slo's agaisnt it
- TTS slo on latency of admission to execution
- Training workloads
	- Must have a Goodput SLO: % of productive compute time over window of evaluation
	- It shifts the metric from an theoritical hey nodes are available to goodput, the fraction of time the ML workload is actively advancing training than initializing or work tearing down
- Preemption strategy, it's the process of forcibly stopping a task/workload to move it to another task or another node for reasons of failures or other priority.
	- It is based on priority and budget.
	- The cluster degramentation
		- **What it is:** Reorganizing running tasks, pods, or jobs across nodes to eliminate odd scheduling gaps and free up contiguous blocks of hardware resources (CPUs, RAM, or GPUs). [[1](https://www.computer.org/csdl/journal/nw/5555/01/11541242/2gY3EErNVmw), [2](https://www.rc.fas.harvard.edu/blog/cluster-fragmentation/)]
	- Google has a defrag engine
		- The performs dynamic re-balancing
			- With async checkpointing
	- **Preemption(requeue in our parlance) without notice is a crash**
	- **Preemption with notice is a coffee break**

There's topics on Quota mgmt as well.

- Hierarchical Sharing 
	- Oppurtunistics scheduling
	- Preemption and checkpoints
- Static quota pitfalls
	- stranded capacity
	- bounded admissions
	- Fragmentation
- Dynamic Bin packing i.e backfill in our parlance
	- Elastic capacities
	- Active overcommit

We have to schedule for reality not for fear. 

Now we care on Golden Signals
- We look for SLO protections i.e are burning through our error rate too much.
- The goal is SLO is not compromised on high demand
- Saturation Controls
	- Having predictive headroom

Mastering chaos: incident mgmt at google, and at Amazon we also do the same in other parts of the company.
Firefighters have solved this way before us.
1. The protocol
	1. Clear separation of duty
		1. IC incident commander
		2. investigator and technical experts
		3. Communicators: people who handle stakeholder updates
2. Response lifecycle
	1. triage
	2. mitigate first
	3. resolve and learn
	4. blameless postmortem, or COEs
3. Centralized management 
	1. improved visibility
	2. coordination and collaboration
	3. accountability and ownership

Goodput tells us when we are winning.
## Talk 10: Future of image based fedora

For the un-initiated

> Image-based Linux is ==an operating system deployment and update model where the entire system—including the kernel, core libraries, and binaries—is built, shipped, and updated as a single atomic unit rather than as individual packages==. [[1](https://supakeen.com/weblog/image-based-linux/), [2](https://www.redhat.com/en/blog/introducing-image-mode-red-hat-enterprise-linux), [3](https://jnsgr.uk/2025/09/immutable-linux-paradox/)]

This is the future of OS updates, and if we want reproducible, auditable and fault tolerant OS updates. The age of `yum update`, and any incremental update mechanism has shown it's age and issues, with lack of determinstic rollbacks, and dependency breakages, and no easy mechanism to remote compose and validate.

Fedora as provided atomic updates since 2014, through rpm-ostree.
- https://coreos.github.io/rpm-ostree/

CoreOS was the original image based imutable distribution, made famous with K8 and Mesos back in the day, that was acquired by redhat.


The Atomic Fedora distros with rpm-ostree/bootc(https://bootc.dev/bootc/) grew out organically and did not converge with CoreOS

Fedora CoreOS, works with a update graph of 
- Ignition for first provisioning https://github.com/coreos/ignition
- Zincati for auto upates : https://github.com/coreos/zincati
- Stream based releases, i.e continual releases

Fedora coreos is direct consume model
- CoreOS model 
	- Turnkey deployment: Fetch AMI/ISO, pass ignition config
	- Low maint: Zincati coordinated updates, and reliable rollback
		- Minimal consumption
	- CoreOS for AWS

But CoreOS was not great at the build your own model.

This is where CoreOS wants to merge with the Atomic Fedora Comunnity

This means Community alignment
	- Shared pipeline
	- shared issue tracker
	- shared milestone
	- shared owner ship
Unified outputs
- Official base images
- Ready to deploy host artifacts in cloud images
- First boot provisioning
	- ignistion cloud-init anaconda
	- coreos - installers
- Update streams
- Release engineering and infra

This enables users to run the usual Container vulnerability scanning tools.

The standard OCI tools are the following
- https://clairproject.org/
- https://trivy.dev/
## Talk 11:From Source to Production: Securing Python AI Stacks Against Supply Chain Attacks 

This is talk on the Software supply chain and python tools 

Events like below, and many more shares the importance of hermetic builds
- Events
	- Ultralytics
	- Deepseek Failures
	- LiteLLM
	- Mini Shai-hulud
	- Standard python tooling resolves and builds packages individually with no unified dep and tree view

- Challenges in Python
	- Dynamic Dependencies
	- pip/uv prefer pre-build binary wheels by default, bypassing sourcing audot `--no-binary` lacks infra at scale, so prexisting tool failings. 

- Formager is tool that provides use to do re-producible, hermetic and isolated builds: https://developers.redhat.com/articles/2026/06/25/build-your-python-dependency-trees-source-with-fromager
	- Source first rebuilds
	- two stage
		- bootstrap
		- build
- Supply chain security by design
	- Network isolation
		- ROCm pytorch was downaloding code secretly
	- Release cooldown
		- Configurable filter rejecting ultra fresh releases. A 48 hour cooldown ensures compromised package versions

## Talk 12: From Traces to Fixes: Building Resilient AgentOps with Failure Mode Analysis

This is talk about running and improving Agent Operations with Failure analysis and traces
- https://www.langchain.com/blog/traces-start-agent-improvement-loop
	- Is a good primer

When your AI agents are in production, how will you resolve this issue of inaccuracy or improve the percentage of accuracy, when the agent's solving metrics ain't being good enough.

AI agents systems and it's challenges
User input 
		|-> LLM -> tools -> HITL -> web explorer -> APIs -> Search API -> Math library -> RAG 
		-> Context -> 
				|-> Observations - Ai agent output

Post production Challenges
1. User feedback
	1. reports of outdate and inaccurate or incomplete response
2. Behavioral  Discrepancy
	1. AI systems (LLM/Agents) behave fundamentally diff in production in offline tests

Symptons to failure modes
- System trace: Capture full multi-turn & tools

What are the possible failure surfaces
- Retrieval system 
	- failing in finding
		- rag context window
- system logic
	- failure in system decision making routing or tool usage
- content quality
	- failure due to mssing, outdate or stale knowledge resources
- Generation Quality
	- Issues with reasoning, response accuracy, and context synth\

Failure Example
- Missing Tool Call - launch Failure
- Can standard metrics catch this?
	- Scenario: Tool-use failure
	- A output based Accuracy/Pass fail does not capture that the tool was not invoked at all
	- F1 score - F1 Score is a performance metric used in machine learning and statistics to evaluate classification models by combining precision and recall into a single value.
		- https://www.geeksforgeeks.org/machine-learning/f1-score-in-machine-learning/
		- This is still low still depicts the output just failed or wasn't right
	- BLEU and ROUGE are standard automated metrics used in natural language processing to evaluate machine-generated text against human-written reference text.
		- https://www.geeksforgeeks.org/nlp/understanding-bleu-and-rouge-score-for-nlp-evaluation/
		- This still is not accureate to depict mechanics failing

Agent Traces provides a mechanism to capture this. It takes the trace of 

- Mutli-turn conversation history
	- User attribution
	- Metadata
	- Agent span
	- retrieval span 
	- embedding span
	- llm span
	- looping back agent span 
	- llm span
	- tool call span etc

How to collect these traces.
There are tools like
- MLFlow: https://mlflow.org/
- LangFuse: https://mlflow.org/
- and now from AWS cloudwatch omni
	- https://aws.amazon.com/cloudwatch/omni/
Failure mode analysis workflow
- Annotate failures
	- open coding: https://delvetool.com/blog/openaxialselective
		- trace notes
- Categorize  failure modes
	- axial coding: https://delvetool.com/blog/openaxialselective
		- group annotations into a named taxonomy
- Quantify and validate
	- Selective coding
		- Count failure mode determine prevalence and impact
- Priortize and Fix
	- Create specific experiments for top failures.
		- Action plan items

What are the benefits of analyzing failure modes?
- Data driven priortizations
	- Taxanomy + quanitification = Clear priorties
- Targeted Fixes
	- Move from general improvements to create attribution
IBM clear eval framework.
 - Using LLM as a judge.
 - IBM clear on eval hub on redhat openshift.


## Talk 12: Transactional Systems, in the Fedora Ecosystem  

As we saw in Image based fedora. Atomic updates, and doing image based updates that is determinstic is what provide really clear guarantees on update determinisim and rollback determinism.

Most of the tools of these transactional updates are intended for Remote Compose, remote compose is the process of building the image offline or remotely as the full update blob and then sending that over to the machine and making the flip to update.

Folks in fedora are working on newer model a bridge between the old incremental updates, the determinism of full transactional all or nothing still update with rollbacks.


In this system of local transactional updates, the OS operates as the following

Read only root, changed only through snapshots.
- snapshot current root
	- new Read-Write btrfs(https://btrfs.readthedocs.io/en/latest/) snapshot of running root
- apply change inside that snapshot
	- chroot(https://wiki.archlinux.org/title/Chroot) in; run the update
- Reseal it read only
	- unmount, then flip the snapshot bakck to read only
- Point the bootloader at the new snapshot
	- the running system stays untouched until reboot
- Reboot to switch over
	- the new snapshot only becomes root on next boot
- Old snapshots stay bootable
	- select in grub this is what backs rollback

Now with modern DNF5 that is going to be used in the default new RPM distributions like amazon linux 2027

This process does not remove the Remote Compose and then send updates process but it allows for a local transaction, this is incremental snapshot of dnf transaction and then pure update is a single transaction. This is local increment but leverages btrfs snapshots to create transactional change to perform the update or rollback on next boot.

https://github.com/openSUSE/transactional-update

This in theory can work with all this.
- openzfs
- btrfs
- bcachefs
All you need is CoW filesystems

What is to come
```bash
dnf dsync
dnf in $foo
dnf -refresh mc
dnf txnupd rollback
dnf txnupd apply-live
txnupd-main run 
txnupd-maint shell
txnupd-maint update-grub
```



## Talk 12: Go Performance Optimization: A Practical Guide to Profiling 

We'll be writing a ton of GO, our custom exporter is already a lot about 3k+ lines of GO, and our api and concurrency and performance we want to provide and the integrations with the cloud ecosystem, and existing ecosystem go provides a base that is just easy to reason about if we ever have to use the escape hatch of going behind the agent looking at the code(which might never happen).


The premise: https://github.com/openSUSE/transactional-update

- why is this slow?
	- cpu profile
		- find the function and the line and burning cucles
	- Wht is the memory high?
		- heap/allocs profile
			- see what allocates 
				- how much and how oftern
	- Are goroutines leaking - go rountines are an abstraction on linux threadsj
		- goroutine profile 
			- spot the goroutine and profile

Benchmakring and pprof 

Core metrics
- ns/op - speed nanosecond per operation
- B/op - bytes allocated per operation
- alloc/op - heap memory allocations per single operations

Benchmarking 
Benchmarking tells you how fast an operation runs and how much memory it uses.

Profiling
Profiling tells you why code is slow by showing which functions consume CPU time or memory.


Goroutine leaks are like the following
A gorountine that starts but never finishes
- Sending a channel nobody reads
- waiting on a channel that never closes
- missing context cancellation

Cheat sheet
```go
# === RUNNING BENCHMARKS ===

# Run all benchmarks in the current directory
go test -bench=.

# Run a specific benchmark function by name
go test -bench=BenchmarkMyFunction

# Skip standard unit tests and ONLY run benchmarks (using a regex that matches nothing)
go test -bench=. -run=^$

# Run benchmarks 5 times to gather statistically stable data
go test -bench=. -count=5

# Include memory allocation statistics (bytes/op and allocs/op) in the output
go test -bench=. -benchmem


# === GENERATING PROFILE FILES ===

# Run benchmarks and output a CPU profile file
go test -bench=. -cpuprofile=cpu.prof

# Run benchmarks and output a memory allocation profile file
go test -bench=. -memprofile=mem.prof

# Run benchmarks and output a profile on goroutine blocking (e.g., channel/syscall delays)
go test -bench=. -blockprofile=block.prof

# Run benchmarks and output a profile on mutex lock contention
go test -bench=. -mutexprofile=mutex.prof


# === ANALYZING DATA WITH PPROF ===

# Open the CPU profile in an interactive terminal-based CLI
go tool pprof cpu.prof

# Open the CPU profile in a visual web browser interface (highly recommended)
go tool pprof -http=:8080 cpu.prof

# Compare two memory profiles to see what changed (differential profiling)
go tool pprof -base mem_base.prof mem_current.prof


# === PROFILING LIVE ENDPOINTS (Requires net/http/pprof) ===

# Collect and analyze a 30-second live CPU profile from a running application
go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30

# Collect and analyze a live memory heap profile
go tool pprof http://localhost:6060/debug/pprof/heap

# Collect and analyze a live breakdown of all active goroutines
go tool pprof http://localhost:6060/debug/pprof/goroutine

```


## Talk 13: Consensus 101

We work with distributed systems and this is talk on what the problem of consensus is and why it is hard to solve. 

I will defer to longer and better blog post like this one, to explain and set the stage
- https://mrinalxdev.github.io/mrinalxblogs/blogs/distributed-systems.html

This was refresher on this famous problem

# Conclusion

We are in a inflection point in industry that the dust of the first AI wave has settled, people now need to provide actually working solutions. While in the media there is hype and noise, and some moonshot promises, there are some folks that actually have to run and improve mission critical systems. 

I would call them the "adults" in the room in the current landscape, they might not be famous or loud, but they are intentional and meticulous, and this conference showed how these people are planning to keep the software and systems ecosystems healthy with the AI wave of security and social problems we have. These are not AI skeptics or deniers, they are pragmatists leveraging AI in a more systematic and deliberate manner, to improve the [engineering rigor](https://www.google.com/goto?url=CAESjAEB6zswFcZ_8nXMzyat0fpvUqM3PYBjHLTY-NOGI6Urkym4eBmtTwN7IK84YegCvrsLb1MTLdnSn5aADQJerbcJFIrgeLRgzUF1uKBu-HNNeA3v2qiLPSJk-q3NBHR6jPuc3S_iHggyj0rIMGHo9ndANK3MNrQFswU3ey_XKSLP1IOl5beLLh_EuvnRQg).

Some really relevant talks and concepts that I have been working, that was also covered were the following.
- Open knowledge formats and how we build knowledge graphs for build to solve loop
- Jev and categorization models are going to change how we improve MTTR.
- Agent Ops really required a good tracing and annotation mechanism for iterative improvement than hand testing or even programmatic integration testing
- Our EDA workloads and cluster is exact parallels to the ML training workflows we can learn a lot and we already have to as we build and mature our cluster developments.

<<<<<<< HEAD
Onwards and upwards.
=======
Onward and upwards.
>>>>>>> 2a649a8 (dev sync)
