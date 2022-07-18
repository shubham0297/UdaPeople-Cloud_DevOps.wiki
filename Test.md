| S.No.  | Virtual Machines/Clusters/Node  | Virtual Machines/Clusters/Node  | Configurations(machine requirements, memory, cpu and other resource configurations)| Workloads/Applications/other Configs running on VM''s/Clusters  | Owner/Status  | Security Standard/Level (like current patch level, latest recommended updates?) | Security Standard/Level (like current patch level, latest recommended updates?)  | Security Standard/Level (like current patch level, latest recommended updates?)  |
| ------- | --- | --- | ------- | --- | --- | ------- | --- | --- |
| 1 | cqt-bsp-finalizer | This VM is used for the purpose of parameterizing gas price and gas limit for submitted txs. This VM calls the smart contracts (same as the smart contracts operator p1 and p2 calls) and basically makes a transaction to consodolidate all the proofs that have been sent for a particular block specimensession. It's a python app that goes in a loop pulling stuff from the covalent database about events that are happening about transactions that have been made for sessions,. As soon as the session deadline is over, the session is ready for finalization which is all the different operators from around the ecosystem that have sent the same proof for the same session get rewarded their cqt for completing the session completely. Its a public function that can be used by anyone but the cost is using GAS.| OS:Ubuntu 22.04 LTS <br> OS Version: 22.04 <br> machine type: n2-standard-2| Configuration: adduser, apparmor, apport, apport-symptoms, apt, apt-transport-https, apt-utils, aptitude, aptitude-common, base-files <br> Workload: Multiple transactions carried out from this VM for all the rewards that need to be generated for the validators in the network
| Pranay Valson | Patch Status: Up to date <br> Firewalls: HTTP Traffic:ON, HTTPS traffic: ON <br> Network tags: http-server, https-server | https://github.com/covalenthq/bsp-finalizer.git | Manual: If you make a new release for any of these nodes, we have to pull in the recent changes from the Git repository, create a binary and then deploying the binary by replacing the symlink inside the VM. Next step will be to restart the service which is run by systemd. <br>  Future State: Preferably a way for the new release to automatically be deployed in the VM and restarting the service.
 |
| 2 | #2| #3| #4| #5| #6 | #7 | #8 | #9 |
| 3 | #2| #3| #4| #5| #6 | #7 | #8 | #9 |
| 4 | #2| #3| #4| #5| #6 | #7 | #8 | #9 |
| 5 | #2| #3| #4| #5| #6 | #7 | #8 | #9 |
| 6 | #2| #3| #4| #5| #6 | #7 | #8 | #9 |
| 7 | #2| #3| #4| #5| #6 | #7 | #8 | #9 |
| 8 | #2| #3| #4| #5| #6 | #7 | #8 | #9 |
| 9 | #2| #3| #4| #5| #6 | #7 | #8 | #9 |
| 10 | #2| #3| #4| #5| #6 | #7 | #8 | #9 |
| 11 | #2| #3| #4| #5| #6 | #7 | #8 | #9 |
| 12 | #2| #3| #4| #5| #6 | #7 | #8 | #9 |
| 13 | #2| #3| #4| #5| #6 | #7 | #8 | #9 |
| 14 | #2| #3| #4| #5| #6 | #7 | #8 | #9 |