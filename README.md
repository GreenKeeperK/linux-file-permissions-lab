# Linux File Permissions Lab

I built this lab to practice controlling access to files in my Ubuntu VM. I used a sample file to see how changing permissions affects what the owner, group, and everyone else can do.

## Run the lab

Create a practice file in a fresh temporary directory.

```bash
cd "$(mktemp -d)"
touch practice.txt
chmod 660 practice.txt
ls -l practice.txt
```

Remove group write access and check the result. The owner keeps read and write access. The group can still read the file.

```bash
chmod g-w practice.txt
ls -l practice.txt
stat -c '%a %A %n' practice.txt
```

Use a numeric mode to give the owner read, write, and execute permissions while removing group access.

```bash
chmod 700 practice.txt
ls -l practice.txt
```

## Expected results

| Mode | Output from `ls -l` | Owner | Group | Others |
| --- | --- | --- | --- | --- |
| `660` | `-rw-rw----` | Read, write | Read, write | None |
| `640` | `-rw-r-----` | Read, write | Read | None |
| `700` | `-rwx------` | Read, write, execute | None | None |

## What I took away

The change from `660` to `640` is a simple example of least privilege. If the group only needs to read a file, I can remove its ability to write without taking away access it still needs. I can check the result with `ls -l` or `stat` instead of guessing whether I entered the command correctly.
