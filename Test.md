| Virtual Machines/Clusters/Node        | Purpose of the VM's/ Cluster          | Purpose of the VM's/ Cluster  |  Workloads/Applications/other Configs running on VM''s/Clusters| Owner/Status           | Security Standard/Level (like current patch level, latest recommended updates?)|Security Standard/Level (like current patch level, latest recommended updates?)| Automated/Manual and Future state|
| ------------- |:-------------:| -----:|  ------------- |:-------------:| -----:| ------------- |:-------------:| 
| This VM is used for the purpose of parameterizing gas price and gas limit for submitted txs. This VM calls the smart contracts (same as the smart contracts operator p1 and p2 calls) and basically makes a transaction to consodolidate all the proofs that have been sent for a particular block specimensession. It's a python app that goes in a loop pulling stuff from the covalent database about events that are happening about transactions that have been made for sessions,. As soon as the session deadline is over, the session is ready for finalization which is all the different operators from around the ecosystem that have sent the same proof for the same session get rewarded their cqt for completing the session completely. Its a public function that can be used by anyone but the cost is using GAS.     | OS:Ubuntu 22.04 LTS
OS Version: 22.04
machine type: n2-standard-2
 | Configuration: adduser, apparmor, apport, apport-symptoms, apt, apt-transport-https, apt-utils, aptitude, aptitude-common, base-files

Workload: Multiple transactions carried out from this VM for all the rewards that need to be generated for the validators in the network
 | Pranay Valson      | Pranay Valson | Pranay Valson | Manual: If you make a new release for any of these nodes, we have to pull in the recent changes from the Git repository, create a binary and then deploying the binary by replacing the symlink inside the VM. Next step will be to restart the service which is run by systemd.

Future State: Preferably a way for the new release to automatically be deployed in the VM and restarting the service.
     | right-aligned | 
| col 2 is      | centered      |   $12 |  col 2 is      | centered      |   $12 | col 2 is      | centered      | 
| zebra stripes | are neat      |    $1 |  zebra stripes | are neat      |    $1 | zebra stripes | are neat      | 