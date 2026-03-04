Please visit the [group page](https://group-themmes.github.io/)!

## 0. Group calendar
Every schedule is shared at the [group calendar](https://calendar.google.com/calendar/embed?src=prof.seungjae%40gmail.com&ctz=Asia%2FSeoul).

## 1. THEMMES time schedule
| Date | Name |
| :--- | :--- |
| 5/1/26 | Jay |
| 12/1/26 | DongYoung |
| 19/1/26 | Xia |
| 26/1/26 | Seyeong |
| 9/2/26 | GiBeom |
| 25/2/26 | HwaRang |
| 6/3/26 | Ekaterina |
| 13/3/26 | HwaYeon |
| 20/3/26 | WonIk |
| 27/3/26 | SeonYeong |

## 2. Local Computer
(Detail usage is at Slack Computer channel for the security.)
- THEMMES Local machine
> Cluster 1: CPU - 6 nodes (64 cores each)

> Cluster 2: GPU - 2 nodes (1xA100, 2XH200)

> The IP and port number is pinned at the y-computer channel in SLACK.

- Please refer to this prompt command to find the slurm policy.
> `sacctmgr show qos` => This will show the slurm policy. We have two groups: hpc_user & hpc_intern. 

> `sacctmgr show user $USER` => This will show which group you are in.

> `sinfo` => This will show the partition of the slurm system. Currently, we have 'long' and 'gpucpu' partition.

> `scontrol show partition long_or_gpucpu` => This will show you the details of each partition.

- To connect the THEMMES server outside the campus, you have to turn on the UNIST VPN.
> Pleae visit `vpn.unist.ac.kr`
> Please refer to the VPN guide and fill the form. (They are pinned at the computer channel at SLACK)

- Please use Slurm to submit your job. This is the example.
> #!/bin/bash

> #SBATCH -J test             # Job name

> #SBATCH -N 1                # Num of total nodes (multinode jobs are forbidden. You may specify the node like node7 or node8)

> #SBATCH -n 24               # Num of total processes (Please check number of cpu cores at each node)

> #SBATCH -p gpucpu           # Partition name (long: cpu, gpucpu: gpu)

> #SBATCH -o %x.o.%j          # %x : Job name, %j : JobId

> #SBATCH -e %x.e.%j

> #SBATCH --time 24:00:00     # Max time for running (up to 24x5 hours) 

> #SBATCH --gres=gpu:1        # number of gpus

- You can also connect to the computation node by entering this command line.
> ssh node1, ..., ssh node8

## 3. Super Computer
- Nurion
> Korea natial supercom (CPU) 
> After proposal is accepted. 
> Please make your account at `https://www.ksc.re.kr/` and ask Jay to approve the usage. 
> You can also track the total usage of the account at the same website.
> Plese refer to this guide `https://docs-ksc.gitbook.io/nurion-user-guide-eng/`

- Neuron
> Korea natial supercom (GPU)
> After proposal is accepted. 
> Please make your account at `https://www.ksc.re.kr/` and ask Jay to approve the usage. 
> You can also track the total usage of the account at the same website.
> Plese refer to this guide `https://docs-ksc.gitbook.io/neuron-user-guide-eng/`

- UNIST HPC
> Dumbo (CPU+GPU(v100))
> Pay&Usage. 
> Please refer to the slack channel `1stround_internship` for details (account, usage...) 

> Hawk (GPU (A100))
> Pay&Usage.
> We have no account for this for a moment.