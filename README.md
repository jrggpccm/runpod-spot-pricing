# RunPod Spot Pricing: Does RunPod Have Spot Instances? Why Comparison Sites Still List Spot Rates, and What Cheap GPU Time Actually Costs (Full Price Tables Inside)

If you searched for runpod spot pricing, the short answer is that RunPod no longer sells spot or preemptible instances. Its pricing FAQ states "Runpod sells on-demand pods, billed per second," and the pricing page carried that position through early December 2026. The "spot" columns you still see on comparison sites mostly reflect Community Cloud, RunPod's cheaper on-demand tier on third-party hosts, which starts at $0.16/hr for an RTX A5000 and $0.34/hr for an RTX 4090. Those rates are genuinely low, and they come without the interruption risk the word "spot" implies.

RunPod is a GPU cloud that rents NVIDIA cards by the second with no commitment, across Pods (dedicated instances), Serverless (autoscaling inference workers) and Clusters (multi-GPU jobs), with thousands of GPUs across 30+ regions.

> **Quick take:** If you came here for cheap, interruptible-style rates, Community Cloud is the closest thing RunPod has today. It's on-demand, not spot, so nothing gets displaced mid-run: an RTX 4090 at **$0.34/hr**, an H100 SXM at **$2.69/hr**, both billed per second. Secure Cloud stays the pick for anything that must not share hardware. 👉 [See the current Community and Secure rates on RunPod's pricing page](https://runpod.io/pricing?ref=9vs4cwnv)

## The full RunPod price list: Pods, Serverless, Clusters and storage

| Plan | What you get | Price (December 2026) | Billing | Where to buy |
| --- | --- | --- | --- | --- |
| Secure Cloud Pods | Dedicated on-demand GPU in vetted datacenters, 99.99% uptime SLA, SOC 2 Type II | $0.27/hr (RTX A5000) up to $9.29/hr (B300) | Per second, no minimum | [View Secure Cloud Pod rates](https://runpod.io/pricing?ref=9vs4cwnv) |
| Community Cloud Pods | Same GPUs on third-party hosts, lower rates, shared inventory | $0.16/hr (A5000) up to $2.69/hr (H100 SXM) | Per second, no minimum | [Check Community Cloud rates](https://runpod.io/pricing?ref=9vs4cwnv) |
| Serverless | Autoscaling inference workers that scale to zero | $0.58/hr (16 GB class) up to $13.99/hr (B300) per worker | Per worker-second, billed through cold start and idle timeout | [See Serverless rates](https://runpod.io/pricing?ref=9vs4cwnv) |
| Clusters | Multi-GPU on-demand jobs | $2.15/hr (A100 SXM) up to $10.79/hr (B300) per GPU | Per GPU-second | [Compare Cluster rates](https://runpod.io/pricing?ref=9vs4cwnv) |
| Reserved Clusters | 1, 3, 6, 12+ month terms | Contact sales, no public rates | Contract | [Open RunPod's account page](https://runpod.io?ref=9vs4cwnv) |
| Storage | Container, volume and network disks | $0.05–$0.20 per GB per month | Monthly, keeps billing when a Pod is stopped | [See storage rates alongside GPU prices](https://runpod.io/pricing?ref=9vs4cwnv) |

Prices move, so confirm them on the official page before you deploy. The next sections break each line down with the numbers that matter for a spot-style budget.

## Where the "spot" columns actually come from

RunPod's current position is unambiguous. Reads of the official pricing page in early December 2026 (the page itself was stamped "Updated December 3, 2026") list spot and preemptible instances as not offered, with the explanation that on-demand resources stay dedicated to your Pod and cannot be displaced mid-run. There is no bid mechanism.

The spot mechanism you'll find described elsewhere is a leftover. RunPod's own documentation still carries the old definition: spot pods ran on spare capacity, you bid for them, and if another user bid higher or started an on-demand pod, yours was stopped with 5 seconds of SIGTERM before SIGKILL. The legacy REST API had Create Spot Pod and Start Spot Pod endpoints built on those bids. That REST v1 interface was retired on November 15, 2026, and the current Terraform v2 provider accepts only two cloud values, SECURE and COMMUNITY. Third-party reviews from December 2026 describe the spot pods as retired. The docs FAQ describing them appears to simply not have been updated.

That explains the confusing search results. Tracker sites still publish spot columns at roughly half of on-demand rates, but their numbers mix the two official views: an H100 SXM listed at $2.69 is actually the Community Cloud on-demand price, and some spot entries don't match either official view. Treat those tables as stale and check the source.

One more practical consequence: the 5-second SIGTERM warning belongs to the old spot product, not to anything you can launch today. Community Cloud pods are on-demand too, so a running pod keeps its GPU. That makes Community Cloud a different deal from real spot capacity elsewhere: you get a low published rate with no displacement risk, but also no extra discount for tolerating interruptions.

## What RunPod charges per hour

Secure Cloud rates were read from the official pricing page in December 2026; seven of them are confirmed in RunPod's own FAQ, including the H100 SXM at $4.39/hr "billed per second with no commitment." Community Cloud rates come from reviews of the platform's lower tier.

| GPU | VRAM | Secure Cloud $/hr | Community Cloud $/hr |
| --- | --- | --- | --- |
| B300 | 288 GB | $9.29 | — |
| B200 | 180 GB | $8.99 | — |
| H200 | 141 GB | $5.29 | — |
| H100 SXM | 80 GB | $4.39 | $2.69 |
| H100 NVL | 94 GB | $3.19 | — |
| H100 PCIe | 80 GB | $2.89 | $1.99 |
| RTX Pro 6000 | 96 GB | $2.69 | $1.69 |
| A100 SXM | 80 GB | $2.19 | $1.39 |
| A100 PCIe | 80 GB | $2.09 | — |
| RTX 5090 | 32 GB | $1.39 | $0.69 |
| L40S | 48 GB | $1.09 | $0.79 |
| RTX 6000 Ada | 48 GB | $1.09 | — |
| RTX 4090 | 24 GB | $0.89 | $0.34 |
| RTX A6000 | 24 GB | $0.69 | $0.33 |
| L4 / MIG 24GB | 24 GB | $0.69 | — |
| A40 | 48 GB | $0.59 | — |
| RTX 3090 | 24 GB | $0.50 | — |
| RTX A5000 | 24 GB | $0.27 | $0.16 |

The Community discount runs from about 28% (L40S) to 62% (RTX 4090), and unlike a spot auction, the number is fixed and the machine doesn't get taken away. The trade-off is availability: Community inventory is shared across third-party hosts, and reviews note that stock for a specific GPU can be hard to find at a given moment. Check before you commit a pipeline to it.

Billing is per second on both tiers with no monthly minimum, so a 37-minute job costs 37 minutes. Every Pod price excludes storage, which has its own traps covered below.

## The bill after the GPU: storage fees that keep running

Storage is the main extra cost, and it doesn't stop when your Pod does:

- Container disk: $0.10/GB/mo (wiped when the Pod stops)
- Volume disk: $0.10/GB/mo while the Pod runs, **$0.20/GB/mo while idle**
- Network storage, standard: $0.07/GB/mo under 1 TB, $0.05/GB/mo over 1 TB
- Network storage, high-performance: $0.14/GB/mo
- No egress fees

The idle rate is where people get caught. A 100 GB idle volume costs $20 a month, which is more than 4 hours of H100 SXM time you could have bought instead. Leave 500 GB on the volume disk of a stopped Pod and that's $100 a month. A 200 GB model on standard network storage is a reasonable $14 a month, but only if you actually use it. Delete or move volumes on stopped Pods before you close the tab.

## Pod or Serverless: the 75% rule

For an 80 GB H100, a Secure Cloud Pod costs $4.39/hr whether busy or idle, and a Serverless H100 worker costs $5.89/hr but only while it runs. Serverless works out cheaper whenever the worker runs less than about 75% of the hours the Pod would be on (4.39 divided by 5.89). A customer-facing API that answers in bursts clears that bar easily; a batch job that keeps a GPU busy around the clock does not, and at 24/7 the H100 Pod runs to roughly $3,160 a month.

Two Serverless details worth knowing before you commit: cold start is billed, including the time your handler spends loading a model into GPU memory, and idle time is billed too, because a worker waits up to the idle timeout (5 seconds by default) before scaling down. Flex workers scale to zero and stop charging; always-on Active workers are priced through sales.

## If you actually need bid-based interruptible GPUs

RunPod doesn't sell that product anymore, so the honest answer is to look at a marketplace. Vast.ai lets individual hosts set prices, with a bid-based interruptible tier that is often 50%+ cheaper than its on-demand rates; a December 2026 snapshot showed H100 SXM offers from $1.73 with a $2.94 median. One comparison put a 96 GPU-hour H100 training run at about $141 on Vast.ai's interruptible tier versus about $258 on RunPod's cheapest H100 rate. That trade only makes sense if your job checkpoints well and can survive a pause, because outbidding kills the running process. If your run must not be interrupted, RunPod's Community Cloud H100 at $2.69 sits below Vast.ai's median while staying on-demand.

## Which option fits your workload

- **Fault-tolerant batch, fine-tuning, experiments on a budget:** Community Cloud on-demand. RTX 4090 at $0.34/hr, H100 SXM at $2.69/hr, fixed rates, no displacement.
- **Compliance, data that can't share hardware, uninterruptible runs:** Secure Cloud, starting at $0.27/hr for an A5000.
- **Spiky inference API:** Serverless Flex, from $0.58/hr, scaling to zero between requests.
- **A GPU busy around the clock:** a Pod, or reserved Clusters through sales for long terms.
- **A real spot auction with interruption discounts:** Vast.ai's marketplace, not RunPod.

Three things to check before you launch: confirm the Community/Secure toggle on the card you're pricing, because the default view isn't always labeled; check that the GPU you priced is actually in stock in your region; and delete volumes you're not using. Also note the account model: you load prepaid credits (as little as $10 to start), there are no refunds or trial credits, and Pods stop automatically if your credits run out.

👉 [Open RunPod's pricing page, flip between Community and Secure, and pick your GPU](https://runpod.io/pricing?ref=9vs4cwnv)
