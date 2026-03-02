# Binary
The GUI program and server-side programs that constitute CS-IS-PBVR run on Windows, Mac, and Linux environments. Sequential versions and OpenMP-parallelized binaries are provided.
In addition, highly parallelized binaries using MPI + OpenMP are available for the supercomputers SGI8600 and Fugaku.

* If the following message appears on macOS:  
    > “.app is damaged and can’t be opened. You should move it to the Trash.”

    Please execute the following commands in the extracted directory:
    ```
    cd v3.X.X_Mac
    sudo xattr -rc
    ```

# Common to CS and IS

## Client

The client program load module is parallelized using QThread.  
You can use it by copying the load module for your environment into a directory included in your `PATH`.

The load modules are organized as follows:

| Platform       | Load Module Name     |
|---------------|----------------------|
| Windows 64bit | pbvr_client_win      |
| Mac 64bit     | pbvr_client_mac      |
| Linux 64bit   | pbvr_client_linux    |

---

## Server

The server program is implemented in C++.  
Sequential, OpenMP (thread-parallel), and MPI + OpenMP (massively parallel) versions are provided.

You can use it by copying the load module for your environment into a directory included in your `PATH`.

The load modules are organized as follows:

| Platform       | Parallelization | Load Module Name              |
|---------------|----------------|--------------------------------|
| Windows 64bit | Sequential     | pbvr_server_win               |
|               | OpenMP         | pbvr_server_omp_win           |
| Mac 64bit     | Sequential     | pbvr_server_mac               |
|               | OpenMP         | pbvr_server_mac_omp           |
| Linux 64bit   | Sequential     | pbvr_server_linux             |
|               | OpenMP         | pbvr_server_linux_omp         |
| SGI8600 ※1    | MPI+OpenMP     | pbvr_server_s86_mpi_omp       |
| Fugaku        | MPI+OpenMP     | pbvr_server_fugaku_mpi_omp    |

※1. Load modules for supercomputers are intended for compute nodes only.  
On login nodes or post-processing nodes configured as Linux servers, use the Linux load module instead.

---

# CS

## KVSML Converter

A sequential version of the KVSML Converter load module is provided.  
You can use it by copying the load module for your environment into a directory included in your `PATH`.

On the SGI8600 login node, the Linux load module can be used.

The load module configuration is as follows (v.X.X.X indicates the version):

| Platform       | Parallelization | Directory / Load Module Name                  |
|---------------|----------------|----------------------------------------------|
| Windows 64bit | Sequential     | v.x.x.x_Windows_DESKTOP/kvsml-converter      |
| Mac 64bit     | Sequential     | v.x.x.x_Mac/kvsml-converter                  |
| Linux 64bit   | Sequential     | v.x.x.x_Linux/kvsml-converter                |

---

## Filter

The filter program provides sequential, OpenMP (thread-parallel), and MPI + OpenMP (massively parallel) versions.

You can use it by copying the load module for your environment into a directory included in your `PATH`.

The load modules are organized as follows:

| Platform       | Parallelization | Load Module Name              |
|---------------|----------------|--------------------------------|
| Windows 64bit | Sequential     | pbvr_filter_win               |
|               | OpenMP         | pbvr_filter_omp_win           |
| Mac 64bit     | Sequential     | pbvr_filter_mac               |
|               | OpenMP         | pbvr_filter_mac_omp           |
| Linux 64bit   | Sequential     | pbvr_filter_linux             |
|               | OpenMP         | pbvr_filter_linux_omp         |
| SGI8600 ※1    | MPI+OpenMP     | pbvr_filter_s86_mpi_omp       |
| Fugaku        | MPI+OpenMP     | pbvr_filter_fugaku_mpi_omp    |

※1. Load modules for supercomputers are intended for compute nodes only.  
On login nodes or post-processing nodes configured as Linux servers, use the Linux load module instead.

---

# IS

<!-- FIXME: Is a description of the daemon necessary? (Original text preserved below) -->
<!--
## Daemon

The daemon program is implemented in C++ and an OpenMP (parallel) version is provided.  
You can use it by copying the load module for your environment into a directory included in your PATH.

The load modules are organized as follows:

| Platform  | Parallelization | Load Module Name       |
|-----------|----------------|------------------------|
| SGI8600   | OpenMP         | pbvr_daemon_s86        |
| Fugaku    | OpenMP         | pbvr_daemon_fugaku     |
-->

## Particle Sampler

The particle sampler is implemented in C++ and an MPI + OpenMP (massively parallel) version is provided.

You can use it by copying the load module for your environment into a directory included in your `PATH`.

| Platform  | Parallelization | Load Module Name       |
|-----------|----------------|------------------------|
| SGI8600   | MPI+OpenMP     | pbvr_sampler_s86       |
| Fugaku    | MPI+OpenMP     | pbvr_sampler_fugaku    |