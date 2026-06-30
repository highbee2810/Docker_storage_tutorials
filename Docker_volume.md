## Docker Volume = Rented Storage Locker
Imagine you rent a storage locker in a warehouse.

* The locker belongs to the storage company.
* You can put things inside.
* If your car breaks down, your items are still safe in the locker.
* Later, another car can pick up those same items.

### Docker Equivalent
```

Docker manages the data
If Container Is Removed
Data remains
```
### Use cases

* Databases
* Application data
* Production workloads

## Docker Volume project

Create volume:

```bash
docker volume create notes-volume
```
![alt text](image.png)

Run container:

```bash
docker run -it \
  --name volume-demo \
  -v notes-volume:/app/data \
  alpine sh
```
![alt text](image-1.png)

The command
```
 -v notes-volume:/app/data
```
attach the docker volume to the container

Inside:

```sh
echo "Volume Note" > /app/data/notes.txt
```
Exit:

```bash
exit
```
Remove container:

```bash
docker rm volume-demo
```
Start another container using same volume:

```bash
docker run -it \
  --name volume-demo2 \
  -v notes-volume:/app/data \
  alpine sh
```

Check:

```sh
cat /app/data/notes.txt
```
![alt text](image-2.png)

### Observation

✅ File is still there.

### Lesson

* Docker manages storage.
* Independent of container lifecycle.
* Recommended for databases and production data.
