# Preparations
## Parse UniProtKB and produce all required table files
Set this variable in the shell in order to make sure that all output files are produced in the correct directories: 
```sh
export uniprot_version=2025-01
```
Create all output and temporary directories required by the commands in this tutorial: 
```sh
sudo mkdir -p "uniprot-$UNIPROT_VERSION"/{index,suffix-array,tables}
```

Before we can start constructing a new version of the suffix array, we need to prepare some of it's input files. For this, we need to use the [unipept-database](https://github.com/unipept/unipept-database) repository. Clone this repository, and follow the instructions written [here](https://github.com/unipept/unipept-database/wiki/Build-Database-(sh)#for-the-suffix-array) to prepare all the files necessary for the suffix array.

> [!NOTE]
> Check that the following files are available after running the `build_database.sh` script, these are required by the suffix array to be constructed:
> * `/mnt/data/uniprot-${uniprot_version}/tables/uniprot_entries.tsv.lz4`
> * `/mnt/data/uniprot-${uniprot_version}/tables/taxons.tsv.lz4`
> * `/mnt/data/uniprot-${uniprot_version}/tables/lineages.tsv.lz4`
> * `/mnt/data/uniprot-${uniprot_version}/tables/interpro_entries.tsv.lz4`
> * `/mnt/data/uniprot-${uniprot_version}/tables/go_terms.tsv.lz4`
> * `/mnt/data/uniprot-${uniprot_version}/tables/ec_numbers.tsv.lz4`

## Convert the table files to the required format of the suffix array
Execute this command to extract and convert the uniprot_entries table to the correct format: 

```sh
lz4cat /mnt/data/uniprot-${uniprot_version}/tables/uniprot_entries.tsv.lz4 | cut -f2,4,7,8 > /mnt/data/uniprot-${uniprot_version}/suffix-array/proteins.tsv
```

# Building the suffix array
Make sure that you've cloned this repository and that you've pulled the most recent changes from the `main` branch.
In order to start the construction of the suffix array, you need to first compile the most recent version of the code using `cargo build --release`.

## Usage of the sa-builder command
The command that's used to start construction of the suffix array is `sa-builder` and can be started from the root of the `unipept-index` repository by running `./target/release/sa-builder`.

### Usage
```sh
sa-builder [OPTIONS] --database-file <DATABASE_FILE> --output <OUTPUT>
```

### Required config values
* `--database-file` / `-d`: An uncompressed `tsv`-file that contains all proteins from the UniProtKB database that should be included in the suffix array. This `tsv`-file needs to have 4 columns that respectively contain: 1) UniProt Accession ID, 2) NCBI Taxon ID, 3) Protein sequence, 4) List of functional annotations (separated by semicolons).
* `--output` / `-o`: A binary file that contains the generated suffix array. This file can grow quite large (a few hundred gigabytes), so make sure to store it somewhere with enough space.

