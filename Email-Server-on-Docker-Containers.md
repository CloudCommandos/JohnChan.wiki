### Differences between a VM and a Container
| VM | Container |
| ---- | ---- |
| Memory is allocated on setup | Memory is utilized on demand |
| Isolation is at hardware level (more secure) | Isolation is at virtual memory level (less secure) |
| Has individual OS libraries and kernel | Shares Host's OS libraries and kernel |
| Slower to run due to hardware emulation | Faster to run because they run directly on the host server |
| Does not have direct access to host's hardware | Has direct access to host's hardware |
| OS updates are done on each VM | OS updates are done on host |

### Pros and cons of using a Container vs a VM

### Different types of Containers in the wild
| Type | Description |
| ---- | ---- |
| Linux Containers (LXC) |  |
| Docker |  |

https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-debian-9