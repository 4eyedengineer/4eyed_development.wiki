My finding is that on pis, the docker daemon doesnt have cgroup permissions for getting memory stats from the kernal.  `docker stats` will show 0.0% usage for all containers.

run:
`sudo nano /boot/cmdline.txt`

and append
`cgroup_enable=cpuset cgroup_enable=memory cgroup_memory=1`

reboot is required
`sudo reboot`