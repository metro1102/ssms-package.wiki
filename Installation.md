# Installing miniconda
Before installing SSMS Package, you must natively install [miniconda](https://docs.conda.io/en/latest/miniconda.html), an open-source, minimalistic package and environment manager often used in molecular bioinformatics. Download an installation that is best for your operating system (i.e. macos or linux). If installing miniconda on a next generation mac utilizing an M1 processor, refer to the Apple Silicon notice below. Once miniconda has been installed on your system, you may need to restart your terminal. You should then be able to run the command: `conda update conda`.

> **If Installing miniconda for Apple Silicon (M1):** please follow the installation instructions located [here](https://taylorreiter.github.io/2022-04-05-Managing-multiple-architecture-specific-installations-of-conda-on-apple-M1/).

If miniconda updates successfully and if `(base)` can be seen to the left of your terminal information, then you are ready for the next step. To download SSMS Package, you will need wget, a program for retrieving content from web servers. You can install this on miniconda with this command: `conda install wget`.

# Installing SSMS Package
To install **SSMS Package**, download the latest release by copying a download link from the releases tab on github and using the following command: `wget {insert download link here}`. This will download a single archive containing SSMS Package. To extract files locally, use the `tar` or `unzip` unix commands. Move the extracted files to the location that you would like SSMS Package to reside on your system (i.e. /username).

# Running SSMS Package
To run SSMS Package, use the following command: python main.py. SSMS Package will automatically start and prompt you to create a configuration. When starting a new configuration, please follow all instructions carefully! SSMS Package will eventually prompt you to move files such as adapters, databases, reads, etc... When this happens, you can open another terminal session to perform these steps. Once a new configuration has been made, SSMS Package will start using the preferences that you have provided.