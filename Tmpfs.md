## Tmpfs = Writing on a Whiteboard
Imagine you're teaching in a classroom and writing notes on a whiteboard.

Fast to write and read.
Everyone can see it immediately.
Once the class ends and the board is cleaned, everything is gone.

**tmpfs store data in the RAM (memory)**

``
If the container stops or is removed:
❌ Data disappears
``
### Use cases

1. Cache files
2. Temporary reports
3. Session data

### tmpfs is like writing on a whiteboard. Useful for temporary information, but don't expect it to be there tomorrow.

## Project Scenario

Create a simple container that writes notes into a file.

### Perequisites
1. Install and launch docker desktop

We'll use Alpine Linux and a text file called `notes.txt`.
run this command to launch an alpine container in interactive mode, the name of our container is notes in shell mode
```bash
docker run -it --name notes alpine sh
```
![alt text](image-1.png)

Inside the container:

```sh
echo "My first note" > notes.txt
cat notes.txt
```
![alt text](image-1i.png)

Exit:

```sh
exit
```

Remove container:

```bash
docker rm notes apline
```
Create a new one:

```bash
docker run -it --name notes alpine sh
```
Check file:
```
cat notes.txt
```
![alt text](image-3.png)


### The above is writable layer
To create a TMPFS mount

```
docker run -it \
--name tmpfs-demo \
--tmpfs /app/cache \
alpine sh
```
Docker creates

/app/cache
inside the container.

But unlike normal folders,

everything inside it lives only in RAM.

### Observation

✅ File is gone.

### Lesson

* Data lives in RAM.
* Fast storage.
* Data disappears when container stops/removes.
* Good for caches and temporary files.
