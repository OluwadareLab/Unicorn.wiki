##   **Welcome to the Unicorn wiki!**

**[OluwadareLab, University of Colorado, Colorado Springs](https://uccs-bioinformatics.com/)**

---

<img src="https://github.com/user-attachments/assets/6673b7cb-3f02-47a6-a45d-a7c9bb7d0c5d" width="250">

## Setup Instructions

Clone this repository locally using the command:
```bash
git clone https://github.com/OluwadareLab/Unicorn.git && cd Unicorn
```

Pull the ScUnicorn docker image from Docker Hub using the command:
```bash
docker pull oluwadarelab/unicorn:latest
```
This may take a few minutes. Once finished, check that the image was successfully pulled using:
```bash
docker image ls
```

Run the ScUnicorn container and mount the present working directory to the container using:
```bash
docker run --rm --gpus all -it --name scunicorn -v ${PWD}:${PWD} oluwadarelab/unicorn
```

Follow the links below to get started with Unicorn

> **1.  [ScUnicorn](https://github.com/OluwadareLab/Unicorn/wiki/ScUnicorn)**

> **2.  [3DUnicorn](https://github.com/OluwadareLab/Unicorn/wiki/3DUnicorn)**

