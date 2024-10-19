This step checks the input genotype data, and performs some basic formatting.

To run:

```bash
./01-check-data.sh
```

### Check and archive the results

```bash
utils/archive.sh 00
```

### Upload the results to the SFTP

```bash
utils/upload.sh 00
```

(Note that this will prompt you for your SFTP password - contact us if you haven't received this.

## (Optional) Running in containers

### Docker

Make sure you've pulled the latest image:

```bash
docker pull mrcieu/lifecourse-gwas:latest
```

and then run:

```bash
./utils/run_docker.sh ./01-check-data.sh
```

### Apptainer

Make sure you've pulled the latest image:

```bash
apptainer pull docker://mrcieu/lifecourse-gwas:latest
```

```bash
./utils/run_apptainer.sh ./01-check-data.sh
```
