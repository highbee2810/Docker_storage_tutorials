# Docker storage types
## There are three major types of storage available on docker

* TMPFS storage
* Bind mount
* Docker Volume
![alt text](Gemini_Generated_Image_27zlj627zlj627zl.png)

1. [TMPFS (Temporary Memory)](Tmpfs.md): Data is stored directly in the host machine's RAM.

Persistence: ❌ Non-persistent. All data is permanently lost as soon as the container stops or restarts.

Best for: Storing sensitive information (like API keys) or rapid temporary caching where speed matters and data loss isn't an issue.

2. [Bind Mount](Bindmount.md): A direct link to an exact folder on your host machine (e.g., /home/user/project/data).

Persistence:  Persistent. Changes made by the container instantly update on your computer, and vice versa.

Best for: Development environments, allowing you to edit code locally and see changes instantly inside the running container.

3. [Docker Volume](Docker_volume.md): A storage directory completely managed by Docker in a dedicated area of the host file system (/var/lib/docker/volumes).

Persistence:  Persistent. The storage has an independent lifecycle and safely survives container deletions.

Best for: Production databases and sharing data securely across multiple containers.




