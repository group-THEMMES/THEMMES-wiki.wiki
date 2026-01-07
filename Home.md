# 📘 THEMMES wiki
[Group page](https://group-themmes.github.io/)

## 1. THEMMES time schedule
| Date | Name |
| :--- | :--- |
| 5/1/26 | Jay |
| 12/1/26 | DongYoung |
| 19/1/26 | SeYoung |
| 26/1/26 | Xia |
| 2/2/26 | Ekaterina |
| 9/2/26 | GiBeom |
| 23/2/26 | HwaRang |
| 9/3/26 | HwaYeon |
| 16/3/26 | WonIk |
| 23/3/26 | SeonYoung |

## 2. Computer
(Detail usage is at Slack Computer channel for the security.)
- THEMMES Local machine
> Cluster 1: CPU - 6 nodes (64 cores each)

> Cluster 2: GPU - 2 nodes (1xA100, 2XH200)

> Please refer to this prompt command to find the slurm policy.
> `sacctmgr show qos` => This will show the slurm policy. We have two groups: hpc_user & hpc_intern. 
> This is the summary 
      `Name   Priority  GraceTime    Preempt   PreemptExemptTime PreemptMode                                    Flags UsageThres UsageFactor       GrpTRES   GrpTRESMins GrpTRESRunMin GrpJobs GrpSubmit     GrpWall       MaxTRES MaxTRESPerNode   MaxTRESMins     MaxWall     MaxTRESPU MaxJobsPU MaxSubmitPU     MaxTRESPA MaxJobsPA MaxSubmitPA       MinTRES `
`---------- ---------- ---------- ---------- ------------------- ----------- ---------------------------------------- ---------- ----------- ------------- ------------- ------------- ------- --------- ----------- ------------- -------------- ------------- ----------- ------------- --------- ----------- ------------- --------- ----------- ------------- `

    `normal          0   00:00:00                                    cluster                                                        1.000000                                                                                                                                                                                                                      `
  `hpc_user          0   00:00:00                                    cluster                                                        1.000000                                                                         cpu=64,node=1                               5-00:00:00                     128                    node=4                                     `
`hpc_intern          0   00:00:00                                    cluster                                                        1.000000                                                                         cpu=64,node=1                               5-00:00:00        node=2       128                    node=6`
> `sacctmgr show user $USER` => This will show which group you are in.
> `sinfo` => This will show the partition of the slurm system. Currently, we have 'long' and 'gpucpu' partition.
> `scontrol show partition long_or_gpucpu` => This will show you the details of each partition.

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