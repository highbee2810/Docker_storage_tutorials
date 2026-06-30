## Bind Mount = Folder on Your Laptop
Imagine you have a folder on your laptop called:
Documents/Project
A colleague borrows your laptop and works directly inside that folder.
Whatever they save is immediately visible to you.

## Docker Equivalent
The container directly uses a folder on your host machine.

## Host Folder ↔ Container Folder

Create a folder on host.

```bash
mkdir docker-notes
```
Run:

```bash
docker run -it \
  --name bind-demo \
  -v $(pwd)/docker-notes:/app/data \
  alpine sh
```
![alt text](image-4.png)

Inside container:

```sh
echo "Bind Mount Note" > /app/data/notes.txt
```
![alt text](image-5.png)

Exit:

```sh
exit
```
Check host:

```bash
cat docker-notes/notes.txt
```
![alt text](image-6.png)

Delete container:

```bash
docker rm bind-demo
```
File still exists:

```bash
cat docker-notes/notes.txt
```
![alt text](image-7.png)

### Observation

✅ Data remains.

✅ File can be edited from host and container.

### Lesson

* Direct connection to a host folder.
* Great for development.
* Easy to edit source code on host.
