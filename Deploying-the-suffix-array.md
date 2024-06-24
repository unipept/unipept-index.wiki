# Deploy using the CLI

# Deploy using Docker

# Deploy using the Unipept server

## Exporting all variables

Many commands expect some environment variables to be set. By executing the following code in your terminal, you can set all required variables.

```sh
export HPC_VO="/kyukon/data/gent/vo/000/gvo00038"
export SA_FILE="${HPC_VO}/suffix-array/sa_sparse3_compressed.bin"
export UNIPROT_VERSION="2024-03"
export INDEX_DIRECTORY="/mnt/data/uniprot-${UNIPROT_VERSION}"
```

## Moving files from the HPC virtual organisation

**Move the suffix array binary**
```sh
scp "hpc-tibo:${SA_FILE}" "${INDEX_DIRECTORY}/suffix-array"
```

## Deploying the suffix array

TODO

## Creating the database

TODO