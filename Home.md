# Welcome to the tes-geant wiki!

# Some useful advice. 

* Before submitting a job on Jubail check the [HPC load](https://crc-docs.abudhabi.nyu.edu/hpc/hpc_load/index.html#hpc-load). Specifically check for you partition's available cores and used core to maximize the use of CPU available to you. You can then include this number in your job script. 

* You can use preempt partition in case you might need more cores than available to `physics` or `students`. Beware than preempt uses mostly Dalma cores which means you probably won't have more than 8k cores at a time. Moreover, jobs pending approval in preempt partition can kill your job after a grace period of 30 minutes, therefore you should usually run short programs with as many cores as possible. 