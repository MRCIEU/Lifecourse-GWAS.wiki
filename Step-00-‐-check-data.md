This step checks the input data, and performs some basic formatting.

To run:

```bash
./01-check-data.sh
```


### On Docker

Make sure you've pulled the latest image:

```bash
docker pull mrcieu/lifecourse-gwas:latest
```

and then run:

```bash
./utils/run_docker.sh ./01-check-data.sh
```

### On Apptainer

Make sure you've pulled the latest image:

```bash
apptainer pull docker://mrcieu/lifecourse-gwas:latest
```

```bash
./utils/run_apptainer.sh ./01-check-data.sh
```
