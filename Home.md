abea-on-fpga wiki!

# Accelerating Adaptive Banded Event Alignment Algorithm Using OpenCL

***

Description 

***

Team members

Wishma Herath
e15123@eng.pdn.ac.lk
E/15/123
https://github.com/WishmaL

Pubudu Premathilaka
pubudu.premathilaka@eng.pdn.ac.lk
E/15/280

Suneth Samarasinghe
e15316@eng.pdn.ac.lk
E/15/316
https://github.com/imsuneth

***


Project Supervisor/s: Names, Email, Links to profiles  


***

Link to Project Page
Link to Repository 
Publications/ Links to Related Media  

## **Abstract**
Adaptive Banded Event Alignment is a core kernel in nanopore bioinformatics applications that incur significant computational time. Currently, it has been parallelized and optimized for GPUs. In these cases, the algorithm has been fine-tuned to exploit architectural features in general-purpose GPUs and CPUs. However, the hardware on such generic processors cannot be changed. FPGA allows us to prototype custom hardware. Thus, hardware-software codesign can be performed where the algorithm and the hardware is optimized concurrently. A major challenge with FPGA is that the design is traditionally done using HDL which is a complex and time-consuming process. Recently, there has been a rapid improvement in the capabilities of high-level synthesis tools and OpenCL is one of the rising trends now for the FPGA domain. OpenCL allows writing programs at high-level languages (C/C++ level with extended syntax) which are then converted by the underlying layers to run heterogeneous systems consisting of CPU, GPU, and FPGA. In this project, we used OpenCL to map the Adaptive Banded Event Alignment algorithm to run efficiently on an FPGA and evaluated the performance improvement.

## Intro







***