### Optional config values
* `--sparseness-factor` / `-s`: Sparseness factor, default value is 1 (which means every value in the SA is used). Internally, a library call will be performed with a maximum sparseness of 5 (because of memory usage). If a higher sparsity is desired, the largest divisor smaller than or equal to 5 is used for the library call. Then, the SA is filtered to achieve the desired sparsity.
* `--construction-algorithm` / `-a`: Construction algorithm. The algorithm used to construct the suffix array (default value `lib-sais`). Supported values are:
    * `lib-sais`: If you select `lib-sais`, the suffix array will be directly constructed with the desired sparseness in mind. If you decide to build a sparse suffix array, this option uses drastically less memory and time than `lib-div-suf-sort`. This is because the [`libsais-packed`](https://github.com/unipept/libsais-packed) algorithm will be selected.
    * `lib-div-suf-sort`: If, for any reason, `lib-sais` is not working for you, you can also pick `lib-div-suf-sort`. This is a different algorithm that performs suffix array construction. It does not support direct sparse suffix array construction and will be slower in most cases.
* `--compress-sa`, `-c`: Apply bitpacking on the values in the suffix array? Default value is `true`. Lowers required memory of the suffix array when in use.
* `--help` / `-h`: Print help information.


# Build using the CLI

# Build using Docker

# Build using the HPC

## Index storage setup

> [!IMPORTANT]  
> This section needs to be executed on a Unipept server!

**Set the correct UniProt version**
```sh
export UNIPROT_VERSION="2024.04"
```

**Navigate to the data share**
```sh
cd /mnt/data
```

**Create the folder structure for the new index version**
```sh
sudo mkdir -p "uniprot-$UNIPROT_VERSION"/{index,suffix-array,tables}
```

**Set the right permissions**
```sh
sudo chmod -R 777 "uniprot-$UNIPROT_VERSION"
```

**Save the version number**
```sh
echo "$UNIPROT_VERSION" | tr '-' '.' > "uniprot-$UNIPROT_VERSION/suffix-array/.version"
```

## Creating the input files

> [!IMPORTANT]  
> This section needs to be executed on a Unipept server!

**Clone the [unipept-database](https://github.com/unipept/unipept-database) repository**
```sh
git clone https://github.com/unipept/unipept-database
```

**Build all the binaries:**
```sh
./unipept-database/scripts/build_binaries.sh
```

**Start a new screen session:**
```sh
screen
```

**Run the `build_database` script:**
```
sudo ./unipept-database/scripts/build_database.sh -i "/mnt/data/uniprot-$UNIPROT_VERSION/index" -d /mnt/data/tmp -m 2g suffix-array swissprot,trembl https://ftp.expasy.org/databases/uniprot/current_release/knowledgebase/complete/uniprot_sprot.dat.gz,https://ftp.expasy.org/databases/uniprot/current_release/knowledgebase/complete/uniprot_trembl.dat.gz "/mnt/data/uniprot-$UNIPROT_VERSION/tables"
```

**Create the proteins.tsv and taxons.tsv file required to build/deploy the suffix array**
```sh
lz4cat /mnt/data/uniprot-$UNIPROT_VERSION/tables/uniprot_entries.tsv.lz4 | cut -f2,4,7,8 > /mnt/data/uniprot-$UNIPROT_VERSION/suffix-array/proteins.tsv;
lz4cat /mnt/data/uniprot-$UNIPROT_VERSION/tables/taxons.tsv.lz4 > /mnt/data/uniprot-$UNIPROT_VERSION/suffix-array/taxons.tsv
```

## Moving the input files to the HPC VO

> [!IMPORTANT]  
> This section needs to be executed on a Unipept server!

**Set the HPC Virtual Organisation**
```
export HPC_VO_LOCATION="/kyukon/data/gent/vo/000/gvo00038"
```

**Move the files**
```
scp "/mnt/data/uniprot-$UNIPROT_VERSION/suffix-array/proteins.tsv" "hpc-tibo:$HPC_VO_LOCATION/suffix-array"
scp "/mnt/data/uniprot-$UNIPROT_VERSION/suffix-array/taxons.tsv" "hpc-tibo:$HPC_VO_LOCATION/suffix-array"
```

## Running the PBS job

**Clone the [unipept-index](https://github.com/unipept/unipept-index) repository**
```sh
git clone https://github.com/unipept/unipept-index
```

**Go to the root of the repository and update the submodules**
```sh
cd unipept-index
git submodule update --init --recursive
```

**Swap to the high-memory gallade cluster**
```sh
module swap cluster/gallade
```

**Submit the PBS script to start the process**
```sh
VSC_DATA_VO=/kyukon/data/gent/vo/000/gvo00038 qsub sa-builder/build.pbs
```
VSC_DATA_VO has to contain the path to the virtual organisation.

## Troubleshooting

**Error: attribute name space is experimental**
```
error[E0658]: `#[diagnostic]` attribute name space is experimental
   --> /user/gent/437/vsc43736/.cargo/registry/src/index.crates.io-6f17d22bba15001f/axum-0.7.5/src/handler/mod.rs:130:5
    |
130 |     diagnostic::on_unimplemented(
    |     ^^^^^^^^^^
    |
    = note: see issue #111996 <https://github.com/rust-lang/rust/issues/111996> for more information
    = help: add `#![feature(diagnostic_namespace)]` to the crate attributes to enable

For more information about this error, try `rustc --explain E0658`.
error: could not compile `axum` (lib) due to previous error
```

Solution: Downgrade the version of the package to a working version